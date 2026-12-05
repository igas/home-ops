# recyclarr

`default/recyclarr` is an app-template **CronJob**, not a Deployment. It runs `sync` daily at `0 0 * * *`. The `ghcr.io/recyclarr/recyclarr` tag is pinned in `kubernetes/apps/default/recyclarr/app/helmrelease.yaml`. Config comes from the `recyclarr-configmap` ConfigMap, mounted at `/config/recyclarr.yml`. API keys come from `recyclarr-secret`. `RECYCLARR_DATA_DIR=/tmp`, so the `config` PVC (`ceph-block`) holds almost nothing.

## Cluster state

A CronJob has no running pod to check. Read the image off the CronJob, then check whether the last run succeeded:

```
kubectl -n default get cronjob recyclarr -o jsonpath='{.spec.jobTemplate.spec.template.spec.containers[0].image}{"\n"}{.status.lastScheduleTime} {.status.lastSuccessfulTime}{"\n"}'
kubectl -n default get jobs -l app.kubernetes.io/name=recyclarr
```

If `lastSuccessfulTime` is earlier than `lastScheduleTime`, the most recent sync failed. Read its pod logs before deciding.

Also check the sync targets. If `sonarr` or `radarr` is not Ready, it drops out of its Service endpoints and the next sync fails no matter which recyclarr version runs. That is a Prep item, not a hold on the bump. Note the Sonarr major version (`kubectl -n default get deploy sonarr -o jsonpath='{..image}'`). Recyclarr 8.8.0+ picks its API client by Sonarr major (`SonarrCapabilities.ApiTarget`: v4 uses the V3 gateways, v5 uses the V5 gateways), so release notes scoped to "Sonarr v5" do not apply while we run v4.

Settings that recyclarr does not manage can still be reset by a version that round-trips resources badly. Up to 8.7.3, fields missing from the vendored OpenAPI spec were dropped on update and silently reset (fixed in 8.8.0, `10cf03c`). When a fix like that lands, tell the operator to recheck the affected Sonarr/Radarr settings page. The fix stops new resets but does not restore old ones.

## Release notes

`CHANGELOG.md` is the release body. The Renovate PR body quotes it in full. The compare file list is the quickest way to find a change that ships in the image:

```
gh api repos/recyclarr/recyclarr/compare/vOLD...vNEW --jq '.files[].filename' | grep -vE '^(\.github|\.opencode|tests)/|\.md$'
```

Check every change under `docker/`. Because we pass `args: [sync]`, only the `"$#" -gt 0` branch of `docker/scripts/entrypoint.sh` runs. The supercronic and `CRON_SCHEDULE` branch never runs here. Since v8.7.3 that branch `exec`s recyclarr, so recyclarr gets SIGTERM directly. Changes to the YAML schema (`src/Recyclarr.Core/Config/`, or anything else under `Config`) need to be compared with `app/resources/recyclarr.yml`.

Version 8.8.1 fixes Radarr 7 OIDC sync, unknown setting values, unreadable HTTP-200 responses and Sonarr v5 progress/success reporting. Check the live Radarr auth method rather than inferring OIDC from its version. On #896 it was Forms, while Sonarr was already v5, making the reporting fixes relevant without an auth change. The source comparison changed no docker or Config files.

## Preflight

None exists yet. A real sync writes to Sonarr and Radarr, so a throwaway Pod running `sync` is not read-only. `recyclarr config list` or `sync --preview` would be the place to start if a config-schema risk ever earns a preflight.

## Precedent

Version 9 changes the container entrypoint: the v8 CronJob's `args: [sync]` no longer runs a one-shot sync. Check the [v9 upgrade guide](https://recyclarr.dev/guide/upgrade-guide/v9.0/) and [onedr0p #12299](https://github.com/onedr0p/home-ops/pull/12299) for the server, API key, schedule and state-volume changes before reviewing an image-only PR.

onedr0p bumps the same image, usually within a day of release: `gh pr list -R onedr0p/home-ops --state merged --search "recyclarr"`. The search also returns his sonarr and radarr PRs, so match on the title.
