# GoodWe HA Dashboard

A Home Assistant dashboard for GoodWe hybrid inverters. It gives you the same
at-a-glance and historical view as the GoodWe SEMS+ app (live energy flow, daily to yearly
totals, the day's power curve, savings and device health) using only Home Assistant's local
GoodWe integration. No cloud account, no internet needed.

> **Status:** in design. The specification is in
> [`specs/001-energy-dashboard/spec.md`](specs/001-energy-dashboard/spec.md). Nothing is
> installable yet.

## Principles

- **Local only.** Reads from the GoodWe integration on your network; never from SEMS+.
- **Works on your system.** It shows only the hardware you have (batteries, PV strings and so
  on) and picks up upgrades automatically. You map your entities and tariff in one place.
- **Plain YAML.** Everything is in this repo and installs on Home Assistant OS.

See the [constitution](.specify/memory/constitution.md) for the full set.

## Requirements (planned)

- Home Assistant 2026.1 or later (Home Assistant OS recommended)
- The core [GoodWe integration](https://www.home-assistant.io/integrations/goodwe/) set up for
  an ET/EH-family hybrid inverter and GoodWe meter

## Development

This project uses [Spec Kit](https://github.com/github/spec-kit): specify → plan → tasks →
implement, one folder per feature under `specs/`.

## Licence

MIT
