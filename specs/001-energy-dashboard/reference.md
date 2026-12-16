# Reference: SEMS+ inventory, reconciliation and entity mapping

Evidence for [spec.md](spec.md), gathered on the maintainer's system in December 2026 by
walking through the SEMS+ web portal and comparing it with the entities of Home Assistant's
GoodWe integration. SEMS+ was used only to decide what to show and to check the local numbers;
the dashboard never reads from it.

## Test system (example only)

This is the maintainer's system, used to collect the evidence below. The dashboard does not
assume any of it: component counts and sizes are detected from each user's own live data
(spec FR-019, FR-021).

| Component | Model | Notes |
|-----------|-------|-------|
| Inverter (all-in-one hybrid, single phase) | GW5K-EHA-G20 | 5 kW, 2 MPPTs in use |
| Battery | 3 racks: GW5.1-BAT-D-G20, GW8.3-BAT-D-G20, GW5.1-BAT-D-G20 | 18.5 kWh total |
| Smart meter | GoodWe meter | At the grid connection point |
| Dongle | WiFi/LAN Kit-20 | Serves both SEMS+ and local polling |
| PV array | — | 10.68 kWp |

The GoodWe integration exposes about 170 entities on this system, including 5 controls:
operation mode, on-grid depth of discharge, grid export limit, battery charge current limit
and clock sync.

## SEMS+ station dashboard inventory

| Widget | What it shows |
|--------|---------------|
| Header | Station status, grid status, device count |
| Weather | Current conditions, 7-day forecast, sunrise and sunset |
| Energy flow | Grid, solar, load and battery kW, SOC, battery state, refresh time |
| Quick controls | Working mode, immediate charging, SOC limit protection |
| Overview (Day/Week/Month/Year/All) | Generation, generation revenue, export, export revenue, import, consumption |
| Environmental contributions | Coal saved, trees, CO₂ reduction (lifetime) |
| Power curve (day) | 1-minute PV, load, battery and grid power; SOC; tariff bands; status bars; peaks |
| Energy monitoring | Bars per day: generation, consumption, charge, discharge, export, import |
| Heatmap | Calendar of daily generation |
| Consumption donuts | Self-consumed vs exported; PV and battery vs grid supply |
| Energy Sankey | Sources to destinations in kWh and % |

Device pages (inverter, battery racks), alarms, scenes, data comparison and reports were also
reviewed; see the spec's Out of Scope for what is not carried over.

## Reconciliation: SEMS+ vs Home Assistant (same evening)

| Quantity | SEMS+ | HA entity | HA value | Verdict |
|----------|-------|-----------|----------|---------|
| PV generation, today | 3.1 kWh | `today_s_pv_generation` | 3.1 kWh | Match |
| Battery charge, today | 16.0 kWh | `today_battery_charge` | 16.0 kWh | Match |
| Battery discharge, today | 13.9 kWh | `today_battery_discharge` | 13.9 kWh | Match |
| Grid import, today | 39.9 kWh | `today_energy_import` | 17.4 kWh | Wrong source: AC into the inverter, not the grid |
| Grid export, today | 0.0 kWh | `today_energy_export` | 17.3 kWh | Wrong source: inverter AC output |
| Consumption, today | 39.8 kWh | `today_load` | 39.7 kWh | Match |
| Grid export, lifetime | 879.5 kWh | `meter_total_energy_export` | 879.5 kWh | Match |
| Grid import, lifetime | 2,807.5 kWh | `meter_total_energy_import` | 2,808.6 kWh | Match (timing) |
| PV generation, lifetime | 3,638.2 kWh | `total_pv_generation` | 3,660.8 kWh | +0.6% |
| Consumption, lifetime | 5,028.5 kWh | `total_load` | 4,113.1 kWh | −18%, not used |

Conclusions:

- Grid import and export MUST come from the `meter_*` entities. The inverter's own
  `today/total_energy_import/export` count AC flow at the inverter port.
- Consumption uses `today_load`, not the lifetime `total_load` counter. A balance check
  (PV + import − export + discharge − charge) is useful alongside it; about 1 kWh/day of
  difference is expected conversion loss.
