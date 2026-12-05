# rook-ceph

Two charts in one Renovate group: `rook-ceph` (operator) and `rook-ceph-cluster` (CephCluster, pools, StorageClasses, toolbox). Since #732 a third chart, `ceph-csi-drivers`, carries the CSI drivers; it versions on its own line (1.0.x) and sits **outside** that group, so it bumps alone and can drift from the operator. Check both when either moves.

## Read the rendered diff, not the version line

A chart minor can carry a Ceph **major**: the v1.20 chart defaulted to v20.2.4 Tentacle while this cluster still ran Squid, and the pin is the only reason that did not ride in on #732. `kubernetes/apps/rook-ceph/rook-ceph/cluster/helmrelease.yaml` pins `cephImage` since #720, so the CephCluster no longer inherits the chart default, but keep grepping the flux-local diff for `quay.io/ceph/ceph:`: a changed tag is a separate upgrade that needs its own PR.

## 1.19 → 1.20: CSI leaves the operator chart

Done on 2026-09-13 in #732 (v1.19.11 → v1.20.7). Full writeup, including the ServiceAccount rename table and the helm-adoption trap on the CephFS `Driver` CR, in `docs/runbooks/rook-ceph-1.20-csi-split.md`. The short version:

1. The drivers live in the `ceph-csi-drivers` chart. Upstream publishes it only to a GitHub Pages index (`https://ceph.github.io/ceph-csi-operator`); pull it from `ghcr.io/home-operations/charts-mirror/ceph-csi-drivers` instead, the mirror this repo already uses for eight other charts, so it keeps the usual `OCIRepository` shape. The ceph-csi-operator controller still ships inside `rook-ceph`.
2. Kustomization order: `ceph-csi-drivers` depends on `rook-ceph`; `rook-ceph-cluster` depends on both.
3. `csi.cephFSKernelMountOptions` moves to `cephClusterSpec.csi.cephfs.kernelMountOptions`. The operator chart's old `csi.*` keys are silently ignored (no `values.schema.json`).
4. Values start from Rook's own recommended file (`deploy/charts/ceph-csi-drivers/values.yaml` at the tag), which the chart is documented as requiring. It is not sufficient on an upgrade: rendered as-is it gives RBD `snapshotPolicy: none`, and the operator only runs a `csi-snapshotter` when the policy is not `none` — that silently kills RBD VolumeSnapshots and VolSync. Snapshot first (`kubectl -n rook-ceph get drivers.csi.ceph.io,operatorconfigs.csi.ceph.io -o yaml`), then diff the rendered `Driver` specs against it.
5. Every CSI ServiceAccount and its RBAC is renamed (`ceph-csi-rbd-nodeplugin-sa` → `rook-ceph-rbd-csi-ceph-com-nodeplugin-sa`), because ceph-csi-operator v1.0.4 drops the `CSI_SERVICE_ACCOUNT_PREFIX`. Reading the diff as "these get deleted" is the trap; check each deletion has a renamed equivalent instead.

Check what actually runs before trusting the values. Under v1.19 this cluster set `enableCephfsDriver: false` and ran the CephFS driver pods anyway; the live `Driver` CRs then set neither `grpcTimeout` nor `snapshotPolicy`, so the effective values had to be read off the running sidecar args.

## ceph-csi-drivers bumps alone

The chart only renders CRs (`OperatorConfig`, `Driver`) and RBAC. The operator that reconciles them ships inside `rook-ceph`; check its vendored version under `dependencies:` in `deploy/charts/rook-ceph/Chart.yaml` at the rook tag. Rook v1.20.7 and v1.20.8 both vendor 1.0.4; Rook 1.21.0 vendors 1.1.0. Most of a drivers release's notes are about that controller (NetworkPolicy, PodMonitor, default image bumps) and do not apply. The plugin images also do not move with a drivers bump. Up to 1.20.x, Rook writes the imageSet ConfigMap from the `csi.*` tags in the `rook-ceph` chart. From 1.21, that ConfigMap is empty and the vendored operator's defaults apply (see "1.20 → 1.21").

