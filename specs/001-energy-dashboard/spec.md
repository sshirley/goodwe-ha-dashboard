# Feature Specification: GoodWe Energy Dashboard

**Feature Branch**: `001-energy-dashboard`

**Created**: 2026-12-15

**Status**: Draft

**Input**: User description: "A Home Assistant dashboard that gives owners of a GoodWe hybrid
inverter with a battery the same at-a-glance and historical view of their system as the GoodWe
SEMS+ station dashboard, built only from the local GoodWe integration so it works without the
cloud, and installable by anyone on their own system."

## Overview

SEMS+ is the reference for *what* to show (live flow, period totals, power curve, money,
device health), not a pixel copy and never a data source. The dashboard has five views:

| View | Purpose | Requirements |
|------|---------|--------------|
| Overview | Live flow, status, period totals, money | FR-001 to FR-006 |
| Today | Power curve for a day, peaks, self-consumption split | FR-007 to FR-010 |
| History | Daily and monthly bars, generation heatmap | FR-011, FR-012 |
| Devices | Inverter and battery health, faults | FR-013 to FR-015 |
| Controls | Inverter settings, admin only | FR-016 |

The dashboard adapts to the hardware each user has. It never assumes a number of batteries,
PV strings or other components: it shows what the GoodWe integration reports at that moment,
so a system with one battery and one string looks right, and an upgrade appears on its own.

Setup requirements (FR-017 to FR-021) apply to all views. Evidence gathered on the reference
system (SEMS+ inventory, reconciliation of SEMS+ against local values, widget-to-entity mapping)
is in [reference.md](reference.md).

## User Scenarios & Testing *(mandatory)*

### User Story 1 - See what the system is doing right now (Priority: P1)

As a homeowner, I open the dashboard on my phone and immediately see how much power the solar
panels, battery, grid and house are producing or using, which way it is flowing, how full the
battery is, and whether everything is running normally.

**Why this priority**: This is the reason most people open SEMS+. On its own it already
replaces the GoodWe app for daily use.

**Independent Test**: Install the dashboard with only the Overview's live flow and status line,
compare against the inverter's own display or SEMS+ at the same moment.

**Acceptance Scenarios**:

1. **Given** the battery is charging from the grid at night, **When** I open the Overview,
   **Then** I see power flowing from the grid into the battery and the house, with kW values
   for each and the battery's state of charge.
2. **Given** the sun is shining and the battery is full, **When** I open the Overview, **Then**
   I see solar feeding the house and exporting to the grid.
3. **Given** the inverter reports a fault or warning code, **When** I open the Overview,
   **Then** the status line shows a fault indicator.
4. **Given** the inverter has stopped reporting, **When** I open the Overview, **Then** I can
   see when the data was last updated and that it is stale.

---

### User Story 2 - Check how a day, month or year went (Priority: P1)

As a homeowner, I pick a period (today, this week, month, year or all time) and see how much
energy was generated, imported, exported, consumed, and charged into and discharged from the
battery.

**Why this priority**: The second most common reason to open SEMS+, and the basis for the money
figures.

**Independent Test**: After a day of running, compare the day's totals with the inverter's own
daily counters and the meter's import and export.

**Acceptance Scenarios**:

1. **Given** a full day of data, **When** I select Day, **Then** the six totals match the
   inverter's daily PV, load, charge and discharge counters and the meter's import and export
   for that day within 1%.
2. **Given** I select Month, **When** I look at the totals, **Then** they equal the sum of the
   daily totals for that month.
3. **Given** Home Assistant was restarted mid-day, **When** I look at Day, **Then** the totals
   are unaffected.

---

### User Story 3 - See the shape of a day (Priority: P1)

As a homeowner, I look at a chart of a chosen day showing solar, house load, battery and grid
power, with the battery's state of charge and my import-tariff bands, so I can see whether the
cheap-rate charge filled the battery and how far it carried me through the peak.

**Why this priority**: It is the most useful view for tuning charging and tariff decisions.

**Independent Test**: Open the Today view for yesterday and check the curves against the
recorded history of the same entities.

**Acceptance Scenarios**:

1. **Given** I open the Today view, **When** it loads, **Then** I see today's power curves with
   state of charge on a second axis and tariff bands shaded behind them.
2. **Given** I am viewing today, **When** I step to the previous day, **Then** that day's curves
   and tariff bands are shown.

