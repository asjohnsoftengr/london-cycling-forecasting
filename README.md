# London Cycling Demand Analysis and Forecasting

**Portfolio project by Olusegun Alawode**  
Python · pandas · NumPy · scikit-learn · Matplotlib

## Overview

This independent analytics case study examines how cycle passages changed across Central, Inner and Outer London and tests whether a Random Forest model can improve on a simple previous-count baseline. The goal is to identify monitoring sites deserving further investigation and demonstrate a transparent, time-ordered forecasting workflow.

This is a portfolio adaptation of an earlier analysis using the Transport for London (TfL) Active Travel Counts Programme. It is not an official TfL study, a commissioned engagement, or a causal evaluation of a particular cycleway.

## Results at a glance

| Measure | Result |
| --- | ---: |
| Derived full-window, nonsynthetic survey groups | 23,472 |
| Matched monitoring sites | 1,346 |
| Selected survey years | 9 |
| Matched site-year observations | 12,114 |
| Retrospective 2025 baseline MAE | 236.99 |
| Retrospective 2025 Random Forest MAE | 222.29 |
| MAE reduction versus baseline | 6.20% |
| Priority Outer London sites | 13 |

MAE is mean absolute error in recorded cycle passages per site over the survey window. It is **not** a percentage accuracy score.

## Data and preparation

The source is the [TfL cycling open-data repository](https://cycling.data.tfl.gov.uk/) (Active Travel Counts Programme). The included file, `full_window_cycle_totals.csv`, is a selected-column copy of a previously prepared full-window count extract. It contains 23,472 accepted, nonsynthetic survey groups, not raw quarter-hour observations. The source extract was previously filtered for complete 06:00 to 22:00 recorded streams and reconciled across cycle-count categories. The upstream raw-interval processing is not reproduced in this repository.

The notebook:

1. Verifies that count totals are nonnegative and complete and checks the retained coverage and synthetic flags.
2. Selects weekday spring waves (Q2/W1), Central/Inner/Outer areas, and nine survey years: 2015–2019 and 2022–2025.
3. Averages rounds within each site-year and excludes 105 sites without complete selected-year coverage.
4. Retains 1,346 matched sites (188 Central, 692 Inner, 466 Outer) and 12,114 site-years, without imputing missing years.

### Main data fields

| Field | Meaning |
| --- | --- |
| `SiteID`, `Area` | Monitoring location identifier and broad London area |
| `SurveyYear`, `SurveyPeriod`, `Wave` | Survey timing and wave |
| `Day`, `Round` | Day type and repeat survey round |
| `ExplicitlySynthetic` | Source flag for synthetic estimates |
| `ProvisionalCycleTotal` | Derived cycle-passage total for the accepted survey window |
| `CoverageStatus` | Previously recorded full-window coverage check |

The observations are passages recorded at monitoring sites, not unique individuals, total network journeys, or annual cycling volumes.

## Exploratory analysis

![Matched-site mean cycling count index by area](cycling_trends.png)

Comparing 2025 with 2015, the unweighted mean for the matched monitoring cohort increased by approximately 63.9% in Central London, 45.9% in Inner London and 30.1% in Outer London. These are sample-based changes, not TfL's official network-wide estimates.

Outer London still had 156 monitoring sites below their 2015 count in 2025. Nineteen sites declined in each observed transition from 2022 through 2025; 13 of those also finished below their 2015 values. These 13 are the priority group for further comparable-condition counts.

## Forecasting design

- Baseline: previous available survey count at the same site.
- Model: Random Forest regression predicting log change in cycle passages.
- Features: log previous count, recent log change, elapsed years and area indicators.
- Model selection: train on target years through 2023; validate nine candidate configurations on 2024.
- Best model: 300 trees, maximum depth 3, minimum samples per leaf 10, random state 42.
- Retrospective scoring: refit on target years through 2024; compare both models on the 2025 observations.

## Model performance

![Previous-count baseline versus Random Forest retrospective mean absolute error](model_performance.png)

| Test group | Sites | Baseline MAE | Random Forest MAE | Relative MAE reduction |
| --- | ---: | ---: | ---: | ---: |
| All | 1,346 | 236.99 | 222.29 | 6.20% |
| Central | 188 | 536.15 | 521.58 | 2.72% |
| Inner | 692 | 278.53 | 258.93 | 7.04% |
| Outer | 466 | 54.60 | 47.14 | 13.66% |

Overall RMSE also decreased from 481.74 to 455.10. The paired site-resampling bootstrap estimated an MAE gain of 14.7 passages (descriptive 95% interval: 5.2 to 24.0). Spatial dependence is not modelled, so this interval should not be treated as conclusive evidence of generalisable improvement.

The Random Forest underpredicted by 97.82 passages per site on average. It is promising as a monitoring-prioritisation aid but is not ready for operational deployment.

## Recommendations and limitations

- Prioritise field checks and repeat comparable-condition surveys at the 13 persistent Outer London decliners also below their 2015 values.
- Cross-check weather, site coverage and roadworks before interpreting declines as structural demand shifts.
- Evaluate on genuinely new survey waves before operational use.
- The cohort is retrospectively matched through 2025, and 2025 was previously inspected in diagnostic work; this is time-ordered retrospective evaluation, not a blind out-of-sample prospective prediction.
- The sample excludes sites with incomplete histories, counts are not unique trips, and there are few time periods and no external weather or network features.
- The model cannot identify causal infrastructure effects. The upstream raw-interval preprocessing is outside the present reproducibility boundary.

## Reproduce the analysis

All analysis files can be run from the same directory. Install the tested Python dependencies and open the notebook in Jupyter or VS Code:

```bash
python -m pip install -r requirements.txt
python -m pip install jupyter
jupyter notebook
```

Open [london_cycling_forecasting.ipynb](london_cycling_forecasting.ipynb) and run all cells. The notebook takes the included derived CSV as input, reconstructs the matched panel, executes model validation and scoring, and regenerates both charts. Results were reproduced in the portfolio packaging environment; minor model differences can occur with different software versions.

## Files

- `london_cycling_forecasting.ipynb`: executed analysis notebook
- `full_window_cycle_totals.csv`: derived data extract required by the notebook
- `requirements.txt`: tested dependencies
- `cycling_trends.png`: trend index chart
- `model_performance.png`: model error comparison

## Attribution

**Powered by TfL Open Data.** Transport for London, Active Travel Counts Programme: https://cycling.data.tfl.gov.uk/. Reuse of source data is subject to the [TfL Transport Data Service terms](https://tfl.gov.uk/corporate/terms-and-conditions/transport-data-service). All analyses, interpretations and charts are independent of TfL. No TfL branding or official endorsement is implied.
