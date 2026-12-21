# Update policy

`ha-starline-telemetry` accepts changes through `main` and also provides manually published GitHub prereleases.

## Source of truth

`main` contains reviewed source. The [release policy](RELEASES.md#current-repository-state) records the current published beta and its source commit. Installation and device acceptance are recorded separately.

## Update flow

1. Develop changes in a short-lived branch.
2. Open a pull request against `main`.
3. Require successful HACS validation and hassfest checks.
4. Merge the pull request, preferably with squash merge.
5. In HACS, select the exact published tag for a versioned beta. Enable prereleases if the beta is hidden. For new source changes, publish a versioned candidate after successful CI and approval; do not install the development branch.
6. Restart Home Assistant when the changed custom component requires it.
7. Record the selected version or commit and complete the [acceptance checks](RELEASES.md#acceptance-gate).

## Version field

`custom_components/starline_telemetry/manifest.json` records the integration version. Published prereleases identify an exact source commit. Keep their tags available for rollback.

## Publication

Publication is a separate decision after repository checks. The present workflows validate changes and do not publish releases or create tags automatically.