---

### User Story 4 - Compare days and months (Priority: P1)

As a homeowner, I see bars per day for a week or month, or per month for a year, for
generation, consumption, charge, discharge, import and export.

**Why this priority**: Shows seasonal patterns and the effect of changes over time.

**Independent Test**: After a week of data, the bar for each day equals that day's totals from
User Story 2.

**Acceptance Scenarios**:

1. **Given** at least two weeks of data, **When** I select Month, **Then** I see one group of
   bars per day for the days that have data.
2. **Given** I select Year, **When** the view loads, **Then** I see one group of bars per month.

---

### User Story 5 - Know what it saved me (Priority: P2)

As a homeowner, I see for the selected period what my generation was worth, what my exports
earned, and how much I saved by using my own solar and battery energy instead of grid
electricity at the price of the time.

**Why this priority**: Valuable, but depends on User Story 2 and on the user entering a tariff.

**Independent Test**: Enter a tariff, then check one day's figures by hand from that day's
hourly energy and the tariff.

**Acceptance Scenarios**:

1. **Given** a time-of-use import tariff and a flat export rate are configured, **When** I view
   a day, **Then** export earnings equal exported kWh × export rate.
2. **Given** I change the tariff, **When** I view the money figures and the tariff bands on the
   power curve, **Then** both reflect the new tariff from the time of the change onwards.
3. **Given** no tariff is configured, **When** I open the Overview, **Then** the money figures
   are hidden or shown as unavailable, not as zero.

---

### User Story 6 - Keep an eye on the hardware (Priority: P2)

As the person who maintains the system, I see inverter AC values, backup output, each wired PV
string, temperatures, and battery health and cell data, with fault and warning codes shown as
readable text, so I can spot a weak string, a hot inverter or a cell imbalance early.

**Why this priority**: Used less often than the energy views but prevents problems.

**Independent Test**: Open the Devices view and compare each value with the same entity in
Home Assistant's own entity list.

**Acceptance Scenarios**:

1. **Given** only PV1 is wired, **When** I open Devices, **Then** only that string is shown,
   without the user having said how many strings they have.
2. **Given** a non-zero warning code, **When** I open Devices, **Then** I see its meaning as
   text and when it last changed.

---

### User Story 7 - Change inverter settings safely (Priority: P2)

As an administrator, I change the operation mode, on-grid depth of discharge, grid export limit
or battery charge current, or sync the inverter clock, from a separate view, and must confirm
each change before it is sent.

**Why this priority**: Convenient, but carries risk, so it is kept apart from everyday views.

**Independent Test**: As a non-admin user, confirm the view is not visible; as an admin, change
the export limit, confirm, and see the new value read back.

**Acceptance Scenarios**:

1. **Given** I am not an administrator, **When** I open the dashboard, **Then** I cannot see or
   reach the Controls view.
2. **Given** I am an administrator and change a setting, **When** I am asked to confirm and
   cancel, **Then** nothing is sent to the inverter.

---

### User Story 8 - Install it on my own system (Priority: P1)

As someone with a GoodWe hybrid inverter and the Home Assistant GoodWe integration set up, I
install the dashboard by following the README, tell it which of my entities to use and what
my tariff is in one place, and the dashboard works without editing any other file.

**Why this priority**: The project is public; if others cannot install it, it only serves one
system.

**Independent Test**: On a second Home Assistant instance whose GoodWe entities have different
names, follow the README from scratch and confirm every Must view shows correct data.

**Acceptance Scenarios**:

1. **Given** my GoodWe entities are named differently from the defaults, **When** I set my
   names in the single configuration place, **Then** every view uses them.
2. **Given** my system lacks an optional entity (for example no backup output or only one PV
   string), **When** I open the dashboard, **Then** the related card is hidden and the rest
   works.
3. **Given** I upgrade to a new release, **When** I follow the upgrade steps, **Then** my entity
   mapping and tariff are kept.
4. **Given** my system has no battery, **When** I open the dashboard, **Then** battery nodes,
   totals and cards are hidden and everything else works.
5. **Given** I later wire a second PV string or add battery capacity, **When** the integration
   starts reporting it, **Then** the dashboard shows it without me changing any configuration.

---

### User Story 9 - Extras (Priority: P3)

