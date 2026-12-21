<p align="center">
  <img src="custom_components/starline_telemetry/brand/icon.png" width="112" height="112" alt="StarLine Telemetry icon">
</p>

# StarLine Telemetry for Home Assistant

Read-only StarLine telemetry integration and dashboard for Home Assistant — vehicle status, location, security, history, trips and diagnostics.

## Project scope

This repository intentionally separates **telemetry** from **vehicle control**.

Implemented scope:

- StarLine Open API authentication;
- discovery of vehicles linked to the StarLine account;
- read-only polling through `GET /json/v3/device/{device_id}/data`;
- Home Assistant sensors, binary sensors and GPS device tracker;
- redacted diagnostics;
- a native read-only StarLine panel with a compatibility bridge to the Home Assistant core `starline` integration;
- exact read-only event history through the official StarLine journal when an SLNet session is available;
- confirmed Home Assistant Recorder transitions as the history fallback;
- local trip reconstruction through recorded `device_tracker` coordinates;
- Home Assistant native map rendering for current position and movement history;
- a semantic UI contract and dashboard workspace.

Explicitly out of scope:

- arm/disarm commands;
- engine start/stop;
- heater/Webasto control;
- comfort/settings changes;
- any other vehicle write command.

Authentication itself uses the POST endpoints required by StarLine ID/WebAPI. No vehicle-control endpoint is implemented by this integration.

## API quota strategy

The public StarLine Open API documents a limit of **1000 requests/day per user** for private users. The coordinator reserves quota headroom and calculates its poll interval from the number of discovered vehicles. The minimum poll interval is 180 seconds and the polling budget is capped at approximately 800 device-data requests/day across the account.

The History view may use the official read-only StarLine event-journal request so it can show source timestamps and source descriptions. Requests are cached, force-refresh is throttled, and the panel has a separate 150-request/day ceiling. Together with the approximately 800-request telemetry budget, this preserves quota headroom. If the read-only journal is unavailable, the panel falls back to confirmed Home Assistant Recorder state transitions. Trips remain local to Recorder.

In core-bridge mode, the request reuses the active core StarLine SLNet session inside Home Assistant. The token is never returned to the browser, logged, or included in diagnostics.

## Current baseline

This branch targets integration and panel version `0.7.0-beta011`.

Platforms:

- `sensor`
- `binary_sensor`
- `device_tracker`

Initial telemetry mapping includes, when provided by the device:

- vehicle battery / battery level;
- cabin and engine temperature;
- GPS satellite count;
- GSM level;
- fuel level and fuel volume;
- odometer value;
- last activity timestamp;
- armed, alarm, door, hood, trunk, ignition, engine-running and service-mode states;
- GPS position and accuracy.

Entities are created only when the corresponding field is present in the first device snapshot, to avoid filling Home Assistant with permanently unavailable entities.

Discrete telemetry keeps three states: explicit `true`, explicit `false` and unknown. A missing or `null` field in a later successful response makes the existing binary sensor unknown; it is never treated as `false`. The panel treats a reliable Home Assistant security entity as authoritative and uses the read-only bootstrap snapshot only during initial loading while that snapshot is no more than 60 seconds old.

## Update model

