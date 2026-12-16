# Research: GoodWe Energy Dashboard

Phase 0 decisions for [plan.md](plan.md). Checked against Home Assistant 2026.12 and public
documentation on 2026-12-16. Items marked **verify** are confirmed in the first implementation
task for that card, with the stated fallback ready.

## R1. One place for the user's entity mapping and tariff

- **Decision**: The user edits a single file, `goodwe_dashboard/settings.yaml`. It defines one
  template sensor, `sensor.gwd_settings`, whose attributes hold the user's entity IDs, sign
  options and tariff. Every other entity in the package is a *proxy* (`sensor.gwd_*`,
  `binary_sensor.gwd_*`) that reads its source through
  `states(state_attr('sensor.gwd_settings', '<key>'))`. Dashboards reference only `gwd_*`
  entities.
- **Rationale**: Home Assistant YAML has no variables, and YAML anchors cannot substitute
  inside template strings. A settings entity gives one editable place that every template can
  read, keeps dashboards identical for everyone (Constitution II) and survives upgrades,
  because the shipped file is `settings.example.yaml` and the user's copy is never overwritten.
- **Alternatives considered**: YAML anchors (cannot reach inside templates); Decluttering Card
  templates (extra HACS dependency, mapping repeated per card); a JavaScript dashboard strategy
  (not plain YAML, Constitution III); editing entity IDs in every card (fails FR-017).

## R2. Period totals (FR-003, FR-011)

- **Decision**: Proxy energy sensors with `state_class: total_increasing` mirror the user's
  counters (lifetime PV, meter import and export, lifetime battery charge and discharge, daily
  load). Period totals use the built-in **statistic card** (`stat_type: change` with calendar
  periods day, week, month, year, and a fixed start for All). A built-in `input_select`
  (`input_select.gwd_period`) picks the period; visibility conditions show the matching row.
  History bars use the built-in **statistics graph card** (`chart_type: bar`, `period: day` or
  `month`).
- **Rationale**: All built-in (Constitution IV). Long-term statistics survive restarts
  (NFR-003). `total_increasing` treats the daily-load reset at midnight as a new cycle.
- **Alternatives considered**: utility meters per period (duplicates what statistics already
  give); Energy Period Selector Plus and Energy Custom Graph (custom cards; kept as optional
  enhancements only if the built-ins fall short in testing).

## R3. Money (FR-004)

- **Decision**: Template sensors compute live money *rates* in currency per hour
  (power in kW × price at that moment): generation value (PV × export rate), export earnings
  (grid export × export rate) and self-consumption saving (max(0, load − grid import) × import
  price). Built-in **integration** (Riemann sum) sensors turn each rate into a cumulative
  total; periods use statistic cards as in R2. The current import price is a template sensor,
  `sensor.gwd_import_price`, built from the tariff bands (bands may cross midnight).
- **Rationale**: Integrating price × power applies the tariff in force at each moment, so a
  tariff change affects money from that moment on (User Story 5, scenario 2). If no tariff is
  set, the rate sensors are unavailable, so money shows as unavailable rather than zero
  (Constitution V).
- **Alternatives considered**: energy × flat rate per period (wrong for time-of-use and tariff
  changes); Home Assistant energy dashboard costs (needs the user's energy settings and cannot
  express the self-consumption saving).

## R4. Detecting the user's hardware (FR-019, FR-021)

- **Decision**: Trigger-based template binary sensors decide what is present:
  - `binary_sensor.gwd_pv{n}_in_use` for string slots 1–16: turns on when the string's voltage
    exceeds 50 V or its power exceeds 10 W, and turns off automatically (`auto_off`) after
    14 days without that. Strings show from their first productive moment and disappear two
    weeks after being disconnected; trigger-based entities restore state across restarts.
  - `binary_sensor.gwd_has_battery`: on while the mapped state of charge is numeric and battery
    voltage is above 0; `auto_off` after 1 day of not seeing that, to avoid flicker.
  - `binary_sensor.gwd_has_backup`, `binary_sensor.gwd_has_meter`: on while the mapped entity
    exists and reports a number.
  An unmapped key (empty in settings) means the component is absent.
- **Rationale**: The GoodWe integration creates PV1–PV16 entities whatever is wired
  (see reference.md), so detection must use live values, not entity existence. Built-in card
  visibility conditions (`condition: state`) hide or show cards on these sensors.
- **Alternatives considered**: a user-entered string count or battery count (forbidden by
  FR-021); Auto-entities card (extra dependency).
- **Repeated YAML**: the 16 string slots are produced by `tools/generate.py` from one template
  and committed; CI fails if the committed files are out of date.