The check that matters: `yq '.spec.values' helmrelease.yaml > v.yaml`, run `helm template` on both chart versions with it, and diff. If the `Driver` and `OperatorConfig` specs are identical, the chart can run ahead of the vendored operator, because the CRDs only ever see what was rendered. New templates for kinds whose CRD is missing (`ClientProfileReplication` in 1.1.0) must render nothing. Third-party review bots have claimed `fsGroupPolicy` changes that the render does not show (onedr0p#11785 on 1.1.0). Check the render and the live `CSIDriver` objects before believing them. Done for 1.0.5 → 1.1.0 in #787: RBAC-only diff.

## CVE-2025-30156 (CephX)

Ceph ≥ v19.2.6 / v20.2.4 plus `spec.security.cephx.daemon.keyRotationPolicy: KeyGeneration`, `keyGeneration: 2`. Verify with `kubectl -n rook-ceph get cephcluster rook-ceph -o jsonpath='{.status.cephx}'`. CSI keys must stay `security.cephx.csi.keyType: aes` because aes256k kernel mounts need Linux 7.0+ and Talos ships 6.18; mute the four `AUTH_INSECURE_*` warnings via `healthCheck.muteHealthWarning` as onedr0p does in [#11552](https://github.com/onedr0p/home-ops/pull/11552).

## HelmRelease timeout and the rollback trap (2026-09-13, #720/#722)

A `cephImage` change rolls every mon, mgr and OSD and the cluster chart's health check keeps the CephCluster `Progressing` for the whole run (about 25 minutes on this cluster). The `rook-ceph-cluster` HelmRelease needs a `spec.timeout` in that range (30m through the 19.2.6 patch bump, raised to 45m in #733 for the Squid -> Tentacle major, which converts on-disk state as it rolls); with Flux's default 5m the upgrade "fails" and Flux rolls back, which reverts the CephCluster image and any `security.cephx` change mid-upgrade.

Once rolled back, Rook sees mixed versions and takes the "more than one ceph version running, triggering upgrade" path, which has **no downgrade guard**: it will move already-upgraded daemons back to the older spec image. The only thing holding it off is the HEALTH_ERR pre-check, and after a Ceph 19.2.6+ bump that HEALTH_ERR is the CVE's own `AUTH_INSECURE_SERVICE_*` errors. So:

1. Never mute those errors while the CephCluster spec is at the old image. Mute only after confirming `spec.cephVersion.image` is the new one and Flux cannot roll it back (`flux suspend hr rook-ceph-cluster -n rook-ceph`, or a HelmRelease timeout long enough).
2. If a rollback already happened: suspend the HelmRelease, `kubectl patch` the CephCluster back to the Git-declared image and cephx block, let Rook finish to `Ready`, then `flux resume`. The v1.19.11 upgrade then passes its health check quickly because the CephCluster already matches.
3. The errors clear by themselves once daemon keys reach generation 2; no mute is needed at all if the rollout is not interrupted.

The v1.19 toolbox does not reload its keyring after the admin key rotates (`RADOS permission denied`). `kubectl -n rook-ceph rollout restart deploy/rook-ceph-tools`. The v1.20 toolbox script watches the keyring.

Verification that this cluster reached: `status.cephx` generation 2 for admin/mon/mgr/osd/crashCollector/cephExporter with mgr and osd `keyType: aes256k`; csi and rbdMirrorPeer stay at generation 1 `aes`. Expect exactly four remaining warnings: `AUTH_INSECURE_CLIENT_KEY_TYPE`, `AUTH_INSECURE_KEYS_ALLOWED`, `AUTH_INSECURE_KEYS_CREATABLE`, `AUTH_INSECURE_ROTATING_SERVICE_KEY_TYPE` (the last clears after 2-3 hours).

## 19.2.6 -> 20.2.4: Squid to Tentacle

Done in #733. The cluster HelmRelease pins `cephImage`, so the major is one tag change; the chart derives `cephVersion.image` and the toolbox image from it. Preconditions worth reading before the merge, because Rook will not stop you: every daemon already on the same Squid build (`ceph versions`), `require_osd_release squid` in `ceph osd dump`, `HEALTH_OK`, all PGs `active+clean`. `security.cephx.daemon.keyGeneration` stays at 2 — bumping it in the same PR would rotate keys mid-major.

The rollout itself is quick: about 6 minutes for all 8 daemons (mons, then mgrs, then OSDs), against the ~25 minutes the 19.2.6 bump took. That 25 minutes was the cephx rotation, not the image. Rook bumps `require_osd_release` to `tentacle` by itself once the last OSD is up.

`status.cephx` keeps `keyCephVersion: 19.2.6-0` at generation 2 after the major, and that is correct, not a stalled upgrade: Rook only re-stamps `keyCephVersion` when it actually mints a new key, and generation 2 is already the desired generation, so nothing rotates. Expecting the field to follow the Ceph version is the trap (#733's acceptance criteria assumed it would). Read `keyGeneration` and `keyType` for the CVE posture; `keyCephVersion` records which build minted the key that is still in use.

## Tentacle patch images

For image-only bumps, inspect the exact registry artifact before carrying a packaging finding over from another Ceph series. In #919, both v20.2.4 and v20.2.5 have `FROM_IMAGE=quay.io/centos/centos:stream9` on amd64 and arm64. The Rocky-10 requirement from Umbrella and cephcsi 3.18 does not apply to this Tentacle patch. Read with `docker buildx imagetools inspect --format '{{json .Image}}' quay.io/ceph/ceph:<tag>`; match each platform's `CEPH_SHA1` label to the dereferenced upstream Git tag. Ceph publishes Git tags and official release notes without necessarily creating a GitHub Release object.

20.2.5 adds `bdev_discard_max_bytes`, default `10_G`, as both an async discard queue limit and a health-warning threshold. [ceph#71602](https://github.com/ceph/ceph/pull/71602) warns at 80% of that byte limit or the configured item limit. This cluster explicitly enables discard with one async thread, so inspect any new `*_DISCARD_QUEUE` health warning after rollout rather than muting it or assuming the old health-warning set is exhaustive. The BlueFS spillover cleaner remains opt-in. Its new default is false.

#919 completed the 20.2.5 Helm upgrade in about nine minutes, with transient OSD-down/degraded warnings during sequential restarts. All eight daemons converged, all 33 PGs recovered, and no discard-queue warning appeared during the next 30 minutes of observation. Rook v1.20.8's CephCluster Ready condition has no `observedGeneration`; check its `status.phase`, Ready condition, desired image and reported daemon versions together. Keep the generation check for the HelmRelease, which does supply it, rather than applying that check to both resource types and falsely timing out.

## Health gate

Before any verdict: `kubectl -n rook-ceph exec deploy/rook-ceph-tools -- ceph status` is `HEALTH_OK`, all OSDs up/in, PGs `active+clean`. Kubernetes support lives in `Documentation/Getting-Started/Prerequisites/prerequisites.md` at the tag; no chart declares a `kubeVersion`, so CI never catches a mismatch. v1.20.7 covers v1.31–v1.36 and v1.20.8 covers v1.31–v1.37. The kubelet bump to v1.37.0 (#656) went in while Rook was still on v1.20.7, so Rook ran unsupported until #780. Read that file at both tags on every Rook bump, and on every kubelet minor.

## What a Rook-only bump restarts

The operator rewrites the `rook-version` label on every mon, mgr and OSD Deployment. That label sits on the Deployment, not on the pod template, so the label change alone restarts nothing. In #780 (v1.20.7 → v1.20.8), only the two **mgrs** rolled, because the mgr pod carries a sidecar that runs the Rook image. Mon quorum age and OSD uptime stayed the same, and the OSD prepare jobs ran again. The whole rollout took about 2 minutes. A Rook patch is still `safe with prep`: check the health gate right before merging. Do not tell the operator to expect a full daemon roll unless the `cephImage` changes.

## 1.20 → 1.21

Reviewed in #818 (v1.20.8 → 1.21.0). Chart tags drop the `v` prefix from 1.21.0 on.

- **`ROOK_CREATE_CSI_OPERATOR_RESOURCES` renders null.** The operator chart's `configmap.yaml` reads `.Values.csi.createCsiOperatorResources`, but rook@7c67d598 removed that default from `values.yaml` (it is missing from 1.21.0 and master; v1.20.9 has it). Rook treats any value other than `"true"` as disabled and deletes `cephconnection/rook-ceph` and `clientprofile/rook-ceph`, which breaks every CSI mount. How the null lands depends on the apply path, checked with `--dry-run=server`: create → `""` (broken), merge patch → key removed (default `true`, fine), server-side apply → `""` (broken). Upgrades follow the release's previous method (`helm-controller upgrade.serverSideApply: auto`), and ours are `csa`. Read it with `kubectl -n rook-ceph get secret -l owner=helm,name=rook-ceph --sort-by=.metadata.creationTimestamp -o name | tail -1`, then decode `.data.release` (base64 → base64 → gunzip) → `.apply_method`. Fresh installs default to SSA. Fix: set `csi.createCsiOperatorResources: true` in our values. Re-check on every 1.21.x bump whether upstream restored the default.
- **CSI images are no longer pinned by Rook.** The image-set ConfigMap is written empty, so the vendored ceph-csi-operator's built-in defaults apply (`internal/controller/defaults.go` at its tag). 1.21.0 vendors operator 1.1.0 → cephcsi v3.18.1 plus newer sidecars. The earlier note that plugin images follow the `csi.*` tags in the `rook-ceph` chart holds only up to 1.20.x. From 1.21, a Rook bump that moves the vendored operator also moves cephcsi.
- **msgr2 required by default.** Already set here (`requireMsgr2: true`), and live krbd mounts use `:3300` with `ms_mode=prefer-crc`: check `/sys/bus/rbd/devices/*/config_info` from a `csi-rbdplugin` container.
- **operator 1.1.0 NetworkPolicies** deny ingress and allow egress on the controller-manager and the (non-hostNetwork) ctrlplugins. Harmless while nothing ingresses to them (no webhooks, Services, csi-addons, or monitors). Re-check if a PodMonitor or csi-addons is ever enabled.
- CRD check that worked: render the operator chart with `--include-crds` at both tags, convert with `yq -o=json`, and diff the set of `openAPIV3Schema` property paths per CRD version. 1.21.0 removed only `CephNVMeOFGateway.spec.pool` and `ObjectBucket.spec.authentication`.

Rechecked on 1.21.1: the null `ROOK_CREATE_CSI_OPERATOR_RESOURCES` setting persists. Require the explicit value rather than carrying forward an old review's observation of Helm apply mode. The new upgrade guide's blanket StorageClass deletion instruction concerns added default secret parameters; our explicit `cephBlockPools` list supplies its own parameter map. Compare that map to live state before proposing deletion. The secure-mon change in rook#18324 runs when connection encryption is enabled, not merely when `requireMsgr2` is true.

Ceph-CSI 3.18 also changes its image base to Rocky Linux 10, as stated in both the 3.18.0 release notes and its Dockerfile change. Assess CPU compatibility for the exact per-architecture 3.18.1 plugin image on every CSI node, even when `cephImage` remains pinned to 20.2.4. Holding only the separate Ceph 21 PR does not exclude this packaging change from the Rook bump. The all-node isolated-image compatibility recipe is still missing; current 3.17.1 plugin readiness does not test the candidate.

Rechecked on 1.21.2: the missing CSI safeguard and Rocky-10 plugin default persist. [rook#18607](https://github.com/rook/rook/issues/18607) reproduces the x86-64-v3 startup failure. Its maintainer comment warns that pinning the literal old default image can be removed by Rook's image-default cleanup; validate the reconciler's effective image before recommending that workaround. A promised 3.18.2-rocky9 is not evidence that 3.18.1 supports older CPUs.

1.21.2 also passes `--ms-bind-msgr1=false` to OSD, mgr and MDS daemons when `requireMsgr2` is true ([rook#18557](https://github.com/rook/rook/pull/18557)). This repo sets that value explicitly. Unlike the 1.20.8 patch example above, this Rook-only bump changes OSD pod arguments and can roll OSDs even though the Ceph image stays pinned. Check clients' effective msgr2 settings and allow Ceph to recover between restarts.

### Observed #818 rollout

The operator merged #818 on 2026-11-10 after the explicit CSI safeguard commit. Both charts became Ready on 1.21.2 before the daemon rollout finished. Monitor workload generations/readiness and Ceph state as well as HelmRelease status. Mons, mgrs and OSDs all restarted while Ceph stayed at 20.2.5. OSDs restarted sequentially, with temporary OSD_DOWN/PG_DEGRADED warnings; all three recovered and PGs were clean again by about ten minutes after merge. This measures rollout recovery, not application downtime.

All twelve cephcsi 3.18.1 plugin Pods became Ready, including both nodeplugin DaemonSets on all four nodes, with zero container restarts. This establishes startup compatibility for the deployed CSI image on those nodes, not an isolated preflight or compatibility of the separate Ceph 21 image. The ConfigMap stored `ROOK_CREATE_CSI_OPERATOR_RESOURCES: "true"`, and the existing CephConnection/ClientProfiles survived. OSD startup probes briefly reported `admin_socket: invalid command`; they recovered without container restarts.

Treat `active+clean+scrubbing` and `active+clean+scrubbing+deep` as clean PGs during monitoring. Compare state tokens rather than requiring the exact string `active+clean`, which falsely delayed the first monitoring script's success condition. The existing MON_DISK_LOW warning remained after recovery; no new unmuted health check persisted. All 41 PVCs were Bound, all active cluster Pods were Ready, and no mount/attach Warning event appeared after merge. No application-level outage duration was measured.

## Ceph majors and pre-releases

Ceph `x.0.z` is dev, `x.1.z` is a release candidate, and `x.2.z` is stable. Renovate offers RCs as majors (#721 offered v21.1.2). Confirm with `src/ceph_release` at the tag (`gh api "repos/ceph/ceph/contents/src/ceph_release?ref=<tag>"`), which reads e.g. `21 umbrella dev`. Then check the running Rook supports the major: `supportedVersions` in `pkg/operator/ceph/version/version.go` at the Rook tag. If it doesn't, the CephCluster errors `allowUnsupported must be set to true` and the HelmRelease sits until its timeout and rolls back. A pre-release, or a major the running Rook does not support, is a hold.

For 21.2.0, the official [Umbrella notes](https://docs.ceph.com/en/latest/releases/umbrella/) identify a stable release even though the GitHub tag lookup returned 404 during #909. Record the discrepancy rather than treating the container tag as source provenance. Rook v1.20.8 supports only Squid/Tentacle; v1.21.1 adds Umbrella. Verify the live operator, not the version in a separate open PR.

Umbrella containers switch to Rocky Linux 10 and require x86-64-v3 CPUs. Chart rendering cannot verify that requirement on every daemon node. PG autoscaler defaults also double; check effective OSD memory targets before recommending the old limits. The authoritative Ceph issue tracker is tracker.ceph.com, not GitHub Issues. On #909, [82397](https://tracker.ceph.com/issues/82397) reported mgr MapCache memory growth after this exact upgrade and [82316](https://tracker.ceph.com/issues/82316) reported missing python3-saml in the target image. No isolated all-node CPU/image or mgr-cache compatibility preflight is validated here yet. Keep those gaps explicit and leave production Ceph configuration unchanged during review.

On the 2026-11-10 re-review, the Umbrella backport [#82489](https://tracker.ceph.com/issues/82489) was resolved at `v21.2.0-137-gc9d4c305fb`. GitHub's compare confirms that commit is 137 commits ahead of v21.2.0, so the fix is not in this target. Trace a backport into the selected image before clearing the finding; a resolved issue alone is not proof of inclusion.

The v21.2.0 tag is readable again as of 2026-11-10. Dereferencing its annotated tag yields `b060042deb05d33e6cc358970cfb8221240bcf3e`, equal to both platform images' `CEPH_SHA1` labels. [Ceph #82669](https://tracker.ceph.com/issues/82669) documents the missing-tag publication bug. A separate packaging bug, [#82496](https://tracker.ceph.com/issues/82496), left `src/ceph_release` at `21 umbrella dev` and cephadm's default image on CI main. The official release is stable, but these artifacts shipped incorrect release metadata. Rook's explicit image avoids the cephadm default; do not mistake either the stale `dev` marker for an RC or a repaired tag for repaired image contents.

Read Ceph health independently of HelmRelease/CephCluster Ready. On 2026-11-10 both remained Ready while `ceph health detail` reported unmuted `MON_DISK_LOW` with mon.i at 29% available. That fails the health gate even with all PGs active+clean. Resolve monitor filesystem pressure before an upgrade; this is distinct from the deliberate CephX warning mutes.

On the December 5 re-review of #909, live Rook 1.21.2 supported Umbrella and `MON_DISK_LOW` was absent. `MON_CLOCK_SKEW` on mon.h still failed the health gate even though all PGs were clean. Recheck the exact current health codes and the running operator on every rebase.

## `network.provider: host`

The cluster HelmRelease sets `network.provider: host` with public and cluster ranges on 192.168.6.0/24. Release notes that mention host networking or `provider host` apply here. Example: rook#18454 in v1.20.8 put OSD prepare pods back on the host network after a regression had moved them to the pod network. They worked in the meantime only because the pod network can reach the node IPs.
