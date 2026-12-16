# Data Model: GoodWe Energy Dashboard

The "data" is Home Assistant entities. Three layers sit between the user's GoodWe entities and
the dashboards. Exact names and attributes are in [contracts/](contracts/).

```text
User's GoodWe entities ──► Settings (gwd_settings) ──► Proxies & detection (gwd_*) ──► Dashboards
 (any names)                one file the user edits     same for every install         reference gwd_* only
```

## Settings

`sensor.gwd_settings`, defined in the user's `settings.yaml`. State: settings version.
Attributes, grouped:

| Group | Keys | Rules |
|-------|------|-------|
| Live power | `pv_power`, `grid_power`, `load_power`, `battery_power` | Entity IDs; `grid_power` and `battery_power` required for the flow |
| Battery | `battery_soc`, `battery_soh`, `battery_voltage`, `battery_current`, `battery_mode`, cell and limit sensors | Empty string = no battery |
| Energy counters | `pv_energy_total`, `grid_import_total`, `grid_export_total`, `battery_charge_total`, `battery_discharge_total`, `load_energy_today` | Must be energy sensors that only go up (load resets daily) |
| PV strings | `pv_prefix` | Pattern such as `sensor.goodwe_pv`; slot *n* reads `<prefix><n>_voltage`, `_current`, `_power` |
| Inverter | AC, backup and temperature sensors; `work_mode`, `grid_mode`, `errors`, `warning_code` | Empty = card hidden |
| Controls | `operation_mode`, `depth_of_discharge`, `export_limit`, `charge_current`, `clock_sync` | Empty = control hidden |
| Signs | `grid_import_negative` (default true), `battery_discharge_positive` (default true) | Booleans |
| Tariff | `currency`, `export_price`, `import_bands` | Bands: list of `{start, end, price}`, `HH:MM`, may cross midnight; must cover 24 h; empty = money unavailable |
| Environment | `co2_kg_per_kwh` 0.997, `coal_kg_per_kwh` 0.404, `trees_per_kwh` 0.045 | Numbers |
| Other | `weather` | Optional `weather.*` entity |

## Detected components

Binary sensors, recomputed from live data (FR-019, FR-021):

| Entity | On when | Off when |
|--------|---------|----------|
| `gwd_has_battery` | SOC mapped, numeric, battery voltage > 0 | Not seen for 1 day, or unmapped |
| `gwd_pv{n}_in_use` (n = 1–16) | Voltage > 50 V or power > 10 W | Not seen for 14 days |
| `gwd_has_backup` | Backup power mapped and numeric | Unmapped or unavailable |
| `gwd_has_meter` | Grid power mapped and numeric | Unmapped or unavailable |
| `gwd_has_tariff` | Bands parse and cover 24 h | Otherwise |

State transitions: off → on immediately on the first qualifying reading; on → off only after
the hold period, so a cloudy day or a restart never hides a string.

## Proxies

Mirror a mapped source with normalised sign and units, plus `unavailable` when the source is.

- **Live power** (W, `measurement`): `gwd_pv_power`, `gwd_grid_power` (+ = import),
  `gwd_load_power`, `gwd_battery_power` (+ = discharge), `gwd_battery_soc`, string slots.
- **Energy** (kWh, `total_increasing`): `gwd_pv_energy`, `gwd_grid_import_energy`,
  `gwd_grid_export_energy`, `gwd_battery_charge_energy`, `gwd_battery_discharge_energy`,
  `gwd_load_energy`. Period totals are statistics of these.
- **Status**: `gwd_status` (running, fault, offline), `gwd_grid_status`, `gwd_work_mode`,
  `gwd_last_update`, `gwd_alert` (binary, fault or warning non-zero).

## Derived figures

| Entity | Formula |
|--------|---------|
| `gwd_import_price`, `gwd_export_price` | Band containing now; export flat |
| `gwd_self_supply_power` | max(0, load − grid import) |
| `gwd_*_value_rate` | power (kW) × price → currency/h, for generation value, export earnings, saving |
| `gwd_*_value` | Riemann integral of the rate → cumulative currency (`total_increasing`) |
| `gwd_co2_avoided`, `gwd_coal_saved`, `gwd_trees` | lifetime PV × factor |
| `gwd_balance_check` | PV + import − export + discharge − charge (daily) |
| Peaks | Statistics max/min of live power since midnight |

## Helpers

`input_select.gwd_period` (Day, Week, Month, Year, All); `input_datetime.gwd_day` (curve day);
staged control helpers for the Controls dashboard.
