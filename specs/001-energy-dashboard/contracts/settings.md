# Contract: settings.yaml

The only file a user edits. Shipped as `goodwe_dashboard/settings.example.yaml`; the user copies
it to `settings.yaml`, which upgrades never overwrite.

## Shape

```yaml
template:
  - sensor:
      - name: gwd_settings
        unique_id: gwd_settings
        state: "1"            # settings schema version
        attributes:
          # Live power
          pv_power: sensor.goodwe_pv_power
          grid_power: sensor.goodwe_meter_active_power_total
          load_power: sensor.goodwe_house_consumption
          battery_power: sensor.goodwe_battery_power      # "" if no battery
          # ... other keys from data-model.md, each with a comment
          pv_prefix: sensor.goodwe_pv
          grid_import_negative: true
          battery_discharge_positive: true
          currency: EUR
          export_price: 0.0
          import_bands: []    # e.g. [{start: "08:00", end: "17:00", price: 0.38}, ...]
```

## Rules

1. Every key in `settings.example.yaml` is present; unknown keys are ignored.
2. A value is an entity ID, an empty string (component absent), a number, a boolean or the
   band list, as data-model.md says for that key.
3. Defaults match the entity names the GoodWe integration creates for a device named
   "GoodWe", so most users only change names if they renamed the device.
4. The state is the schema version. When a release adds keys, it bumps the version, and the
   dashboard shows a notice if the user's `settings.yaml` is older than the package expects.
5. No other shipped file contains an installation-specific value (Constitution II); CI checks
   this.
