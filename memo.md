# Does FRED Predict Walmart Revenue?

## The Question
Can FRED's monthly retail sales index (series RSXFS) predict Walmart's quarterly revenue better than just assuming Walmart will make what it made in the same quarter a year ago?

## The Answer
Across the full 2019 to 2026 out-of-sample window, no. The FRED model is about 13% worse on MAPE than the seasonal-naive baseline (5.0% vs 4.4%). But the full-window number hides a real signal. FRED beats the baseline cleanly in stable economic periods and only really fails during the COVID shock.

## The Evidence
I built two models on Walmart fiscal-quarter data from FY2011 to FY2026 (60 aligned quarters once you compute year-over-year growth). The model was fit on 2011 to 2018 (31 quarters) and evaluated out of sample on 2019 to 2026 (29 quarters), with no shuffling. The OLS regression of Walmart YoY growth on contemporaneous FRED YoY growth fits the training period pretty well (R-squared = 0.71, slope around 1.15). Out of sample, the results split sharply by regime:

| Period | n | Naive MAPE | FRED MAPE | Winner |
|---|---|---|---|---|
| 2019 pre-COVID | 5 | 1.81% | **0.83%** | FRED (54% better) |
| 2020 to 2021 COVID | 7 | **4.90%** | 9.65% | Naive (FRED 2x worse) |
| 2022 onward post-COVID | 17 | 5.03% | **4.35%** | FRED (14% better) |

Walmart is a defensive retailer and it materially outperformed the broad retail index during 2020 and 2021. People stocked up at Walmart while restaurants and discretionary retail first crashed and then rebounded hard. That single window drives the overall test-period loss. A rolling 16-quarter slope confirms the relationship is unstable: stable near +1 pre-COVID, and swinging between roughly -0.2 and +0.05 from 2023 onward.

## What to Worry About
- **Regime instability.** This is the most important finding. The FRED to Walmart relationship is not a fixed law; it shifts when consumer behavior shifts. A signal that performs well only in stable times has limited value precisely when you most need it, which is during shocks.
- **The naive baseline is unusually tough to beat.** Walmart's revenue grows steadily year over year, so "same quarter last year" is already a hard benchmark for a sub-10% MAPE target.
- **One retailer, one period.** The result may not generalize to other retailers, which lack Walmart's defensive profile, or to future shocks of a different shape.
- **Correlation is not causation.** Both series are driven by aggregate consumer demand, but national retail spending does not cause Walmart's revenue. They are co-symptoms.
- **Lag is essentially zero.** Lag-1 FRED is marginally better than contemporaneous FRED (4.74% vs 5.02% MAPE) and full-panel correlation is slightly higher with lag-1 (0.13 vs 0.05), but the gap is small. FRED should be treated as a roughly contemporaneous signal, not a true leading indicator.

## What Would Change Our Minds
- A longer post-2021 test window where the naive baseline keeps winning would suggest the COVID-era break is permanent (we only have 17 such quarters right now).
- A regime-aware model (for example FRED plus some indicator of macro stress) that recovers performance during shock periods would salvage the signal for production use.
- Replicating the analysis on a less defensive retailer such as Target or Best Buy, and seeing FRED beat the baseline more reliably, would suggest Walmart specifically is a poor target rather than FRED being a weak signal.

The takeaway for a portfolio manager: FRED retail sales is a useful sanity check on Walmart's quarter in normal times, but it should not be the headline input, and you have to overlay a regime detector or you risk being badly wrong during exactly the moments that matter most.