Lifetime environmental equivalents (CO₂ avoided, coal saved, trees), current weather and
forecast, an energy Sankey for the selected period, a monthly calendar heatmap of daily
generation, and self-consumption donuts.

**Why this priority**: Nice to have; SEMS+ shows them, but they do not drive decisions.

**Independent Test**: Each extra can be added to its view on its own and checked against its
stated formula.

**Acceptance Scenarios**:

1. **Given** lifetime PV generation of 1,000 kWh and the default factors, **When** I open the
   Overview, **Then** CO₂ avoided shows 997 kg.

### Edge Cases

- The user adds hardware (a PV string, more battery modules, a battery where there was none):
  it appears automatically; period totals before the change are unaffected.
- The user removes or disconnects hardware: its cards disappear once it stops reporting,
  while its past history stays available.
- The inverter is unreachable (night-time sleep on some models, network loss, restart): views
  show the last known values with their age, and period totals do not double-count when it
  comes back.
- An inverter daily counter resets at a different time from Home Assistant's midnight: daily
  totals still match the inverter's own figure for that day.
- A lifetime counter jumps backwards or to zero after a firmware update: period totals are not
  corrupted.
- The dashboard is installed partway through a period: totals for that period cover only the
  time since install and say so where it matters (All period).
- A tariff band crosses midnight (for example 23:00–02:00).
- The user is not an administrator: Controls never appear.
- The battery sign convention differs on another model: the mapping lets the user flip it.

## Requirements *(mandatory)*

### Functional Requirements

**Overview**

- **FR-001** (Must): Show live power between solar, grid, home and battery: kW per node, flow
  direction, battery state of charge and battery state (charging, discharging, idle).
- **FR-002** (Must): Show a status line: system running or fault, on-grid or off-grid,
  working mode, last update time, and an indicator when any fault or warning code is non-zero.
- **FR-003** (Must): Show period totals with a Day / Week / Month / Year / All selector:
  generation, grid import, grid export, consumption, battery charge and battery discharge.
- **FR-004** (Should): Show money for the same period from the user's tariff: generation value,
  export earnings, and self-consumption saving (self-supplied energy × import price at the
  time, where self-supplied power = max(0, home load − grid import)).
- **FR-005** (Could): Show lifetime environmental equivalents from PV generation, using
  configurable factors (defaults: 0.997 kg CO₂, 0.404 kg coal and 0.045 trees per kWh).
- **FR-006** (Could): Show current weather and a short forecast from the user's existing Home
  Assistant weather integration.

**Today**

- **FR-007** (Must): Show a power curve for a chosen day: PV, load, battery and grid power,
  state of charge on a second axis, import-tariff bands shaded, previous and next day
  navigation.
- **FR-008** (Should): Show the day's peaks: max PV, max load, max battery charge and
  discharge, max grid import and export.
- **FR-009** (Could): Show self-consumption splits: inverter output self-consumed vs exported;
  consumption supplied by PV and battery vs grid.
- **FR-010** (Could): Show an energy Sankey for the selected period from sources (solar,
  battery, grid) to destinations (home, battery, grid).

**History**

- **FR-011** (Must): Show bars per day (week and month) or per month (year) for generation,
  consumption, charge, discharge, import and export.
- **FR-012** (Could): Show a monthly calendar heatmap of daily generation.

**Devices**

- **FR-013** (Should): Show inverter AC voltage, current and frequency, backup output, voltage,
  current and power for each wired PV string, and temperatures.
- **FR-014** (Should): Show battery state of charge, state of health, voltage, current, min
  and max cell voltage and temperature, and charge and discharge limits.
- **FR-015** (Should): Show fault and warning codes decoded to text, with the time of last
  change.

**Controls**

- **FR-016** (Should): Provide operation mode, on-grid depth of discharge, grid export limit,
  battery charge current and inverter clock sync on a separate view visible only to
  administrators, with confirmation before any change is sent.

**Setup (all views)**

- **FR-017** (Must): Let the user map their own GoodWe entities to the dashboard's inputs in a
  single documented place; no other file needs editing to install.
- **FR-018** (Must): Let the user define their tariff once (time-of-use import bands that may
  cross midnight, and an export rate, in their currency); it drives money figures and tariff
  bands.
- **FR-019** (Must): Detect from the integration's live data which components the system has
  (battery, each PV string, backup output, grid meter) and show only those. Cards for
  components that are absent, unmapped or not reporting are hidden without breaking the rest
  of the view.
