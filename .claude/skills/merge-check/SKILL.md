---
name: merge-check
description: Review Renovate bumps, run available checks, and report the verdict and rollout.
disable-model-invocation: true
---

# Merge check

Review Renovate dependency bumps to this repo and post a **verdict** on each PR. The skill exists because CI only proves manifests render: the misses it catches are runtime behaviour changes hidden in *app* release notes, values a chart newly requires, and upgrades that touch every node.

Read `CONTEXT.md` first for the vocabulary (verdict, preflight, recipe, precedent, layer order).

## Invocation

- `/merge-check 656` or `/merge-check 656 654`: review those PRs, in **layer order**.
- `/merge-check all`: review every open Renovate PR without a current verdict, in layer order.
- `/merge-check` with no argument: list open Renovate PRs, mark which have a current verdict, stop.

A verdict is **current** when the newest merge-check comment on the PR names the PR's head SHA. Renovate rebases often, so a stale verdict is reviewed again.

Report one line per reviewed PR: number, verdict, comment URL. For `hold`, add one plain sentence with the decisive blocker. When asked about prep or to follow up on a PR, report what you checked, what remains blocked, and what you can take on next.

## Layer order

Sort by the lowest layer a PR touches, ties oldest first:

1. **Node**: `talos/`, `kubernetes/apps/system-upgrade/` (Talos installer, kubelet). Also follow [UPGRADES.md](UPGRADES.md).
2. **Platform**: `kubernetes/apps/kube-system/`, `kubernetes/apps/flux-system/`, and shared charts many HelmReleases consume (`app-template`).
3. **Operators**: `rook-ceph`, `openebs-system`, `volsync-system`, `external-secrets`, `cert-manager`, `database`, `network`.
4. **Apps**: everything else.

A `hold` on a lower layer never blocks the layers above, but every later comment names any pending lower-layer hold that could affect it.

## Verdicts

Three, and only three:

- `safe`: merge as is.
- `safe with prep`: complete the actions under **Prep** before or after merge, as specified.
- `hold`: a real risk outside the accepted downtime budget or an incomplete mandatory check. Put the decisive blocker in a single plain sentence under **Why**, such as “The nodes run Linux 6, but this change requires Linux 7.”

Labels follow the verdict: `safe` and `safe with prep` set `ready-for-human`; `hold` sets `needs-info`. Remove whichever of the two the PR carried before.

## Accepted downtime budget

The operator accepts up to **10 minutes of service downtime per dependency upgrade**, including interrupted streams and temporary gateway unavailability. Confirmed by the operator on 2026-11-09 while approving PR #930.

Use `safe with prep` rather than `hold` when the only remaining concern is a temporary interruption expected to recover within this budget. State the evidence for recovery and the remaining uncertainty. If an interruption reaches 10 minutes, report that the budget is exceeded and seek a recovery decision. The budget is an acceptance limit, not a guarantee about rollout duration.

Explicit operator acceptance may waive a downtime-only preflight or recipe gap for the specified PR. Record the acceptance and retain the unrun check under **Preflight** and **Recipe gaps**; do not describe it as verified. Keep `hold` for data loss, security failures, incompatible configuration, missing mandatory release/CI/cluster checks, or unresolved failure to recover. This budget alone does not authorize merging PRs or changing production resources.

## Own the follow-up

- **Before merge.** Run available read-only checks and capture any baseline the recipe needs. If a health gate blocks prep, investigate it with read-only checks and report the current symptom and what it blocks. List only remaining work under **Prep**, with an owner and timing; keep actions the agent can perform with the agent.
- **After merge.** When asked to handle or verify a PR, check its live state. If it has merged, follow the component recipe through deployment of the target version and service recovery. Compare with the baseline and post the observed results on the PR. If the PR is still open, finish pre-merge work and say explicitly that you can verify the rollout and report back after merge. If you cannot observe the rollout, report the last verified state and what remains unverified.
- **Operator decision.** Ask only for actions that need the operator, including merge authorization or production changes outside the allowed preflight. A follow-up request authorizes read-only investigation and verification; it does not by itself authorize a merge, a production change, or bypassing a health gate.

## Review one PR

Work through every step. The **Checked** line of the comment lists exactly what was done, so a step skipped is a step visibly missing, and a missing mandatory step forces `hold`.

