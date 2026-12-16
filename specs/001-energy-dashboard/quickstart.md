# Quickstart: install and validate

How to prove the feature works end to end. Install details live in the README once built;
entity names are in [contracts/](contracts/).

## A. Automated checks (every push)

GitHub Actions runs yamllint, Home Assistant's configuration check in the official container
against `tests/config`, `tools/check_dashboards.py` and `tools/generate.py --check`.
**Expected**: all four pass. A failure blocks merging.

## B. Demo system (no inverter needed)

Prerequisite: Docker on any computer.

1. `docker compose -f demo/docker-compose.yaml up`, open `http://localhost:8123`, finish
   onboarding.
2. Install the pinned custom cards listed in the README through HACS.
3. Open the GoodWe Energy dashboard.

| Step | Expected |
|------|----------|
| Set `input_select.demo_profile` to "1 string, no battery" | Flow has no battery node; battery totals and Devices battery card hidden; one string card |
| Switch to "2 strings + battery" | Battery node, totals and card appear without reloading config; second string appears |
| Switch to "4 strings + battery" | Four string cards |
| Switch to "Inverter offline" | Last update shows its age; totals do not jump when switching back |
| Clear `import_bands` in demo settings and reload templates | Money figures show as unavailable, not zero |
| Log in as a non-admin user | Controls dashboard not in the sidebar and not reachable by URL |

## C. Your Home Assistant OS system

1. Take a full backup (Settings > System > Backups).
2. Copy `goodwe_dashboard/` into `/config` with the Studio Code Server or Samba add-on.
   Copy `settings.example.yaml` to `settings.yaml` and adjust names and tariff.
3. Add the two `configuration.yaml` blocks from the README, run the configuration check
   (Developer tools > YAML), restart.
4. Your existing dashboards are untouched; the new ones appear in the sidebar.

| User story | Check | Expected |
|------------|-------|----------|
| 1 Live view | Compare Overview with the inverter or the GoodWe app at the same moment | kW per node and SOC agree; status line correct |
| 2 Totals | Next day, compare Day totals with the inverter's daily counters and the meter | Within 1% |
| 3 Curve | Open Today for yesterday | Curves, SOC axis and tariff bands; previous/next work |
| 4 History | After a week, Week and Month bars | One group per day, matching Day totals |
| 5 Money | Work out one day's export earnings by hand | Matches |
| 6 Devices | Compare with Settings > Entities | Values match; only wired strings shown |
| 7 Controls | As admin, change export limit, cancel, then confirm | Cancel sends nothing; confirm reads back the new value. Then check the GoodWe app's schedule is unchanged |
| 8 Install | Time the install | Under 30 minutes (SC-002) |

SC-001: record the six daily totals next to the GoodWe app's figures for 7 consecutive days.
SC-005: unplug the router's WAN cable for 10 minutes; all views keep updating.

Record the inverter model and firmware used in the pull request (Constitution, Development
Workflow).