## R5. Live flow (FR-001)

- **Decision**: Home Flow Card (provisional, pinned) with Power Flow Card Plus as the fallback.
  Two variants of the card (with and without battery) sit behind visibility conditions on
  `binary_sensor.gwd_has_battery`. **Verify**: Home Flow Card release and HACS listing status at
  implementation time; if still unlisted beta, ship Power Flow Card Plus as the default and the
  Home Flow Card as an alternative file.
- **Rationale**: Decision from the requirements stage; both cards accept the same proxies.

## R6. Power curve (FR-007, FR-008)

- **Decision**: Plotly Graph Card, pinned: PV, load, battery and grid power, SOC on a second
  axis, and `sensor.gwd_import_price` drawn as a shaded step area. Day navigation uses an
  `input_datetime.gwd_day` helper with previous and next buttons, fed to the card's time
  offset. Peaks use built-in **statistics** sensors (max and min over today).
  **Verify**: the card's support for a templated time offset; fallback is a built-in history
  graph plus a date picker without SOC on a second axis.
- **Rationale**: No built-in chart combines two axes, shaded bands and day navigation.
  ApexCharts card is excluded (archived on 4 Dec 2026).

## R7. Devices, faults and extras (FR-005, FR-006, FR-009 to FR-015)

- **Devices**: built-in tile and entities cards on proxies; string cards per slot with
  visibility on `gwd_pv{n}_in_use`.
- **Faults**: use the integration's decoded text sensors where present; a template maps numeric
  warning codes to text otherwise; "last change" is the entity's `last_changed`.
- **Sankey (FR-010)**: the built-in energy Sankey card reads the user's Energy dashboard
  settings, so the README asks users to configure the Energy dashboard with their meter, PV and
  battery entities. Cards hide when it is not configured.
- **Heatmap and donuts (FR-012, FR-009)**: Statistics Graph Chart Card is evaluated during
  implementation; built-in gauges are the fallback. These are Could items.
- **Weather (FR-006)**: built-in weather forecast card on a user-mapped `weather.*` entity.
- **Environment (FR-005)**: template sensors from lifetime PV with factors in settings.

## R8. Controls, admin only (FR-016)

- **Decision**: Controls live on a second dashboard with `require_admin: true`. Each setting has
  a staged helper (`input_select` or `input_number`) and an Apply button whose tap action calls
  a script with `confirmation`. Nothing is written until the user confirms.
- **Rationale**: View-level visibility needs per-user IDs, which are install-specific
  (Constitution II). `require_admin` is a dashboard option that needs no IDs. Changing a
  `select` or `number` entity directly in its dialog has no confirmation step.

## R9. Packaging and installation on Home Assistant OS

- **Decision**: Everything ships in a `goodwe_dashboard/` folder copied into `/config`. The user
  adds two blocks to `configuration.yaml`: the package include and two YAML-mode dashboards
  (`dashboards:` entries with `mode: yaml`, which is unaffected by the 2026.8 removal of the
  top-level `lovelace: mode: yaml`). Custom cards are installed through HACS and stay in
  storage-mode resources, so users do not need `resource_mode: yaml`.
- **Polling**: the GoodWe integration polls every 10 s by default. The README follows the
  official guidance: turn off polling in the integration's system options and enable the
  package's optional automation that refreshes the integration every 30 s.
- **Copying files**: the Studio Code Server or Samba add-on, or a release zip. Git-based
  syncing is documented as optional.

## R10. Testing

- **CI on every push and pull request** (GitHub Actions):
  1. yamllint over the repository.
  2. Home Assistant's configuration check, run inside the official
     `ghcr.io/home-assistant/home-assistant:stable` container against `tests/config`, which
     loads the package with the demo settings.
  3. `tools/check_dashboards.py`: every entity referenced by the dashboards is a `gwd_*` entity
     defined by the package, and no installation-specific ID appears (Constitution II). The
     configuration check does not validate dashboard YAML, so this closes that gap.
  4. `tools/generate.py --check`: generated string slots are current.
- **Demo system** (`demo/`): fake GoodWe source sensors with different entity names, driven
  by an `input_select.demo_profile` (one string, no battery; two strings and battery; four
  strings and battery; inverter offline). Switching profiles at runtime exercises FR-019 and
  FR-021, and the different names exercise SC-006. Runs in a local Home Assistant container
  via `docker compose up`.
- **Real system**: the quickstart's checklist, run on the maintainer's HAOS install alongside
  the existing dashboard, plus the 7-day comparison for SC-001.
- **Alternatives considered**: frenck/action-home-assistant (convenient, but last updated in
  2023; running the official container directly avoids the dependency).