1. **Read the PR.** `gh pr view <n> --json title,body,headRefOid,labels,statusCheckRollup,comments,files`. Extract dependency name, old and new version, update type from the title, and the labels. Note which files change; that decides the layer and whether [UPGRADES.md](UPGRADES.md) applies.

2. **Classify independently.** Compute the semver delta yourself. Compare to the title's type and the `type/*` label; a mismatch is a finding. Then read `.renovaterc.json5`: if a `packageRules` entry with `automerge: true` matches this package and update type, the PR should not exist as an open PR. That is a finding too: automerge failed or the config is stale.

3. **CI.** Every check in `statusCheckRollup` is `SUCCESS` or `SKIPPED` (the `configure` job always skips in this fork). Read the flux-local diff comments from `github-actions`. Every changed line must be explained by the version bump. Any other line is a finding.

4. **App release notes, every intermediate version.** For a Helm chart: `helm pull <oci-or-repo>/<chart> --version <new> --untar` into the scratchpad, read `Chart.yaml` for `appVersion`, then read the *app's* releases from the old appVersion to the new one, not only the chart's. For an image: the image's upstream releases across the whole range. Hunt for changed defaults, removed flags, renamed annotations or labels, migrations, and new required config. The Renovate body usually holds only "Compare Source" links; follow them. A release you cannot read is a mandatory check not completed.

5. **Values and schema diff.** Diff `values.yaml` and `values.schema.json` (when present) between old and new chart. Check every changed or newly required key against this repo's HelmRelease values **and** against `bootstrap/helmfile.d/00-crds.yaml`, which renders charts with no values. Follow [recipes/bootstrap-helmfile.md](recipes/bootstrap-helmfile.md) when a key becomes required.

6. **Cluster state.** The component is healthy and running the version the PR claims to replace: `kubectl get helmrelease -n <ns> <name>` and the running image tag, or node versions for layer 1. A component already unhealthy, or already on a different version than the repo says, is a finding.

7. **Precedent and known issues.** We do not run onedr0p's exact stack, but we trust his call on the parts we share.
   - Precedent: `gh pr list -R onedr0p/home-ops --state merged --search "<depName>" --limit 10`. A merged bump to this version or later, with no revert or follow-up fix touching the component since, is positive evidence. A revert or fix commit is negative evidence. When his bump PR carried config changes beyond the version line, surface them under Findings as a suggestion.
   - Known issues: `gh search issues --repo onedr0p/cluster-template "<depName>"`, plus the dependency's own issue tracker for the new version, plus cluster-template discussions (GraphQL `search(type: DISCUSSION)`).
   - This repo: `gh issue list --search "<component>"`. Link any open issue about the component; if the release notes plausibly fix it, say so.

8. **Preflight, when earned.** Static review names a specific runtime risk, and a [recipe](recipes/) exists for it. Write the risk in one sentence before touching the cluster. The only cluster writes allowed are creating and deleting a single throwaway Pod in the component's namespace, with fresh labels so no controller adopts it. Record command and result under **Preflight**. A named risk with no recipe is a **recipe gap**: verdict `hold`, unless the accepted downtime policy applies. The gap goes in the comment in either case.

9. **Finish prep and post.** Apply [Own the follow-up](#own-the-follow-up) before writing the verdict. Recheck the PR head, post with `gh pr comment <n> --body-file`, then set the verdict label. A new verdict comment every review; history stays on the PR. Post prep or rollout results separately when the verdict is unchanged.

10. **Grow the recipes.** When the review taught something reusable about a component (a preflight that worked, a gotcha the release notes hid, a cluster-specific setting), add or extend its file under `recipes/` before moving to the next PR.

## Comment shape

```
**Verdict: safe with prep** · reviewed at <head sha, short> · <YYYY-MM-DD>

**Change**: <dep> <old> → <new> (<type>), running <old> in cluster, healthy.

**Prep**: <safe with prep only; remaining action, owner and timing>

**Why**: <hold only; one sentence naming the blocker>

**Findings**:
1. <finding, with the release-note or diff link it came from>

**Checked**: CI diff · app release notes vX..vY · values diff · cluster state · onedr0p precedent (#NNN) · issues
**Preflight**: <what ran, result> | none needed
**Recipe gaps**: <what was missing> | none
**Lower-layer holds**: #NNN <dep> | none

> *This was generated by AI during review.*
```

For `hold`, keep the reason in **Why** and use **Findings** for supporting evidence and links. `Findings` says `none` when empty. `Change` for layer 1 reads the node versions instead of a HelmRelease.
