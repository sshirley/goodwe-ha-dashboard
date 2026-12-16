# Contract: entities the dashboards consume

Dashboards may reference only the entities below (and the user's mapped `weather.*` entity via
`sensor.gwd_settings`). `tools/check_dashboards.py` enforces this in CI. Adding to this list is
a minor change; renaming or removing is a breaking change noted in the release notes.

| Area | Entities |
|------|----------|
| Settings | `sensor.gwd_settings` |
| Detection | `binary_sensor.gwd_has_battery`, `gwd_has_backup`, `gwd_has_meter`, `gwd_has_tariff`, `gwd_pv{1..16}_in_use` |
| Live power | `sensor.gwd_pv_power`, `gwd_grid_power`, `gwd_load_power`, `gwd_battery_power`, `gwd_battery_soc`, `gwd_battery_state`, `gwd_pv{n}_voltage`, `_current`, `_power` |
| Energy | `sensor.gwd_pv_energy`, `gwd_grid_import_energy`, `gwd_grid_export_energy`, `gwd_battery_charge_energy`, `gwd_battery_discharge_energy`, `gwd_load_energy`, `gwd_balance_check` |
| Money | `sensor.gwd_import_price`, `gwd_export_price`, `gwd_generation_value`, `gwd_export_earnings`, `gwd_self_consumption_saving` |
| Status | `sensor.gwd_status`, `gwd_grid_status`, `gwd_work_mode`, `gwd_last_update`, `gwd_fault_text`, `gwd_warning_text`, `binary_sensor.gwd_alert` |
| Devices | `sensor.gwd_ac_*`, `gwd_backup_*`, `gwd_temp_*`, `gwd_battery_*` |
| Peaks | `sensor.gwd_peak_pv`, `gwd_peak_load`, `gwd_peak_charge`, `gwd_peak_discharge`, `gwd_peak_import`, `gwd_peak_export` |
| Environment | `sensor.gwd_co2_avoided`, `gwd_coal_saved`, `gwd_trees` |
| Helpers | `input_select.gwd_period`, `input_datetime.gwd_day`, Controls staging helpers and `script.gwd_apply_*` |

Units: power in W, energy in kWh, money in the settings currency. Signs: grid + = import,
battery + = discharge, whatever the source convention.
