# AI Adoption Scorecard

![Python](https://img.shields.io/badge/python-3.11-blue)
![License: MIT](https://img.shields.io/badge/license-MIT-green)
![Tests](https://img.shields.io/badge/tests-11%20passing-brightgreen)
![Status](https://img.shields.io/badge/status-portfolio%20demo-lightgrey)

A tool that answers the one question every AI rollout eventually gets asked: **is anyone actually using this, and is it worth it?** It turns raw usage logs into the board-ready numbers a CIO or CDO would want — adoption rate, hours saved, satisfaction, and which teams need help — plus a short written narrative that says what to do about it, not just what happened.

This is a personal project applying an AI-program-management playbook (measure adoption, quantify value, flag where to intervene) end to end, on fictional data, as a deliberately generic, non-proprietary demo.

## Impact, in numbers

| | |
|---|---|
| **Adoption tracked** | Weekly + cumulative, per employee and per department |
| **Metrics fully unit-tested** | 11/11 passing — bounds checks, monotonicity, headcount reconciliation |
| **Chart colors validated, not eyeballed** | Colorblind-safety checked with a script (ΔE 11.3, above the ≥8 target) |
| **Dependencies to render the report** | Zero — one static HTML file, no server, no JS framework |

## The problem it's solving

Most AI rollouts get judged on a gut feeling ("people seem to be using it") because nobody built the thing that actually measures it. That's a real gap — every one of the AI enablement/deployment job descriptions I've evaluated against my own background asks for exactly this: adoption tracking, business value measurement, department-level intervention targeting. This is what building that capability actually looks like.

## What it produces

A single self-contained HTML report — [see a live example rendering](#example-output) below — with:

- **Headline KPIs**: overall adoption %, active users this week (with a real week-over-week delta), hours saved to date, average satisfaction.
- **Cumulative adoption curve**, annotated at the point a real enablement intervention should show up as an inflection.
- **Department-level adoption**, colored by on-target / below-target status against a configurable goal — the "where do we intervene next" view.
- **Satisfaction trend**, tracked as its own line deliberately — adoption growing doesn't mean people like the tool, and folding the two together would hide that.
- A short **narrative section** that states the 2-3 things a decision-maker should actually take away, generated from the same numbers driving the charts (not a separate hand-written summary that can drift out of sync with the data).

## How it works

```mermaid
flowchart LR
    A["usage_logs.csv<br/>employee_id, department, week,<br/>sessions, tasks_completed, satisfaction_score"] --> B["metrics.py<br/>pure functions, fully unit-tested"]
    B --> C["charts.py<br/>dependency-free inline SVG"]
    B --> D["report.py<br/>narrative generated from the same numbers"]
    C --> E["scorecard.html<br/>single static file, no server"]
    D --> E
```

| Module | Role | Key design choice |
|---|---|---|
| `generate_sample_data.py` | Synthetic usage-log generator | Fixed per-employee adoption threshold, drawn once — see the bug note below for why this matters |
| `metrics.py` | Adoption %, cumulative adoption, hours saved, satisfaction trend, department breakdown vs. target | Pure functions, zero side effects, 11 unit tests |
| `charts.py` | Inline-SVG line/bar/stat-tile rendering | No charting library; colors validated for colorblind-safety, not eyeballed |
| `report.py` | Assembles the single HTML output | Narrative text is generated from the same computed numbers driving the charts, so it can't drift out of sync with them |

`python -m scorecard.cli` regenerates the whole report from the CSV in under a second — no server, no database, no JS framework.

## Design decisions worth knowing about

- **Synthetic data models realistic adoption dynamics, not random noise.** Each department has its own ramp speed and adoption ceiling (Engineering ramps fast to ~90%; HR/Finance plateau lower), and there's a modeled "enablement push" around week 5 that should show up as a visible inflection in the curve — because that's what a real rollout looks like, and a flat random dataset wouldn't test whether the report actually surfaces that kind of signal.
- **Status color (on-target/below-target) is a separate encoding from series color** (the adoption and satisfaction lines use different hues from the department chart's status colors) — deliberately, so a status indicator never gets confused with a category identity, and the two never appear together needing to be told apart.
- **The color pairs actually used together were checked, not eyeballed** — the department chart's green/amber pair has an adjacent CVD-safety separation (ΔE 11.3, above the ≥8 target for colorblind-safe design) and is never relied on alone: every bar carries a direct percentage label, a text legend ("On target" / "Below target"), and the same wording again in its hover tooltip.
- **Hover tooltips use native SVG `<title>` elements**, not custom JS — a deliberate tradeoff to keep the whole report a single dependency-free HTML file with zero JavaScript, at the cost of a plainer hover affordance than a custom crosshair tooltip would give.
- **A rounding bug I caught and fixed during development, left visible here on purpose**: an earlier version showed "▼ 0.0 vs last week" on the satisfaction tile — a colored down-arrow next to a change that rounds to zero. The fix compares values at the same precision they're displayed at, and shows a neutral "flat vs last week" instead of a directional arrow the printed number can't back up. Small, but the kind of detail that's easy to ship by accident.
- **The one hardcoded assumption (8 minutes saved per completed task) is documented in the code and referenced in the report's own footer** — not buried, and easy to change for a real dataset with better task-timing evidence.

## Running it

```bash
pip install -r requirements.txt
python -m scorecard.cli                  # uses existing data/usage_logs.csv, generates it first if missing
python -m scorecard.cli --regenerate-data  # force fresh synthetic data
```

Open `output/scorecard.html` directly in a browser — no server required. It renders correctly in both light and dark mode.

Run the test suite (11 tests covering the metrics that actually get reported — bounds checks, monotonicity of cumulative adoption, department totals reconciling to headcount):

```bash
pip install -r requirements-dev.txt
pytest tests/ -v
```

## Example output

![Scorecard report, light mode](screenshot_light.png)

<details>
<summary>Dark mode</summary>

![Scorecard report, dark mode](screenshot_dark.png)
</details>

## Using it on real data

Swap in your own `data/usage_logs.csv` with the same five columns (`employee_id, department, week, sessions, tasks_completed, satisfaction_score`) and re-run the CLI — every number recomputes from your data. The `MINUTES_SAVED_PER_TASK` assumption in `scorecard/metrics.py` is the one number worth revisiting first; everything else derives directly from the logs.

## Known limitations / roadmap

- **No statistical confidence on the department comparison** — a department with 30 employees and one with 120 are compared on raw percentage alone. A production version should show a confidence interval or flag small-N departments explicitly.
- **Retention/lapse is modeled as a flat probability**, not decay-over-time or seasonality (e.g. lower usage around holidays). Fine for a demo, not for a real forecast.
- **Single hardcoded productivity assumption** (minutes saved per task) rather than a per-task-type estimate — a real deployment would want this broken out by task category.
- **No trend forecasting** — the report describes what happened, not a projection of where adoption is headed. That's a natural next feature, not a current one.

## What this is, and isn't

**This is:** a fully working, tested tool — not a mockup or a slide — built end to end by me, using synthetic data, to demonstrate the specific adoption-measurement capability that AI Program/Enablement roles are actually hired for.

**This isn't:** connected to any real company's data or systems, a production-grade multi-tenant service (no auth, no database, no scale-tested pipeline), or a claim about work done for any past employer — it's an independent build, deliberately generic.

## Why this project

I've spent years running exactly this kind of measurement — quantifying adoption, engagement, and business value — inside a large research and analytics function. This project applies the same discipline to the specific question every AI Enablement/Deployment role is actually being hired to answer, built end to end, on my own.

Happy to walk through any part of the design in more depth — the adoption model, the color-accessibility validation, or the metrics themselves.