`main` contains the source accepted through pull requests. The latest published versioned snapshot is the [`0.7.0-beta010` GitHub prerelease](https://github.com/NikaSir/ha-starline-telemetry/releases/tag/0.7.0-beta010). Its tag identifies the source included in that download. The beta011 candidate packages the previously merged Marketplace icon refresh under a new immutable version. It is not available for installation until CI passes and its GitHub prerelease has been published.

Restart Home Assistant after downloading a changed custom component. See the [update policy](docs/UPDATE_POLICY.md) and [release policy](docs/RELEASES.md) for the download and acceptance steps.

## Repository checks

The `Repository checks` workflow runs HACS, Hassfest and the existing repository
checks as separate jobs. The single `validate` result succeeds only when all
three jobs succeed; a failed, cancelled, skipped or missing job prevents success.
Checks run on every push, pull request, the weekly schedule and manual dispatch.

The frontend checks cover the registered production module `starline-app.js`,
its generated contents, JavaScript syntax and panel assets. These delivery checks
do not establish complete NikaS product-contract compliance or device acceptance.
The Python startup regression check keeps the `/starline` route registration ahead
of dependency checks, cloud authentication, discovery and the initial refresh.
At this migration baseline, `main` is unprotected. This workflow change does not
enable branch protection or make `validate` a required merge check in GitHub settings.

## Installation

### HACS

Add `https://github.com/NikaSir/ha-starline-telemetry` to HACS as a custom repository with category **Integration**. To install the published beta, enable prereleases and select [`0.7.0-beta010`](https://github.com/NikaSir/ha-starline-telemetry/releases/tag/0.7.0-beta010) in the version selector. Download **StarLine Telemetry**, restart Home Assistant, then add it from **Settings → Devices & services → Add integration**.

### Manual

Copy:

`custom_components/starline_telemetry`

to:

`<config>/custom_components/starline_telemetry`

Restart Home Assistant and add **StarLine Telemetry** from **Settings → Devices & services → Add integration**.

### Existing StarLine bridge

If Home Assistant already has the standard **StarLine** integration configured, choose:

**Use the existing Home Assistant StarLine integration**

This creates a panel-only bridge entry. No App ID, App Secret, login or password is requested. The native panel discovers StarLine entities through the Home Assistant entity registry using stable StarLine `unique_id` values and groups them by vehicle.

Bridge mode is strictly read-only. Writable entities exposed by the standard StarLine integration may be used as state sources, but the panel does not call their services and blocks more-info for `lock`, `switch` and `button` domains.

### Standalone telemetry credentials

For the standalone telemetry source, StarLine requires an Open API application. Obtain `AppId` and `Secret` in the developer section of `my.starline.ru`, then configure the integration with:

- App ID;
- App Secret;
- StarLine account login;
- StarLine account password.

The password is SHA-1 hashed before it is stored in the Home Assistant config entry. The App Secret must remain available to renew StarLine application tokens and is stored as a secret configuration value.

> Two-factor authentication is not supported in the current baseline. It is tracked as a follow-up item before standalone telemetry is considered validated for regular use.

## Dashboard

The native panel lives at `/starline` and uses the fixed phone-first navigation:

**Сводка → История → Поездки → Диагностика**

### Сводка

The shared summary shows Murano 130 first and Murano 683 second. The cards use blue and black portraits with matching geometry and camera angle. Text and icons show engine, security and perimeter states.

Each card shows fuel, average consumption in litres per 100 km, battery, engine state and security, with separate text for doors, hood and trunk. The consumption estimate uses receipt litres and recorded odometer readings for the two latest full fills. Expand **Подробнее** for the calculation inputs, temperatures, ignition, parking brake, odometer, OBD and signal readings when available. The battery uses volts for voltage and percent when the source supplies a charge reading. The summary distinguishes stale data, unavailable data and loss of connection to Home Assistant. Report times use Moscow time.

The selector appears on History, Trips and Diagnostics. The header and bottom navigation stay fixed while the workspace scrolls or zooms. The summary saves its zoom separately from the per-vehicle views. Double-tap with two fingers to reset to 100%.

### История

The timeline prefers the official StarLine event journal for the last 24 hours. This preserves the event timestamp and the official event description, including an action source such as a штатный брелок when StarLine returns it. If no usable StarLine session is available, the timeline uses Home Assistant Recorder and explicitly identifies the displayed time as the moment Home Assistant detected the state transition.

### Поездки

The 72-hour movement view uses the recorded StarLine `device_tracker` history. Home Assistant's native Map card renders the historical path, while the panel groups GPS points into trips and estimates travelled distance using the haversine formula.

### Диагностика

Diagnostics shows the telemetry source, freshness and entity bindings. A Home Assistant administrator can record full refuels for each vehicle to estimate remaining fuel from a percentage source. The raw reading remains available in the details. See [the calibration procedure](dashboard/README.md#fuel-calibration).

The panel title opens the declared parent, the native Home Assistant overview at `/home/overview`.

Data source priority is role-by-role:

1. `starline_telemetry` entities when available;
2. Home Assistant core `starline` entities as the compatibility source.

The layout does not change when the source is migrated.

See:

- `contracts/starline_ui_contract.yaml`
- `dashboard/README.md`

## Development principles

1. Read-only by construction: the API client contains no vehicle-control methods.
2. One coordinated snapshot per vehicle per update cycle.
3. API quota is treated as a design constraint.
4. Raw credentials, tokens and coordinates are removed from diagnostics.
5. Unsupported telemetry is omitted instead of represented as permanent `unavailable` entities.
6. Dashboard entity binding is registry/contract-driven rather than hard-coded to one installation.
7. Reviewed changes reach `main` first. Published prereleases keep their original tags and source commits.
8. The native panel remains read-only even when its compatibility source exposes writable entities.
9. Event history uses only the official read-only StarLine journal endpoint, under a separate quota ceiling, with Recorder as a state-transition-only fallback.
10. Corresponding panel typography is never smaller than the official StarLine mobile application reference.
11. The UI uses one fixed shell and one transform canvas with cached views and point telemetry patches. NikaS specialized-panel standard v2.2 and Navigation Contract v1.3 define the shell and the declared parent route.

## License

MIT
