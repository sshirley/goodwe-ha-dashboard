# GoodWe HA Dashboard Constitution

## Core Principles

### I. Local Only (NON-NEGOTIABLE)

The dashboard reads only from Home Assistant entities provided by the local GoodWe
integration (and, where a feature needs it, other local Home Assistant integrations such as
weather). It MUST NOT call, depend on, or require credentials for the GoodWe SEMS / SEMS+
cloud or any other cloud service at runtime. Every view MUST keep working when the internet
is down. SEMS+ is a design reference for what to show, never a data source.

### II. Works on Anyone's System

Nothing specific to one installation may be hardcoded: no entity IDs that only exist on the
maintainer's system, no serial numbers, station names, locations, credentials, or tariffs.
Each user maps their own GoodWe entities and enters their own tariff in one documented
place; every card reads from that mapping. The dashboard MUST adapt to the hardware each
user has: it shows only the components the integration reports as present (batteries, PV
strings, backup output, meter) and picks up hardware changes without reconfiguration.
Component counts and sizes are never hardcoded or asked for. Personal data, screenshots containing identifiers,
and `secrets.yaml` MUST never be committed.

### III. Configuration as Code

Everything the project ships (dashboard, helpers, templates, utility meters) is plain YAML
in this repository, installable on Home Assistant OS by copying or syncing files, and
reproducible from a clean install by following the README. Changes made only in the Home
Assistant UI are not part of the project until they are captured in the repository.

### IV. Few, Pinned Dependencies

Prefer Home Assistant's built-in cards and helpers. A HACS custom card is allowed only when
a built-in option cannot meet a requirement; each one MUST be pinned to a version, listed in
the README with its install steps, and have a documented built-in or alternative fallback.

### V. Trustworthy Numbers

Figures shown MUST match what the inverter and meter actually measured. Grid import and
export come from the meter entities; PV and battery energy from the inverter entities.
Period totals come from Home Assistant long-term statistics so they survive restarts.
Any derived figure (money, savings, environmental equivalents) states its formula in the
docs. A figure that cannot be computed shows as unavailable, never as a misleading zero.

### VI. Read-Only by Default

Everyday views never change inverter settings. Controls that write to the inverter live on
a separate view restricted to administrators, and every change asks for confirmation first.

## Scope and Compatibility

- Target: GoodWe hybrid inverters supported by Home Assistant's core GoodWe integration
  (ET/EH family and similar) with a grid meter, with or without a battery. Other GoodWe families are
  welcome where they expose the same entities; missing optional entities hide their cards
  rather than break the view.
- Home Assistant 2026.1 or later; Home Assistant OS is the primary install type.
- Units follow the user's Home Assistant settings; currency and tariff come from the
  user's configuration.
- Licence: MIT.

## Development Workflow

- Work follows Spec Kit: specify → plan → tasks → implement, one feature directory under
  `specs/` per feature.
- Every change keeps the YAML valid: it MUST pass Home Assistant's configuration check and a
  YAML lint in CI before merge.
- Each user story is verified on a real GoodWe system before it is marked done, and
  verification notes record which inverter model and firmware were used.
- The README stays the single install and upgrade guide.

## Governance

This constitution overrides other project practices. Amendments are made by pull request that
states the change and its reason, updates the version below (MAJOR for removing or redefining
a principle, MINOR for a new principle or section, PATCH for wording), and updates any spec or
plan that the change affects. Reviews check new work against these principles; any deviation
MUST be justified in the plan's Complexity Tracking table.

**Version**: 1.1.0 | **Ratified**: 2026-12-15 | **Last Amended**: 2026-12-16
