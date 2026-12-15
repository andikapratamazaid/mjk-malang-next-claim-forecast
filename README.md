# Malang Next Claim Earned Weight Forecast - PT Modern Jaya Konstruksi

**Power BI scenario forecast of the next progress claim for a Malang boiler building:
67.1% conservative, 80.6% realistic, 87.1% optimistic, from 60.0% at Claim II.**

![Power BI](https://img.shields.io/badge/Power%20BI-PBIP%20Project-F2C811)
![Data](https://img.shields.io/badge/Data-Progress%20Claim%20BoQ-11648A)
![Palette](https://img.shields.io/badge/Palette-PT%20MJK%20Brand-EB008B)
![Approach](https://img.shields.io/badge/Approach-Scenario%20Model-00ADEE)

> The next claim is decided by a handful of items. Finishing beam B5 alone moves
> earned weight by 6.3 points. This project prices that decision in points.

## Headline insight

| Scenario | Assumption | Earned weight | Gain |
|---|---|---|---|
| Claim II actual | Recorded | 60.0% | - |
| Conservative | In-progress items half finished | 67.1% | +7.1 pts |
| Realistic | In-progress finished, not-started quarter | 80.6% | +20.6 pts |
| Optimistic | In-progress finished, not-started half | 87.1% | +27.1 pts |

Top contributors, realistic scenario: beam B5 +6.3 pts, roof CNP +2.4 pts,
connection plates +1.0 pts.

## Charts

![Scenarios](01_scenarios.png)

![Contributors](02_contributors.png)

![Group gain](03_group_gain.png)

![Diagnostics panel](04_diagnostics_panel.png)

## Dashboard pages

| Page | Contents |
|---|---|
| Claim Forecast | KPI cards, scenario earned weight |
| Contributors | Item contribution table |

## DAX measures

Claim II Earned %, Realistic Gain Pts, Items, Scenarios.

## Decisions supported

- Set the realistic scenario as the official Claim III target.
- Promise management the conservative floor, not the optimistic ceiling.
- Finish beam B5 first, then roof CNP and connection plates.
- Procure steel against the scenario, not against hope.

## Repository structure

README, report PDF, workbook with editable scenario assumptions, CSV datasets,
chart images, slides, and the Power BI project in `powerbi-dashboard.zip` on
GitHub, or the `powerbi` folder locally.

## How to run

Unzip the dashboard, enable PBIP and PBIR preview features in Power BI Desktop,
and open the `.pbip` file. Data is embedded in the semantic model.

## Data honesty note

Scenario model from one claim snapshot: remaining weight per item multiplied by
an assumed completion fraction by item status. Assumptions are open in the
workbook. This is a scenario range, not a statistical prediction. Client and
contractor names and rupiah values are anonymized. Palette sampled from the
PT MJK logo: blue #11648A, magenta #EB008B, sky #00ADEE.
