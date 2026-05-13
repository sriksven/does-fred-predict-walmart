# does-fred-predict-walmart

Take-home exercise: does FRED's monthly retail sales index predict Walmart's
quarterly revenue better than a seasonal-naive baseline?

**Short answer:** Across the full 2019 to 2026 out-of-sample window, no. The
FRED OLS model loses to the naive baseline by ~13% on MAPE (5.0% vs 4.4%). But
the headline number hides a real signal: FRED beats the baseline in 2019 and
in 2022 onward, and only fails during the 2020 to 2021 COVID window, where
Walmart's defensive profile diverges from the broader retail index.

See `memo.md` for the one-page write-up and `analysis.ipynb` for the full
analysis.

## How to run

```bash
pip install -r requirements.txt
jupyter nbconvert --to notebook --execute analysis.ipynb --output analysis.ipynb
```

The notebook reads two CSVs from `data/` and runs end to end. Both CSVs are
checked into the repo, so no API keys are needed to reproduce.

## Files

| File | What it is |
|---|---|
| `analysis.ipynb` | Full analysis: load, align, baseline, OLS, train/test, MAPE, COVID dig, lead/lag, figures |
| `memo.md` | One-page non-technical summary |
| `prompts.md` | LLM prompt log and reflection note |
| `requirements.txt` | Python packages used |
| `data/retail_sales_fred.csv` | FRED RSXFS, monthly, Jan 2010 to Mar 2026 |
| `data/walmart_revenue.csv` | Walmart quarterly revenue (us-gaap:Revenues), Q4 FY2010 to Q4 FY2026 |
| `data/walmart_revenue_alt.csv` | Walmart quarterly revenue under the post-ASC-606 contract concept, used only for the sanity check in Step 1b |

## Data sources

- FRED RSXFS pulled directly from `fred.stlouisfed.org/graph/fredgraph.csv?id=RSXFS`.
- Walmart revenue pulled from SEC EDGAR `companyfacts` JSON for CIK 0000104169.
  Q4 is derived as FY total minus the cumulative-through-Q3 fact, since XBRL
  does not file Q4 directly.

## Method, in one paragraph

Aligned FRED to Walmart's fiscal-quarter calendar (Walmart's fiscal year ends
Jan 31). Computed year-over-year growth for both series to strip out the
shared upward trend and seasonality. Trained an OLS regression of Walmart YoY
on contemporaneous FRED YoY using 2011 to 2018 (31 quarters), evaluated on
2019 to 2026 (29 quarters). Compared to a seasonal-naive baseline that
predicts each quarter's revenue as last year's same quarter. Reported MAPE
and RMSE on the test set, then broke results down by pre-COVID, COVID, and
post-COVID sub-periods. Also checked lag-1 FRED to test for a leading signal.
