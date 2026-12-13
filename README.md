# Resideo Connect — Home Assistant Integration

[![HACS Custom](https://img.shields.io/badge/HACS-Custom-41BDF5)](https://hacs.xyz/docs/faq/custom_repositories/)
[![GitHub release](https://img.shields.io/github/v/release/redux777/resideo-connect)](https://github.com/redux777/resideo-connect/releases)
[![CI](https://github.com/redux777/resideo-connect/actions/workflows/ci.yml/badge.svg)](https://github.com/redux777/resideo-connect/actions/workflows/ci.yml)
[![License](https://img.shields.io/github/license/redux777/resideo-connect)](LICENSE)

Control your **Resideo Connect** (formerly **First Alert**) thermostats from Home Assistant with real-time Azure SignalR push updates, full HVAC staging and Equipment Interface Module (EIM) diagnostics, active room-priority averaging, whole-home humidification controls, and an automatically bundled augmented Thermostat card & telemetry graphing suite.

Sign in with the **same email and password** you use in the **Resideo Connect** app (formerly **First Alert**) — no developer account, no OAuth API keys, and no polling. Changes made on the wall, in the mobile app, or from Home Assistant stay in sync within **~1–3 seconds**.

> [!NOTE]
> **Origin Credit & Upstream Alternative:** This project started as a fork of [`sfcodes/ha-resideo`](https://github.com/sfcodes/ha-resideo). Massive credit goes to **[@sfcodes](https://github.com/sfcodes)** for building the foundational integration, reverse-engineered `aioresideo` SignalR + REST client, Auth0 sign-in flow, and diagnostic scrubbing/evidence tooling.
>
> **Resideo Connect** (`redux777/resideo-connect`) is now independently maintained and moving rapidly with expanded hardware support, EIM/sensor routing fixes, and the bundled Lovelace Thermostat card & telemetry graphs. **If something is not working properly on your setup**, please [open an issue](https://github.com/redux777/resideo-connect/issues) with a diagnostics capture so we can investigate and fix it — or try the original upstream integration at [`sfcodes/ha-resideo`](https://github.com/sfcodes/ha-resideo).

> [!IMPORTANT]
> **App Naming & Regional Compatibility:** Resideo has rebranded the **First Alert** mobile app (`com.resideo.firstalert`) to **Resideo Connect**. This integration works with thermostats managed in **Resideo Connect (formerly First Alert)** — such as the **ElitePRO S1200 Smart**, **X8S Smart**, **T9 / T10 Smart**, and **T5 / T6** when set up in that app.
>
> It does **not** reach older **Lyric**-branded thermostats (like the **Lyric Round**), nor accounts still using the legacy **Resideo** app (formerly **Honeywell Home**, `com.honeywell.android.lyric`), which runs on a separate cloud. Home Assistant's built-in [Lyric](https://www.home-assistant.io/integrations/lyric/) integration remains the path for legacy Lyric/Honeywell Home systems.
>
> **Resideo Connect (formerly First Alert) availability:** Offered in the US, Canada, Mexico, Central and South America (except Brazil), parts of the Caribbean, Saudi Arabia, the UAE, Qatar, Kuwait, and India — **not in Europe, the UK, Australia, or New Zealand**. See [Supported devices](#supported-devices).

---

## Key Features Developed in Resideo Connect

Beyond the core real-time thermostat sync, **Resideo Connect** adds deep equipment telemetry, interactive HVAC controls, and a zero-configuration Lovelace frontend experience:

- **Zero-Config Augmented Thermostat Card & More-Info Flyout (`/resideo/resideo-thermostat-card.js`)**: Automatically registers itself as a Lovelace module (no HACS card install or manual resource setup needed) and enhances both native Thermostat dashboard cards and the Thermostat **More Info** dialog — or add `custom:resideo-thermostat-card` directly with its full visual card editor (`<resideo-thermostat-card-editor>`).
- **Interactive Customize Drawer & Telemetry Toggles**: Toggle individual sections and chart elements per card via the top-right cog icon or **Customize** pill (persisted in `localStorage`), including an **Expand Telemetry Graph by Default** switch (`history_expanded_default`) and a 2-column **Telemetry Elements** chip grid to enable or disable individual measurements (Indoor/Outdoor Temp, Indoor/Outdoor Humidity, Target Setpoints, HVAC & Fan Runtime, Hum/Dehum Runtime, CO₂, and VOC Index).
- **Collapsible Climate, Stage Runtime & Air Quality History Graph**: Expands across `6h` / `24h` / `48h` windows with dual-axis indoor & outdoor temperature and `% RH` curves (using the thermostat's outdoor readings or automatically falling back to system outdoor/weather sensors with automatic unit conversion), heat/cool setpoint step lines, color-coded **HVAC** (`Heat S1`/`S2`/`Aux`, `Cool S1`/`S2`, `Fan Only`), **Humidifier**, and **Dehumidifier** runtime swimlanes, **CO₂** (`ppm`) & **VOC** curves, and synchronized touch/hover crosshair scrubbing.
- **Active Room Priority & Sensor Averaging (`Pick a Room` / `Follow Me`)**: One-tap mode switching (`select.*_priority_mode`), per-room priority switches (`switch.*_room_priority`), built-in thermostat room inclusion switch, coalesced optimistic writes, automatic `SelectedRooms` restoration when returning from `FollowMe`, and `sensor.*_active_priority_rooms`.
- **Whole-Home Humidifier & Dehumidifier Controls**: Writable target humidity sliders (`number.*_humidifier_setpoint`, `number.*_dehumidifier_setpoint`) and on/off toggles (`switch.*_humidification`, `switch.*_dehumidification`) synced directly in the Thermostat card, plus live running binary sensors, deadband, away dehumidification setpoints, window frost/condensation protection, and real-time SignalR `Humidification` push merging.
- **EIM Duct Temperature Probes & Multi-Stage HVAC Telemetry**: Live **Discharge** (supply), **Return**, and **ΔT** (`duct_temperature_delta`) sensors with real-time SignalR `DuctTemperature` merging, individual stage relay sensors (`stage_1_active`–`stage_4_active`), `backup_heat_active`, `hvac_status_summary`, and standalone `select.*_fan_mode`.
- **RedLINK EIM & Wireless Room Sensor (`Model 4354`) Fixes**: Resolves off-by-one `AccessoryId` SignalR push routing when an Equipment Interface Module (`Type: "EI"`) occupies `AccessoryId: 1`, and accurately tracks wireless sensor motion/occupancy.
- **Local Wall-Unit vs. Priority-Averaged Telemetry & Fault Thresholds**: Separate sensors for local thermostat temperature/humidity, 3-decimal thermistor readings, high/low temp & humidity alert thresholds, filter life, and backlight intensity.

<table>
  <tr>
    <th align="center">Augmented Dashboard Card</th>
    <th align="center">Expanded History &amp; Runtime Graph</th>
    <th align="center">More-Info Flyout &amp; Customize Drawer</th>
  </tr>
  <tr>
    <td align="center" valign="top">
      <img src="docs/images/thermostat-card-augmented.png" width="280" alt="Augmented Resideo Thermostat dashboard card" />
    </td>
    <td align="center" valign="top">
      <img src="docs/images/thermostat-history-graph.png" width="280" alt="Expanded Resideo History &amp; Runtime graph showing temp/humidity, HVAC stage runtime swimlanes, and air quality" />
    </td>
    <td align="center" valign="top">
      <img src="docs/images/thermostat-flyout-customize.png" width="280" alt="Thermostat More-Info flyout with Customize drawer" />
    </td>
  </tr>
</table>

---

## Rapid Development, Feature Requests & Capturing Diagnostics

This fork is under **active, rapid development** to expand support for additional Resideo hardware, EIM accessories, SignalR push events, and Lovelace UX improvements.

- **Request a feature, enhancement, or hardware support:** [Open an issue](https://github.com/redux777/resideo-connect/issues) describing your thermostat/EIM/sensor setup and the behavior you'd like to see.
- **Report a bug or unsupported device:** Attach your Home Assistant version, **Resideo Connect** integration version, debug logs (if applicable), and a diagnostics capture.
- **Want to try the original upstream release?** You can always compare against [`sfcodes/ha-resideo`](https://github.com/sfcodes/ha-resideo).

### How to Capture Diagnostics

Because Resideo's consumer API is undocumented, the integration includes a built-in traffic recorder that safely captures live snapshots, pushes, and command confirmations **without needing a proxy or rooted phone**:

1. **Trigger the behavior first** (since recording starts fresh whenever the integration reloads or Home Assistant restarts): change the setting or operate the accessory in the **Resideo Connect** mobile app (or Home Assistant) and wait ~5–10 seconds for the SignalR push/confirmation to arrive.
2. In Home Assistant, go to **Settings → Devices & Services → Resideo Connect** (or open any thermostat device page) → click **⋮** → **Download diagnostics**.
3. Attach the downloaded `.json` file to your GitHub issue. Tokens, MAC addresses, serial numbers, emails, phone numbers, addresses, and room/device names are automatically scrubbed (`**REDACTED**`) before the file leaves Home Assistant, and it includes the exact live `pushes`, `writes`, and `drift` records needed to add support cleanly.

---

## What you get

Each thermostat becomes a Home Assistant device, and every wireless room sensor gets one too. Entities only appear when your hardware actually supports them — no dead tiles.

<img align="right" width="300" src="docs/images/device-page.png" alt="Resideo thermostat device page in Home Assistant">

### Thermostat

| Entity | Type | Notes |
| --- | --- | --- |
| Thermostat | `climate` | Current temperature & humidity; heat / cool / off (+ auto where supported); target temperature or range; fan **Auto / Circulate / On**; presets **None / Temporary hold / Permanent hold** |
| Indoor / Outdoor temperature | `sensor` | Shown in your Home Assistant unit system (°F/°C), plus local wall-unit temperature & high-precision thermistor reading |
| Indoor / Outdoor humidity | `sensor` | Plus local wall-unit humidity |
| Discharge / Return duct temperature & ΔT | `sensor` | Exposed when EIM supply/return duct probes are wired (`DuctTemperature`) |
| Humidifier / Dehumidifier | `switch`, `number`, `binary_sensor`, `sensor` | On/off toggles (`humidifier/status`, `dehumidifier/status`), writable target setpoints, live running states, deadband, away dehumidification, and window condensation protection |
| Active HVAC stages (1–4) | `binary_sensor`, `sensor` | Individual stage relay binary sensors (`StagesOn[0..3]`) and active demand mode |
| HVAC status summary | `sensor` | Human-readable running mode, active stage, demand %, and backup heat status |
| Backup heat active | `binary_sensor` | `On` when electric aux or secondary fossil-fuel backup heating is energized |
| Priority mode & Room priority | `select`, `switch`, `sensor` | Switch between **PickARoom** and **FollowMe**, toggle individual rooms in/out of temperature averaging, and view active priority rooms |
| Fan mode | `select` | Standalone **Auto / Circulate / On** fan mode selector under **Controls** |
| Carbon dioxide, VOC | `sensor` | Air-quality sensor models only |
| Connectivity | `binary_sensor` | Reports **Disconnected** when the thermostat drops offline |
| Fan, Circulation fan | `binary_sensor` | Whether air is moving, and why |
| Adaptive recovery active | `binary_sensor` | Pre-heating/cooling ahead of a schedule period |
| Air filter, Fault | `binary_sensor` | Alerts when maintenance or a fault is reported |
| Feels Like | `switch` | Target the perceived (feels-like) temperature instead of the measured one |
| Adaptive recovery | `switch` | a.k.a. Smart Response |
| Schedule | `switch` | Follow or ignore the programmed schedule |
| Emergency heat | `switch` | Shown only when the thermostat reports emergency-heat support |
| Heat/Cool setpoint min & max | `number` | Guardrails for the setpoint range |
| Freeze protection floor | `number` | A 35–45 °F "pipes shall not freeze" floor |

<details>
<summary>The nerd drawer: ~60+ diagnostic entities, if you're into that</summary>

Heat/Cool setpoint, Hold status, Equipment status, EIM status, Demand, Current stage, Active stages,
Air / CO2 / VOC / Humidity quality, Schedule period / day / type, Backlight & backlight intensity,
Room priority & active priority rooms, Air filter remaining & filter life, High/Low temperature and
humidity alert thresholds, Firmware (+ status, last updated), Faults, Signal strength, Heat/cool
mode, Fan reason, Demand response, Adaptive recovery mode, Ventilation & ventilation-boost timers,
Language, Registered, Last connectivity change, Heating/Cooling system & stages, Temperature units,
Matter status, Priority status — plus Vacation hold, Freeze protection, Away mode, Dehumidification
away active, and Commercial mode binary sensors.

</details>

### Wireless room sensors

| Entity | Type | Notes |
| --- | --- | --- |
| Temperature, Humidity | `sensor` | Per-room readings the thermostat averages |
| Carbon dioxide, VOC | `sensor` | Air-quality sensor models only |
| Motion, Occupancy | `binary_sensor` | Tracks live `MotionDet` and EIM off-by-one SignalR routing for `Model 4354` sensors |
| Room priority | `switch` | Include or exclude this room from active thermostat priority averaging (`SelectedRooms`) |
| Exclude motion / Exclude temperature | `switch` | Drop this room from occupancy/averaging (`accessoryValue`) |
| Occupancy sensitivity | `select` | Takes effect at the sensor's next check-in (battery life comes first) |
| Battery, Signal strength, Status | `sensor` | Diagnostic |

---

<!-- ha-marketplace:exclude-start -->
## Installation

The one-click way:

[![Open your Home Assistant instance and open a repository in the Marketplace.](https://my.home-assistant.io/badges/marketplace_repository.svg)](https://my.home-assistant.io/redirect/marketplace_repository/?owner=redux777&repository=resideo-connect&category=integration)
[![Open your Home Assistant instance and open this repository inside the Home Assistant Community Store.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=redux777&repository=resideo-connect&category=integration)

The clicking-around way:

1. HACS → Integrations → ⋮ → **Custom repositories** → add
   `https://github.com/redux777/resideo-connect`, category **Integration**.
2. Install **Resideo Connect**, then restart Home Assistant.

<details>
<summary>No HACS? The copy-paste classic</summary>

Copy `custom_components/resideo/` from the latest release into your Home Assistant
`config/custom_components/` directory and restart. The integration is fully self-contained —
the async API client (`aioresideo`) is vendored inside it, and the only runtime dependency is
`aiohttp`, which Home Assistant already provides.

</details>
<!-- ha-marketplace:exclude-end -->

---

## Configuration

[![Open your Home Assistant instance and start setting up a new integration.](https://my.home-assistant.io/badges/config_flow_start.svg)](https://my.home-assistant.io/redirect/config_flow_start/?domain=resideo)

Or: Settings → Devices & Services → **Add Integration** → **Resideo Connect**. Sign in however you
like:

- **Email and password** — the same login you use in the **Resideo Connect** app (formerly
  **First Alert**; sent only to Resideo's own sign-in endpoint, and only the resulting refresh
  token gets stored). Try this first.
- **Sign in with your browser** — opens Resideo's own sign-in page so you log in there
  instead, then you paste the redirect back. Slower, but it's the one that works when
  Resideo's bot detection blocks the direct login (see [Troubleshooting](#troubleshooting)).
- **Refresh token** — already have an Auth0 refresh token and prefer pasting to typing? Go
  for it.

Picking one isn't a commitment: any failed attempt puts you back on this list, with an
explanation of what went wrong, so you can switch paths without restarting setup.

One entry per account — adding the same account twice gets politely rejected. And if the token
ever dies (password change, revocation), you get a re-authentication prompt instead of a
silently broken integration.

---

## Data updates

This integration is `cloud_push`: after one REST bootstrap against Resideo's
native API at `api.ha.resideo.com` (the same backend the **Resideo Connect** / **First Alert** app
uses), it parks on a persistent Azure SignalR stream — so thermostat, app, and schedule changes
land in Home Assistant in **~1–3 seconds**, including the ones someone makes on the wall. Your
own commands show up instantly (optimistically), get confirmed by the stream, then double-checked
by a quiet reconcile — no flicker, no stale values.

If the stream can't be established, setup fails and retries — there's no polling fallback;
this integration simply doesn't poll.

---

## Supported devices

Sign in with your **Resideo Connect** account (formerly **First Alert**). Confusingly, that is
**not** the older app called _Resideo_ (formerly _Honeywell Home_), which lives on a separate
legacy system this integration can't use. Here's each:

<table>
<tr>
<td width="50%" align="center" valign="top">

**✅ Resideo Connect (formerly First Alert)** — the current app, use this one

<img src="docs/images/app-new-first-alert.png" width="230" alt="The Resideo Connect app (formerly First Alert) — Resideo's current app for these thermostats">

[Google Play](https://play.google.com/store/apps/details?id=com.resideo.firstalert) · `com.resideo.firstalert`

</td>
<td width="50%" align="center" valign="top">

**❌ Resideo** (formerly Honeywell Home) — the older app, can't be used here

<img src="docs/images/app-old-resideo.png" width="230" alt="The older Resideo app, formerly Honeywell Home">

[Google Play](https://play.google.com/store/apps/details?id=com.honeywell.android.lyric) · `com.honeywell.android.lyric`

</td>
</tr>
</table>

If a thermostat shows up in your **Resideo Connect** (formerly **First Alert**) app, this
integration can drive it. That includes:

| Thermostat | Status |
| --- | --- |
| **ElitePRO S1200 Smart**, **X8S Smart** — with EIM & wireless room sensors | ✅ Built and tested against these |
| **T9 / T10 Smart** and newer models | ☑️ Expected to work — open an issue with diagnostics if anything is missing |
| **T5**, **T5+**, **T6**, **T6R Smart** | ☑️ Work when set up in **Resideo Connect** (formerly **First Alert**) |

Smoke detectors and other Resideo products aren't supported yet — if you own one and want to
help wire it up, attach a diagnostics capture to an issue or PR!

### If setup doesn't work

There are three reasons it can fail, each with a clear symptom.

**1. The thermostat is an older Lyric one.** A few Honeywell thermostats — the **Lyric Round**
and other older **Lyric**-branded units — run on a separate, older Resideo cloud that this
integration can't reach. It's not about the model number: a **T5** or **T6** set up in
**Resideo Connect** (formerly **First Alert**) is fine; a **Lyric**-branded thermostat is not.
The quick test is which app shows it — if it appears in **Resideo Connect**, it works here. If it
only shows in the legacy **Resideo** app (the one formerly called **Honeywell Home**), a supported
model can be moved over by following [Resideo's instructions][switch-apps]; a **Lyric**-branded one
can't, so use Home Assistant's built-in [Lyric](https://www.home-assistant.io/integrations/lyric/)
integration for those.

> **Symptom:** sign-in succeeds, then setup fails with _"No supported thermostats in this
> Resideo account."_

**2. Your account is on Resideo's older login.** The **Resideo Connect** (formerly **First Alert**)
app uses a newer login, and the old one — behind the legacy **Resideo** app (formerly **Honeywell
Home**) — is a completely separate sign-in. Until your thermostat is moved over, the same email and
password that work in the old app are rejected here. **Fix:** move it over by following Resideo's
own guide, [Switching from the Resideo app to the First Alert / Resideo Connect app][switch-apps],
then sign in here again.

> **Symptom:** sign-in is **rejected**, even though the password is definitely right.

**3. Resideo Connect isn't available in your country.** Resideo only offers **Resideo Connect**
(formerly **First Alert**) in the Americas, a few Gulf states, and India. Elsewhere — **all of
Europe, the UK, Australia, and New Zealand** — Honeywell Home thermostats are set up in the legacy
**Resideo** app (formerly **Honeywell Home**), on the older system this integration can't reach.
Moving the thermostat over, the fix for reason 2, isn't possible from these countries, because
the app isn't offered in local app stores. There's no workaround on this integration's side; Home
Assistant's built-in [Lyric](https://www.home-assistant.io/integrations/lyric/) integration is the
remaining route.

> **Symptom:** you can't find Resideo Connect / First Alert in your app store, and sign-in here
> is **rejected** even though your legacy **Resideo** app login works.

[switch-apps]: https://www.resideo.com/us/en/support/if-i-switch-from-the-resideo-app-to-the-first-alert-app-what-will-happen-to-my-current-integrations/

> [!NOTE]
> **Total Connect Comfort** (older thermostats) and **Total Connect 2.0** (security systems) are
> separate Resideo products with their own accounts — not the same login. Those credentials
> won't work here.

---

## Troubleshooting

**Something acting up? Grab a debug log.** Settings → Devices & Services → **Resideo Connect** →
**Enable debug logging**. (Flip it off again and Home Assistant hands you the captured log.)
YAML fans:

```yaml
logger:
  logs:
    custom_components.resideo: debug
```

**Download diagnostics.** See [How to Capture Diagnostics](#how-to-capture-diagnostics) above:
Settings → Devices & Services → **Resideo Connect** → ⋮ → **Download diagnostics**. Do the action
first in the **Resideo Connect** app or Home Assistant, then download so the recent pushes and
commands are captured.

**Filing an issue?** Bring receipts: the Home Assistant and integration versions, the
diagnostics file, and a debug log covering the moment things went sideways.

**Sign-in fails with a CAPTCHA.** Resideo's sign-in sometimes decides a login looks like a bot
and demands a CAPTCHA, which Home Assistant has no way to solve — it will say so. It's not your
password; ordinary bad credentials get their own distinct message, so the two are never
confused.

The CAPTCHA message comes with the other sign-in methods listed right underneath it, **Sign in
with your browser** first. It hands you Resideo's real sign-in page, you log in
there like any other website, and you paste the resulting redirect back into Home Assistant. In
practice the CAPTCHA doesn't even appear — Resideo's bot detection is reacting to the headless
login, not to you. The step includes click-by-click instructions; the one thing that trips
people up is that your browser's Network panel has to be open **before** you sign in. And the
red "Failed to launch" error your browser may show afterwards is not a failure: it is the
redirect you are there to copy.

**Sign-in is rejected, but the same password works in your phone app.** Your account is still on
Resideo's older login — the one behind the legacy **Resideo** app (formerly **Honeywell Home**) —
not the newer one **Resideo Connect** (formerly **First Alert**) uses. Move your thermostat over by
following [Resideo's instructions][switch-apps], then sign in here again. See
[Supported devices](#supported-devices) for the three setup failures and their fixes.

**You can't find Resideo Connect / First Alert in your app store.** It isn't offered in your
country — Resideo doesn't publish it in Europe, the UK, Australia, or New Zealand. Thermostats
there run on the older system this integration can't reach; see
[Supported devices](#supported-devices).

**Setup fails with "No supported thermostats in this Resideo account."** Your sign-in worked —
the account just holds nothing this integration can drive. The message lists what it *did* find,
which is usually the giveaway; if that list is empty, or your thermostat only shows in the older
**Resideo** app (formerly **Honeywell Home**), see [Supported devices](#supported-devices). This
one doesn't retry on its own, because it isn't a temporary failure: sort out the account side,
then reload the entry.

(Versions up to 0.2.0 reported this as `No SignalR-capable thermostat locations found`. Same
cause — and that's *SignalR*, Microsoft's push-messaging service, not anything to do with
infrared.)

**"Cannot connect" during setup** usually means a firewall or proxy is eating outbound
WebSockets to `*.service.signalr.net`. The stream isn't optional, so un-block it and try
again.

**"Resideo's cloud is refusing requests", and everything went unavailable.** Every call is
coming back as HTTP 503, and Home Assistant raises a repair notice quoting whatever Resideo's
servers said. That response looks identical whether Resideo is having an outage or has simply
stopped serving the address this integration uses — so open the **Resideo Connect** app on your
phone, which settles it in seconds. If the app is broken too, it's an outage: wait, and everything
comes back on its own. If the app works normally, the endpoint has most likely been retired
and you need a newer version of this integration. Resideo did precisely that in September
2026, moving the consumer API to a new host and leaving the old one answering "The API is
temporarily down for planned maintenance" indefinitely — which is why the notice never tells
you that waiting will help.

Resideo posts confirmed outages at [status.resideo.com](https://status.resideo.com). Treat a
green status page as weak evidence, though: it reported every service operational — "First
Alert App" included — right through the September 2026 move, while the retired host had
already been refusing every request for well over a day. The phone app is the reliable test.

---

## Known limitations

> [!WARNING]
> **Unofficial & reverse-engineered.** This integration mimics the mobile app against an
> undocumented API; Resideo may change or cut off access at any time. Use at your own risk.

- **The Resideo cloud speaks Fahrenheit**, whatever your thermostat or app displays. Home
  Assistant converts everything to your configured unit system, so Celsius households see
  °C throughout — but the handful of °F-native controls (like the freeze-protection floor)
  step in whole °F. The one exception is outdoor temperature, which Resideo's weather service
  sends in your account country's local unit; the integration reads that country and labels
  it to match.
- **Temporary hold** only exists while a schedule is enabled and followed; with the schedule
  off, setpoint changes are permanent holds — exactly like the app.
- **Vacation hold** and **Hold until** show up when the device reports them, but can't be
  started from Home Assistant yet.

---

## Removing the integration

Leaving? No hard feelings. Settings → Devices & Services → **Resideo Connect** → ⋮ → **Delete**. If
you also delete the files, restart afterwards. Devices that vanished from your Resideo account
can be removed one-by-one from their device pages.

---

## Development

PRs and bug reports welcome — the setup is the usual:

```bash
python -m venv .venv && source .venv/bin/activate
pip install ruff -r requirements.txt -r requirements.test.txt
ruff check .
pytest   # tests/aioresideo (client) + tests/resideo (HA integration layer)
```

Resideo documents none of this API, so every claim about it rests on a recording of what the
cloud really sent. You don't need a proxy or a rooted phone to make one: the integration
records its own traffic, and `scripts/evidence.py` turns a diagnostics download into a test
fixture. [`CONTRIBUTING.md`](CONTRIBUTING.md) walks through it, whether you want to add
support for your hardware or just hand over the data so someone else can.

The vendored client has its own docs in [`docs/CLIENT.md`](docs/CLIENT.md) and the full
reverse-engineered protocol/schema specification in
[`docs/resideo-api-spec.md`](docs/resideo-api-spec.md). The repo doubles
as a local Home Assistant dev instance under `config/` (gitignored), with
`config/custom_components` symlinked to `custom_components/` so your edits load live.

**Releasing:** versioning is driven from `manifest.json` via `bump2version`
(`.bumpversion.cfg`). Run the **Release** GitHub Action (choose patch/minor/major) — it runs
the tests, bumps the version, pushes a `vX.Y.Z` tag, and drafts a GitHub Release. HACS installs
from releases.

---

## Contributors & Credits

- **[@redux777](https://github.com/redux777)** — Maintainer of **Resideo Connect** (`redux777/resideo-connect`).
- **[@sfcodes](https://github.com/sfcodes)** — Original author and maintainer of [`sfcodes/ha-resideo`](https://github.com/sfcodes/ha-resideo), whose reverse-engineering and clean architecture made this integration possible.
- **Antigravity (Google DeepMind)** — AI engineering contributor (protocol reverse-engineering, RedLINK EIM & room-priority controls, humidification/duct telemetry, and the bundled Lovelace Thermostat card & SVG history graphing engine).

---

## License

[MIT](LICENSE). Go build something cozy.
