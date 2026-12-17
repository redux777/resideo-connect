# Changelog

## [v0.7.4b1] - 2026-12-17 (pre-release)

### Fixed
- **Outdoor Air Sensor Pushes No Longer Overwrite the First Room Sensor (`aioresideo/merge.py`)** ([#4](https://github.com/redux777/resideo-connect/issues/4)):
  - Battery-powered RedLINK `OutdoorAirSensor` (4358) `Sensor` pushes carry `BatteryStatus` but no `MotionDet`/`OccupancyDet`, and were mis-routed to the first `IndoorAirSensor`, making its humidity flap between the indoor and outdoor value. `_sensor_push_target` now routes them by index into the `OutdoorAirSensor` list (dropped if none is paired).

## [v0.7.3] - 2026-12-17

### Fixed
- **Adaptive Recovery Switch No Longer Snaps Back (`switch.py`, `coordinator.py`)**:
  - The `adaptive_recovery` switch now holds its optimistic state (`reconcile_delay=None`) instead of reverting after the 10s reconcile window, since `Reported.ActiveAdaptiveRecoveryMode` lags the command by ~60–120s.
  - A failed `ChangeRequest` confirmation (which arrives at the cloud's ~120s timeout) now also triggers a shadow resync, so held state always converges with the cloud value instead of staying stale.

## [v0.7.2] - 2026-12-14

### Fixed
- **Clean Up Priority Rooms Store on Integration Removal (`__init__.py`, `coordinator.py`)**:
  - Extracted a shared `priority_rooms_store(hass, entry_id)` helper and updated `async_remove_entry` to call `await priority_rooms_store(hass, entry.entry_id).async_remove()` so `.storage` does not retain orphaned priority room selection files after removing the integration.

## [v0.7.1] - 2026-12-14

### Fixed
- **Masked Secret Inputs in Config Flow (`config_flow.py`)**:
  - Updated `STEP_LOGIN_SCHEMA` (`CONF_PASSWORD`) and `STEP_MANUAL_SCHEMA` (`CONF_REFRESH_TOKEN`) to use `TextSelector(TextSelectorConfig(type=TextSelectorType.PASSWORD))` so passwords and refresh tokens are not rendered in plain text.
- **Transient Token Refresh Failures Preserved as Connection Errors (`aioresideo/auth.py`)**:
  - Updated `ResideoAuth.refresh()` to raise `ResideoAuthError` only for definitive auth rejection statuses (`400`, `401`, `403`), and raise `ResideoConnectionError` for `429`, `5xx`, and other transient server errors so Home Assistant and the SignalR supervisor retry cleanly instead of failing auth.
- **Persistent Room Priority Selection & Strict Guarding Against Hardcoded Defaults (`coordinator.py`, `aioresideo/client.py`)**:
  - Persisted each thermostat's last non-empty `SelectedRooms` in Home Assistant `Store` (`resideo.<entry_id>.priority_rooms`) so switching `PickARoom` → `FollowMe` → `PickARoom` restores the user's selected rooms across restarts.
  - Removed hardcoded `[0]` and `"PermanentHold"` fallbacks in `coordinator.py` (`async_write_priority_type`, `async_write_room_priority`) and `ResideoClient.set_priority()`; priority writes now raise `ResideoError` when `PriorityStatus`, `PriorityType`, or known room selections are unavailable.
- **Repository Support & Issue Links (`availability.py`, `CONTRIBUTING.md`, `.github/ISSUE_TEMPLATE/sign_in.yml`)**:
  - Updated remaining issue/support links (`LEARN_MORE_URL`, hardware report template link, and sign-in troubleshooting link) to point to [`redux777/resideo-connect`](https://github.com/redux777/resideo-connect).

## [v0.7.0] - 2026-12-13

### Added
- **Outdoor Temperature & Outdoor Humidity Telemetry Graphing (`frontend/resideo-thermostat-card.js`, `CARD_VERSION = "0.7.0"`)**:
  - Added **Outdoor Temperature** (`#5cb860`, long-dash `6 3`) and **Outdoor Humidity** (`#7986cb`, dotted `1.5 3`) curves on the shared temperature/humidity axes inside **History & Runtime**, with a 2-column axis-aligned legend using line swatches, dynamic height expansion (`136px` when indoor-vs-outdoor span exceeds `22°`), and `Out <temp>` / `Out <rh>%` scrub bar readouts.
  - Added intelligent Home Assistant system fallback discovery (`discoverOutdoorEntities`) when the thermostat's own outdoor temperature or humidity sensor is missing, disabled, or unavailable — ranking dedicated outdoor/weather `sensor.*` entities and `weather.*` entities (with `significant_changes_only=0` attribute history extraction and automatic `°C` ↔ `°F` unit conversion), plus optional `outdoor_temp_entity` / `outdoor_humidity_entity` card config overrides.
- **Per-Measurement Telemetry Toggles in Customize Drawer & Visual Editor**:
  - Added a compact 2-column color-coded **Telemetry Elements** chip grid beneath **Expand Telemetry Graph by Default** in both the inline/More-Info **Customize** drawer and `<resideo-thermostat-card-editor>` to toggle individual chart series (`history_show_indoor_temp`, `history_show_outdoor_temp`, `history_show_indoor_humidity`, `history_show_outdoor_humidity`, `history_show_hvac_runtime`, `history_show_moisture_runtime`, `history_show_co2`, `history_show_voc`, `history_show_setpoints`), while keeping the aligned time axis visible whenever any panel is enabled.
- **Direct Climate Outdoor Attributes & Related Entity Wiring (`climate.py`)**:
  - Exposed `outdoor_temperature` (converted via `TemperatureConverter.convert` from `outdoor_temperature_unit(country_code)` to Home Assistant's configured temperature unit) and `outdoor_humidity` directly on `ResideoClimate.extra_state_attributes`, and added `outdoor_temperature` and `outdoor_humidity` to `related_entities`.

## [v0.6.2] - 2026-12-08

### Added
- **Humidification & Dehumidification On/Off Toggles (`switch.py`, `client.py`, `configuration.py`)**:
  - Added `switch.*_humidification` (`humidifier_enabled`) and `switch.*_dehumidification` (`dehumidifier_enabled`) entities backed by `PUT .../humidifier/status` and `PUT .../dehumidifier/status` (`{"Enable": true|false}`) and `/configuration` `Reported.HumidifierEnabled` / `Reported.DehumidifierEnabled`.
  - Added `humidifier_configured` and `dehumidifier_configured` capability checks on `ResideoConfiguration` so both the enable switches and target setpoint numbers remain available even while humidification or dehumidification is toggled off.
  - Exposed `humidifier_enabled`, `dehumidifier_enabled`, and their entity IDs under `ResideoClimate.extra_state_attributes["related_entities"]`.
- **Thermostat Card Humidity Toggle Controls (`frontend/resideo-thermostat-card.js`, `CARD_VERSION = "0.6.2"`)**:
  - Added compact per-tile On/Off toggle switches (`Humidify` and `Dehumidify`) in the **Humidity Controls** section of the augmented Thermostat card and **More Info** flyout, with disabled steppers, `Off` / saved-setpoint status readout, and collapsed progress bar when disabled, plus active running accent when operating.

## [v0.6.1] - 2026-12-07

### Security
- **Sanitize SignalR WSS & Negotiate URLs in Errors (`aioresideo/exceptions.py`, `aioresideo/stream.py`, `aioresideo/client.py`)**:
  - Strip URL query parameters (such as `?hub=...&id=...&access_token=<jwt>`) before `aiohttp.ClientError` / `WSServerHandshakeError` messages are logged or wrapped in `ResideoConnectionError`, and drop the raw unredacted exception cause (`from None`) so short-lived Azure SignalR JWTs cannot appear in debug logs or Home Assistant config-entry errors.

### Changed
- **HACS Catalog & Home Assistant Marketplace Readiness (`hacs.json`, `manifest.json`, `strings.json`, `translations/en.json`, `README.md`)**:
  - Raised the minimum Home Assistant version in `hacs.json` from `2025.3.0` to `2026.3.0`, matching Home Assistant's support for integration-bundled `custom_components/resideo/brand/` assets.
  - Added `"after_dependencies": ["http"]`, Marketplace `categories` (`["climate.thermostats_heating"]`), and `connectivity` (`["cloud"]`) metadata to `custom_components/resideo/manifest.json`.
  - Restored `{migration_url}` placeholder usage in `strings.json` and `translations/en.json` for `hassfest` validation.
  - Added the Home Assistant Marketplace (`marketplace_repository`) My badge alongside the HACS badge in `README.md` and wrapped the `## Installation` section with `ha-marketplace:exclude` markers.

## [v0.6.0] - 2026-12-06

### Added
- **Expand Telemetry Graph by Default Toggle (`history_expanded_default`)**:
  - Added an **Expand Telemetry Graph by Default** switch (`history_expanded_default: false` by default) to the inline **Customize** drawer and `<resideo-thermostat-card-editor>` directly beneath **Climate & Runtime History** (`show_history_graph`), styled as an indented sub-option that automatically dims and disables when the parent history section is turned off.
  - When enabled (`true`), the **History & Runtime** graph opens automatically on card and **More Info** flyout load and fetches recorder history immediately; users can still manually collapse or expand it during a session (`_historyUserToggled`), and toggling the setting in the Customize drawer updates the live view immediately.
- **Repository Rename & Rebranding to Resideo Connect**:
  - Renamed the repository from `ha-resideo` to [`redux777/resideo-connect`](https://github.com/redux777/resideo-connect) (**Resideo Connect**), matching Resideo's rebrand of the **First Alert** mobile app to **Resideo Connect**.
  - Updated `manifest.json` (`name: "Resideo Connect"`, documentation/issue tracker URLs, `version: "0.6.0"`), `hacs.json`, `frontend/__init__.py` (`CARD_VERSION = "0.6.0"`), and `.bumpversion.cfg`.
  - Rewrote `README.md` to highlight all fork-developed features with screenshots, update app references to **Resideo Connect (formerly First Alert)**, document rapid development, feature requests, and diagnostic capture workflows, and credit original upstream author **[@sfcodes](https://github.com/sfcodes)** ([`sfcodes/ha-resideo`](https://github.com/sfcodes/ha-resideo)) and contributors.

### Fixed
- **Visual Card Editor Default-False Boolean Handling (`<resideo-thermostat-card-editor>`)**:
  - Fixed toggle evaluation to use `Boolean(this._config[key])` instead of `!== false` so `default: false` preferences such as `history_expanded_default` toggle accurately in the Lovelace card editor.
- **Evidence Test Alignment (`tests/aioresideo/test_evidence.py`)**:
  - Updated the uncaptured push/command sets and client command count (`14`) to account for the fork's `DuctTemperature` / `Humidification` stream merges and humidifier/dehumidifier/priority commands.

## [v0.5.1] - 2026-12-04

### Added
- **Collapsible Climate, Stage Runtime & Air Quality History Graph (`show_history_graph`)**:
  - Added a toggleable **History & Runtime** section (`show_history_graph: true` in `SECTION_META` & `DEFAULT_SECTIONS`), **collapsed by default**, to both the augmented Thermostat dashboard card and the Thermostat **More Info** flyout (`<resideo-thermostat-extensions>`).
  - Lazy-fetches Home Assistant recorder history (`/api/history/period`) on first expand with a 90-second per-entity/window cache and compact `6h` / `24h` / `48h` selector pills (once loaded, collapsing retains a quick runtime summary line in the header).
  - **Indoor Temperature & Humidity**: Dual-axis monotone SVG curves for priority-averaged indoor temperature and indoor `% RH` paired with heat/cool setpoint step lines and corner min/max bounds.
  - **HVAC Mode/Stage & Moisture Runtime Swimlanes**: Color-coded timeline bars and total duration badges for **HVAC** (`Heat S1`, `Heat S2`, `Aux Heat`, `Cool S1`, `Cool S2`, and `Fan Only` per-stage breakdowns), **Humidifier**, and **Dehumidifier** runtimes across aligned time ticks.
  - **Indoor Air Quality Chart**: Dual-axis **CO₂** (`ppm`, with subtle `800`/`1200 ppm` threshold shading) and **VOC** index curves with overall air quality pill.
  - **Touch & Hover Scrubbing**: Synchronized crosshair line across all three panels paired with a pinned scrub bar showing the exact timestamp, temperature, humidity, HVAC mode/stage, humidifier/dehumidifier activity, CO₂, and VOC at the cursor.
- **Expanded `related_entities` Attributes (`climate.py`, `frontend/__init__.py`)**:
  - Exposed `indoor_temperature`, `thermostat_temperature_actual`, `indoor_humidity`, `heat_setpoint`, `cool_setpoint`, `air_quality`, `fan_running`, and `stage_1_active`–`stage_4_active` in `ResideoClimate.extra_state_attributes["related_entities"]` for direct history/card discovery.
  - Updated frontend registration (`CARD_VERSION = "0.5.1"`) so reloading the config entry or restarting Home Assistant refreshes the Lovelace module resource URL.

### Screenshots

<table>
  <tr>
    <th align="center">Expanded History &amp; Runtime Graph</th>
    <th align="center">Collapsed by Default on Card</th>
  </tr>
  <tr>
    <td align="center" valign="top">
      <img src="docs/images/thermostat-history-graph.png" width="380" alt="Resideo Thermostat card showing the expanded History &amp; Runtime section with Indoor Temp/Humidity curve, HVAC Stage + Humidifier/Dehumidifier runtime swimlanes, CO2/VOC Air Quality chart, and synchronized scrub bar" />
    </td>
    <td align="center" valign="top">
      <img src="docs/images/thermostat-card-augmented.png" width="380" alt="Augmented Resideo Thermostat dashboard card showing History &amp; Runtime collapsed by default at the bottom" />
    </td>
  </tr>
</table>

## [v0.5.0] - 2026-12-02

### Added
- **Bundled Augmented Thermostat Card & Default More-Info Flyout**: Automatically registers `/resideo/resideo-thermostat-card.js` as a Lovelace module (works out of the box with zero HACS or manual resource configuration) and provides:
  - Auto-augmentation of native Home Assistant `<hui-thermostat-card>` dashboard cards and the default Thermostat **More Info** flyout (`<resideo-thermostat-extensions surface="more-info">` under a native **System & Telemetry** header).
  - Standalone `custom:resideo-thermostat-card` plus visual Lovelace card editor (`<resideo-thermostat-card-editor>`).
  - Inline **Customize** drawer (via top-right cog button on cards or `Customize` pill in the More Info flyout) with per-card toggles saved in `localStorage` across 8 toggleable sections:
    1. **HVAC Status, Stages & Backup Heat** (`Heating` / `Cooling` / `Emergency Heat` / `Fan Running` / `Idle` + `S1`/`S2`/`AUX` stage pills, demand %, active hold pill, `Humidifying`/`Dehumidifying`, backup heat status, and conditional air filter / fault alert chips).
    2. **Room Priority & Sensor Selection** (`Pick a Room` / `Follow Me` segmented control with expandable per-room temperature and occupancy chips).
    3. **Schedule & Hold Control** (Schedule toggle switch, active schedule period + hold state, and 1-tap `Resume` button).
    4. **Emergency Heat Toggle** (Quick aux/gas backup furnace override switch when supported).
    5. **Comfort Options** (`Feels Like` and `Adaptive Recovery` compact toggles).
    6. **Humidify & Dehumidify Setpoints** (`±` target steppers + live indoor RH quality badge).
    7. **Duct Temperatures** (`Supply`, `Return`, and `ΔT` air-handler strip).
    8. **Indoor Air Quality** (`CO₂` ppm and `VOC` index chips with quality badges).
- **Rich HVAC Telemetry & Summary Entities**:
  - Added `sensor` entity `hvac_status_summary` (human-readable running mode, active stage, demand, and backup heat summary) and `binary_sensor` entity `backup_heat_active`.
  - Exposed comprehensive staging, IAQ, duct, humidity setpoint, priority room, and `related_entities` mapping in `ResideoClimate.extra_state_attributes` (with post-setup coordinator refresh so linked entity IDs populate immediately on startup).

### Screenshots

<table>
  <tr>
    <th align="center">Augmented Dashboard Card</th>
    <th align="center">More-Info Flyout &amp; Customize Drawer</th>
  </tr>
  <tr>
    <td align="center" valign="top">
      <img src="docs/images/thermostat-card-augmented.png" width="380" alt="Augmented Resideo Thermostat dashboard card showing HVAC staging, room priority chips, schedule/emergency heat controls, humidity setpoints, duct temperatures, and indoor air quality" />
    </td>
    <td align="center" valign="top">
      <img src="docs/images/thermostat-flyout-customize.png" width="380" alt="Home Assistant Thermostat More-Info flyout showing System &amp; Telemetry with the open Customize drawer" />
    </td>
  </tr>
</table>

## [v0.4.4] - 2026-11-24

### Fixed
- **`FollowMe` Room Priority Mode `400 InvalidInput` (`client.py`, `coordinator.py`, `aioresideo/__init__.py`)**:
  - Omitted `SelectedRooms` from `PUT /v1/devices/thermostats/{mac}/priority` when `PriorityType` is `"FollowMe"` (Resideo's API rejects `"FollowMe"` requests carrying `SelectedRooms` with `400 InvalidInput: FollowMe is not valid with SelectedRooms`).
  - Cached the last non-empty `SelectedRooms` per thermostat in `ResideoDataUpdateCoordinator` so switching `PickARoom` → `FollowMe` → `PickARoom` restores the user's multi-room selection instead of collapsing back to `[0]`.
  - Automatically transition `PriorityType` back to `"PickARoom"` if a per-room priority switch (`switch.*_room_priority`) is toggled while `"FollowMe"` is active.

## [v0.4.3] - 2026-11-07

### Added
- **Humidifier & Dehumidifier Setpoint Controls (`number.py`, `client.py`, `configuration.py`)**:
  - Exposed writable **Humidifier setpoint** (`number.*_humidifier_setpoint`) and **Dehumidifier setpoint** (`number.*_dehumidifier_setpoint`) slider controls under **Controls** (`PUT .../humidifier/setpoint` and `PUT .../dehumidifier/setpoint` with `{"SetPointValue": <int>}`), dynamically bounded by `HumidificationMinimumSetpoint` / `HumidificationMaximumSetpoint` and `DehumidificationMinimumSetpoint` / `DehumidificationMaximumSetpoint` in `/configuration`.
- **Standalone Fan Mode Control (`select.py`)**:
  - Exposed a standalone **Fan mode** selector (`select.*_fan_mode`) under **Controls** for switching between `Auto`, `Circulate`, and `On` directly from device and area overview cards (`PUT .../fanSwitch`).

### Fixed
- **Clean Up Wireless Sensor Motion Fallback (`rooms.py`, `merge.py`)**:
  - Removed the `OverallMotion` and `OccupancyDet` motion overrides so `ResideoAccessory.motion` strictly reflects raw `MotionDet` while preserving the EIM `AccessoryId` enumeration fix in `_sensor_push_target`.

## [v0.4.2] - 2026-11-06

### Fixed
- **Prevent Stale `Room.OverallMotion` from Locking Wireless Sensor Motion `on` (`rooms.py`, `merge.py`)**:
  - Removed the `RoomOverallMotion` fallback from `ResideoAccessory.motion` because the REST `/group/0/rooms` `Rooms[i].OverallMotion` field lags behind per-accessory `Sensor` push events (`OccupancyDet: false`), which previously prevented `binary_sensor.*_motion` from clearing when `OccupancyDet` turned `off`.
  - `ResideoAccessory.motion` on `Model 4354` sensors now strictly tracks live `MotionDet || OccupancyDet`, and live `Rooms` push events synchronize both `MotionDet` and `OccupancyDet`.

## [v0.4.1] - 2026-11-06

### Changed
- **Promote Room Priority Switches & Priority Mode Selector to Controls (`switch.py`, `select.py`)**:
  - Removed `EntityCategory.CONFIG` from `ResideoRoomPrioritySwitch`, `ResideoThermostatRoomPrioritySwitch`, and `ResideoPriorityTypeSelect` so they appear under **Controls** (instead of **Configuration**) on device pages and are automatically surfaced in Home Assistant room/area overview cards.

## [v0.4.0] - 2026-11-06

### Added
- **Room Priority Control (`switch` & `select`)**:
  - Added per-room priority switches (`switch.*_room_priority`) on every wireless room sensor sub-device and a built-in thermostat room priority switch (`switch.*_include_thermostat_room_in_priority`) to dynamically include or exclude rooms from temperature averaging (`SelectedRooms`).
  - Added a thermostat Priority Mode selector (`select.*_priority_mode`) to switch between `PickARoom` and `FollowMe`.
  - Added shared optimistic override coalescing (`priority_override`) in `ResideoDataUpdateCoordinator` so back-to-back room toggles compose into a single coherent `/priority` payload without clobbering each other during the cloud reconciliation window.
  - Added `sensor.*_active_priority_rooms` displaying the human-readable list of rooms currently participating in priority averaging.
- **EIM Duct Temperature Probes (`sensor`)**:
  - Exposed **Discharge duct temperature** (`DischargeTemperature`), **Return duct temperature** (`ReturnTemperature`), and **Duct temperature delta ($\Delta T$)** (`DischargeTemperature - ReturnTemperature`) when probes are wired to an Equipment Interface Module (EIM).
  - Added live SignalR stream merging (`_merge_duct_temperature`) for `DuctTemperature` events (`DischargeTemp` / `ReturnTemp`).
- **Whole-Home Humidifier & Dehumidifier Entities (`binary_sensor` & `sensor`)**:
  - Exposed live running binary sensors for **Humidifier** (`HumidifierRequest`) and **Dehumidifier** (`DehumidifierRequest`), plus **Dehumidification away active** (`DehumAway.Active`).
  - Exposed target setpoints (`HumidifierSetpoint`, `DehumidifierSetpoint`), **Humidifier deadband**, **Dehumidifier away setpoint**, **Dehumidifier away cool setpoint**, and **Windows protection** (frost level `1–10` and condensation protection percentage).
  - Added live SignalR stream merging (`_merge_humidification`) for `Humidification` push events.
- **HVAC Stage & Equipment Diagnostics (`binary_sensor` & `sensor`)**:
  - Exposed individual stage running binary sensors (`stage_1_active` through `stage_4_active` from `HeatAndCoolDemand.StagesOn[0..3]`), **Active demand mode** (`HeatAndCoolDemand.Mode`), **Active HVAC stages**, and **EIM status** (`Model 4353`).
- **Local Wall-Unit vs. Priority Averaged Readings (`sensor`)**:
  - Exposed **Thermostat local temperature**, **Thermostat temperature (actual)** (3-decimal precision thermistor reading), and **Thermostat local humidity** directly from the wall unit (`AccessoryId: 0`), distinct from the multi-room priority average (`DisplayedIndoorTemperature`).
- **Alert Thresholds & Maintenance Diagnostics (`sensor`)**:
  - Exposed **High/Low temperature alert thresholds** (`FaultThresholds.TemperatureHighThreshold` / `TemperatureLowThreshold`), **High/Low humidity alert thresholds** (`HumidityHighThreshold` / `HumidityLowThreshold`), **Air filter life** (`RestartDays`), **Backlight intensity**, and **Last connectivity change** timestamp.

### Fixed
- **Wireless Room Sensor (`Model 4354`) Motion & Occupancy Detection (`merge.py`, `rooms.py`)**:
  - Fixed off-by-one SignalR `Sensor` push routing on systems with a RedLINK Equipment Interface Module (`AccessoryId: 1`, `Type: "EI"`), where the first wireless room sensor (`AccessoryId: 2`) arrives under header `AccessoryId: 1`.
  - Fixed `binary_sensor.*_motion` remaining permanently `off` on `Model 4354` wireless room sensors (which report `MotionDet: false` while toggling `OccupancyDet: true` and room-level `OverallMotion: true`) by falling back to `OccupancyDet` / `RoomOverallMotion`.
  - Propagated room-level `OverallMotion` changes from `LiveFeed` `Rooms` events down to child accessories.
