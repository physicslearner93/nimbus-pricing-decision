# Nimbus Streaming: Should We Raise the Standard Plan from $12.99 to $14.99?

**Business question:** How many subscribers will a $2 price increase lose, and does the extra revenue outweigh the cost?

## Recommendation

- Roll out the $14.99 price to all Standard subscribers (Full rollout).
- Expected 12-month incremental contribution is $14.8M (90% interval $4.0M to $25.0M). Full rollout is the best option in 99.1% of 10,000 simulated scenarios.
- The pilot overstated churn. Raw pilot churn was 4.9 points higher. After correcting for pilot markets being more urban and higher-income, the effect is 3.7 points (95% CI 3.1 to 4.3).
- Pilot, industry price history and survey agree on about 3.7 points. Combined estimate: 3.68 points.
- The increase stops paying off if price-driven churn exceeds 4.7 points.
- Next steps: add a churn tripwire, keep a 2% holdout at $12.99, and test a retention offer for the price-sensitive 28% of subscribers.

## What I did

- Corrected the non-random pilot with inverse propensity weighting, and checked it with an augmented IPW (AIPW) estimator.
- Combined industry history, the pilot and a survey with Bayesian updating.
- Built a cost-benefit model for four options: Full, New customers only, Delay 6 months, Hold. Added a segment-based Hybrid option.
- Ran 10,000 Monte Carlo draws, then compared options by expected value, risk-adjusted value and worst-case regret.
- Ran tornado sensitivity and break-even analysis. Remaining subscriber lifetime was the largest driver.
- Wrote a one-page memo to the CFO and a document of assumptions and limits.

## Tools

Python, pandas, scikit-learn, statsmodels, scipy, matplotlib.

## Files

| File | What it is |
|---|---|
| `Nimbus_Pricing_Decision/starter/nimbus_decision_starter.ipynb` | Completed notebook with outputs |
| `Nimbus_Pricing_Decision/starter/decision_memo.md` | One-page memo to the CFO |
| `Nimbus_Pricing_Decision/starter/assumptions_and_sources.md` | Methods, data lineage, limitations |
| `Nimbus_Pricing_Decision/data/*.csv` | Five input datasets, provided by Udacity |
| `Nimbus_Pricing_Decision/README.md` | Original deliverables note |
| `NOTICE.md` | Terms of use |

## How to view

Start with `decision_memo.md`. For the methods, open the notebook on GitHub or in Jupyter. Outputs are saved.

## About this project

Completed for the Udacity Applied Statistics Nanodegree (passed project review, November 2026). Starter materials and project specifications belong to Udacity. The analysis and write-up are my own. See NOTICE.md. If you are a current Udacity student, do not copy this work; submitting it is a violation of the Udacity Honor Code.
