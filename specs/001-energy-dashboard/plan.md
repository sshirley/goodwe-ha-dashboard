# Implementation Plan: GoodWe Energy Dashboard

**Branch**: `001-energy-dashboard` | **Date**: 2026-12-16 | **Spec**: [spec.md](./spec.md)

## Summary

Build two YAML-mode Home Assistant dashboards (energy views for everyone, Controls for admins)
and a package of helpers and template entities. The user names their GoodWe entities and
tariff once in `settings.yaml`; a layer of `gwd_*` proxy and detection entities turns that into
a fixed interface that the dashboards use, so the same dashboard files work on every install
and show only the hardware each system reports. Built-in cards and helpers are used wherever
they meet a requirement; custom cards are limited to the live flow and the power curve.
Decisions and alternatives are in [research.md](research.md).

## Technical Context

**Language/Version**: Home Assistant YAML and Jinja templates; Python 3.13 for repo tooling
(generator and checks) only, never run inside Home Assistant

**Primary Dependencies**: Home Assistant 2026.1+ core (GoodWe integration, template, integration
(Riemann sum), statistics, input helpers, scripts, YAML-mode dashboards). HACS cards, pinned:
Home Flow Card or Power Flow Card Plus (FR-001), Plotly Graph Card (FR-007). Optional, Could
items only: Statistics Graph Chart Card

**Storage**: Home Assistant recorder and long-term statistics; no other storage

**Testing**: yamllint; Home Assistant configuration check in the official container; repo
checks (`tools/check_dashboards.py`, `tools/generate.py --check`); demo system with switchable
hardware profiles; manual checklist on a real GoodWe system ([quickstart.md](quickstart.md))

**Target Platform**: Home Assistant OS (primary), any Home Assistant 2026.1+ install

**Project Type**: Home Assistant configuration package and dashboards

**Performance Goals**: Live flow follows the polling interval plus 5 s (SC-003); Overview usable
on a 390 px phone (NFR-005)

**Constraints**: Local only, no cloud calls (Constitution I); no installation-specific values in
shipped files (II); plain YAML (III); custom cards pinned with fallbacks (IV)

**Scale/Scope**: One inverter per install; 2 dashboards, 5 views, about 120 `gwd_*` entities
including 16 PV string slots

## Constitution Check

*GATE: checked before Phase 0 and again after Phase 1.*

| Principle | How the design complies | Status |
|-----------|-------------------------|--------|
| I. Local only | Reads only Home Assistant entities from local integrations; no SEMS+ code or credentials | Pass |
| II. Works on anyone's system | All mapping and tariff in `settings.yaml`; dashboards use `gwd_*` only; detection sensors adapt to hardware; CI rejects install-specific IDs | Pass |
| III. Configuration as code | Package, dashboards and generator output are YAML in the repo; install by copying a folder | Pass |
| IV. Few, pinned dependencies | Built-in statistic, statistics graph, tile, entities, weather and Sankey cards; two custom cards with fallbacks | Pass |
| V. Trustworthy numbers | Grid energy from the meter; totals from long-term statistics; formulas in data-model.md; unavailable instead of zero | Pass |
| VI. Read-only by default | Controls on a separate `require_admin` dashboard with confirmation scripts | Pass |

Post-design re-check: pass. No deviations, so Complexity Tracking is empty.

## Project Structure

### Documentation (this feature)

```text
specs/001-energy-dashboard/
├── spec.md
├── reference.md          # Evidence from the test system
├── plan.md               # This file
├── research.md
├── data-model.md
├── quickstart.md
├── contracts/
│   ├── settings.md
│   └── dashboard-entities.md
├── checklists/requirements.md
└── tasks.md              # Created by /speckit-tasks
```

### Source Code (repository root)

```text
goodwe_dashboard/                 # Copied into /config on the user's system
├── settings.example.yaml         # The one file users copy and edit
├── package/
│   ├── proxies.yaml              # Live power, energy and status proxies
│   ├── detection.yaml            # gwd_has_* and generated string slots
│   ├── strings.generated.yaml    # PV string slots 1–16 (from tools/generate.py)
│   ├── tariff.yaml               # Prices, money rates and Riemann sums
│   ├── derived.yaml              # Peaks, balance check, environment
│   ├── helpers.yaml              # input_select, input_datetime, staging helpers
│   ├── controls.yaml             # Confirmation scripts
│   └── polling.yaml              # Optional 30 s refresh automation
└── dashboards/
    ├── energy.yaml               # Overview, Today, History, Devices
    ├── controls.yaml             # Admin-only dashboard
    └── views/                    # One file per view, included from energy.yaml

demo/
├── docker-compose.yaml           # Local Home Assistant for testing
├── config/configuration.yaml
├── demo_sources.yaml             # Fake GoodWe sensors with different names + profiles
└── settings.yaml                 # Mapping to the demo names

tests/config/                     # Minimal config used by the CI configuration check
tools/
├── generate.py                   # Writes repeated YAML (string slots)
└── check_dashboards.py           # Entity-reference and install-specific-ID checks
.github/workflows/ci.yaml
.yamllint
README.md                         # Install, upgrade, card list with pinned versions
```

**Structure Decision**: A single `goodwe_dashboard/` folder holds everything a user installs, so
installing and upgrading is one copy, and the user's `settings.yaml` lives beside it untouched.
Demo, tests and tools stay outside that folder and are never installed.

## Delivery order

1. Foundation: settings contract, proxies, detection, CI and demo (blocks everything).
2. P1 stories: live flow and status (US1), period totals (US2), power curve (US3), history bars
   (US4), install and README (US8). This is version 1.
3. P2 stories: money (US5), Devices (US6), Controls (US7).
4. P3: extras (US9).

## Complexity Tracking

No constitution violations to justify.