- Sign conventions on this system: grid power negative = importing; battery power positive =
  discharging. Evidence: `house_consumption` = PV + `battery_power` − `active_power` only holds
  with those signs.
- HA sees the battery as one bank whatever the number of modules; per-module data is
  cloud-only.
- HA creates entities for PV1–PV16 whatever is wired; on this system only PV1 and PV2 carry
  power. Which strings are in use therefore has to be detected from live values, not from
  which entities exist.

SEMS+ derived figures, for comparison: generation value = PV kWh × export rate; export
earnings = meter export kWh × export rate; CO₂ 0.997 kg, coal 0.404 kg and 0.045 trees per PV
kWh. The SEMS+ self-consumption saving is time-of-use weighted; its exact formula is not
published, so FR-004 defines its own.

## Mapping: dashboard inputs to default entity names

Default names assume the GoodWe device is named "GoodWe" (prefix `sensor.goodwe_`, omitted
below). Classes: Direct = existing entity; Derived = helper, template or statistics;
Partial = only some of it exists locally.

| Dashboard input | Class | Default source |
|-----------------|-------|----------------|
| Solar power | Direct | `pv_power` |
| Grid power | Direct | `meter_active_power_total` (negative = import) |
| Home power | Direct | `house_consumption` |
| Battery power | Direct | `battery_power` (positive = discharging) |
| SOC, battery state | Direct | `battery_state_of_charge`, `battery_mode` |
| Status | Direct | `work_mode`, `grid_mode`, `on_grid_mode` |
| Working mode control | Direct | `select.goodwe_inverter_operation_mode` |
| Other controls | Partial | `number.goodwe_depth_of_discharge_on_grid`, grid export limit, battery charge current, clock sync |
| Generation by period | Derived | `today_s_pv_generation`; period meters on `total_pv_generation` |
| Import / export by period | Derived | Period meters on `meter_total_energy_import` / `_export` |
| Consumption by period | Derived | `today_load`; period meters on it |
| Charge / discharge by period | Derived | `today_battery_charge` / `_discharge`; period meters |
| Money | Derived | Energy × tariff at the time |
| Power curve | Direct | History of the live-power entities and SOC |
| Tariff bands | Derived | Time-based price sensors from the tariff |
| Peaks | Derived | Daily max/min statistics |
| Inverter AC and backup | Direct | `on_grid_l1_*`, `back_up_l1_*` |
| PV strings | Direct | `pv1_*` … `pv16_*` voltage, current, power; shown only when in use |
| Temperatures | Direct | `inverter_temperature_air`, `_module`, `_radiator` |
| Battery health | Direct | `battery_state_of_health`, `battery_voltage`, `battery_*_cell_*`, `battery_charge_limit`, `battery_discharge_limit` |
| Faults | Partial | `errors`, `warning_code`, `battery_error`, `battery_warning`, `diag_status` |

## Candidate cards (input to /speckit-plan)

Chosen with the maintainer in December 2026; the plan confirms or replaces them. ApexCharts
card is excluded because it was archived on 4 Dec 2026.

| Widget | Card | Fallback |
|--------|------|----------|
| Live flow (FR-001) | Home Flow Card (beta, provisional) | Power Flow Card Plus |
| Status, controls (FR-002, FR-016) | Mushroom cards | Built-in tile cards |
| Period totals (FR-003, FR-004) | Energy Period Selector Plus with built-in statistic cards | Built-in energy date picker |
| Power curve (FR-007) | Plotly Graph Card | Built-in history graph |
| History bars (FR-011) | Energy Custom Graph | Built-in statistics graph |
| Heatmap, donuts (FR-012, FR-009) | Statistics Graph Chart Card | Built-in energy gauges |
| Sankey (FR-010) | Built-in energy Sankey card | Sankey Chart Card |
| Devices (FR-013 to FR-015) | Built-in tile and entities cards | — |
| Weather (FR-006) | Built-in weather forecast card | Clock Weather Card |