- **FR-021** (Must): Re-evaluate the detected components continuously, so a hardware change
  (adding a PV string or battery capacity, or removing a component) is reflected without
  reconfiguring or reinstalling. The user never enters, and the project never hardcodes,
  component counts or sizes; battery capacity, state of charge and health come from what the
  inverter reports.
- **FR-020** (Must): Provide README install and upgrade steps for Home Assistant OS, including
  the recommended GoodWe integration polling interval and which unused entities to disable.

### Non-Functional Requirements

- **NFR-001**: Runs entirely on local data; keeps working when the GoodWe cloud or the internet
  is down (Constitution I).
- **NFR-002**: Grid energy comes from the meter entities; PV and battery energy from the
  inverter entities (see reference.md, Reconciliation).
- **NFR-003**: Period totals use Home Assistant long-term statistics, so they survive restarts
  and are kept indefinitely. History starts when the dashboard is installed.
- **NFR-004**: Units, number and date formats follow the user's Home Assistant settings.
- **NFR-005**: On a 390 px wide phone screen, FR-001 to FR-003 are visible without scrolling.
- **NFR-006**: All views are readable in light and dark themes.
- **NFR-007**: Everything shipped is YAML under version control; custom cards are kept to a
  minimum and pinned to versions, each with a fallback (Constitution IV).
- **NFR-008**: No installation-specific values (entity IDs beyond documented defaults, serials,
  locations, credentials) are committed (Constitution II).

### Key Entities

- **Entity mapping**: the user's GoodWe entity for each dashboard input (live powers, state of
  charge, energy counters, status and code sensors, controls), plus options such as the
  battery sign convention. It names entities; it does not describe hardware.
- **Detected components**: which of battery, PV strings, backup output and meter are present
  and reporting right now, derived from live data rather than configuration.
- **Tariff**: import price bands by time of day, export rate, currency; may change over time.
- **Period**: Day, Week, Month, Year or All, plus a selected date.
- **Energy totals**: generation, import, export, consumption, charge, discharge per period.
- **Derived figures**: money, self-consumption, environmental equivalents, peaks, each with a
  documented formula.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: On the reference system, daily generation, charge, discharge, import, export and
  consumption match the inverter and meter counters within 1% on 7 consecutive days.
- **SC-002**: A new user with the GoodWe integration already working can install the dashboard
  and see correct live data in under 30 minutes by following the README.
- **SC-003**: The live flow reflects a change in power within one polling interval plus 5
  seconds.
- **SC-004**: The Overview's must-have content is readable without scrolling on a 390 px
  phone screen in both themes.
- **SC-005**: With the internet disconnected, all views still load and update.
- **SC-006**: A second installation with different entity names works by changing only the
  single mapping place.
- **SC-007**: On a system with one PV string and one battery, no card for a missing string or
  component is shown; after a string is wired, it appears within one day of producing power
  with no configuration change.

## Out of Scope

- Any use of the GoodWe SEMS / SEMS+ cloud, including importing history from before
  installation. History starts when the dashboard is installed.
- Data only the cloud has: per-rack battery detail, alarm history, insulation resistance,
  reactive power, working hours.
- A copy of the SEMS+ 3D house; a clear 2D flow meets FR-001.
- SEMS+ scenes, multi-station comparison, reports and firmware management.
- Writing time-of-use schedules or work-mode groups to the inverter.
- Three-phase systems are not targeted in this feature; they are welcome later where the same
  entities exist.
- Per-module battery detail: the local integration reports the battery as one bank, however
  many modules are installed, so the dashboard shows one battery with its total figures.

## Assumptions

- The user runs Home Assistant 2026.1 or later, on Home Assistant OS, with the core GoodWe
  integration set up and a GoodWe grid meter.
- Default entity names are those the GoodWe integration creates for a device named "GoodWe";
  users with other names change them in the mapping.
- Battery power is positive when discharging and negative when charging, and grid power is
  negative when importing, as confirmed on the reference system; the mapping can flip either.
- The integration's daily counters (PV, load, charge, discharge) are reliable; lifetime load
  counters are not used for consumption (see reference.md).
- A weather integration, if used for FR-006, is already set up by the user.
- Controls (FR-016) may interact with schedules set in the GoodWe app; the README warns users to
  test once and check the app afterwards.
