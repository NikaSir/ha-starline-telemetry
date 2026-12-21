# Update and release policy

## Current repository state

- `main` is the canonical source branch, and accepted changes reach it through reviewed pull requests after required checks pass.
- This branch targets [`0.7.0-beta011`](../custom_components/starline_telemetry/manifest.json). The integration, panel title, panel manifest and frontend cache key use the complete version. The NikaS checker requires the numeric base `0.7.0` in `.nikas-ui-standard.json`.
- Latest published beta: [`0.7.0-beta010`](https://github.com/NikaSir/ha-starline-telemetry/releases/tag/0.7.0-beta010), released on 2026-11-28 from [`f5b2613`](https://github.com/NikaSir/ha-starline-telemetry/commit/f5b26138c74314b346dd08e6cf5c351778200e9e). The tag matches the integration manifest.
- The [Marketplace icon refresh](https://github.com/NikaSir/ha-starline-telemetry/pull/75) was merged after the beta tag at the same integration version. The beta011 candidate packages those icon files under a new version while retaining beta010 unchanged for rollback. Publication is pending CI and release approval.
- To install the published beta in HACS, enable prereleases and select `0.7.0-beta010`. Verify installation on the target Home Assistant and iPhone using the checks below.
- At the 2026-09-14 audit baseline, delivery was documented from `main` and the repository had no tags or GitHub Releases.

## Acceptance gate

Before an update is presented to users:

1. Repository tests, frontend bundle checks, HACS validation and Hassfest pass for the reviewed commit.
2. Verify both vehicles on the target Home Assistant instance and iPhone 15 Pro Max. Check the shared portrait overview, telemetry against Home Assistant entities, the parked and disarmed case, stale data, connection loss and recovery, zoom reset, and behavior after a Home Assistant restart.
3. The accepted commit SHA and integration version are recorded, and the previous accepted state remains available for rollback.
4. `CHANGELOG.md` or the linked version note describes the user-visible change.

Merging, publishing and installing a build in Home Assistant require separate approval.
