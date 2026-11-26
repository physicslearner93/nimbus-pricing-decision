# Assumptions and Sources: Nimbus Standard Tier Pricing Decision

This document records every input, modelling choice and known limitation behind the recommendation in `decision_memo.md`. All numbers are produced by `nimbus_decision_starter.ipynb`, which runs top to bottom from a fresh kernel.

## 1. Data sources and lineage

| Dataset | File | Rows | Used for |
|---|---|---|---|
| Pilot | `data/pilot_data.csv` | 40,000 subscribers (13,320 pilot, 26,680 control) | Naive and IPW / AIPW churn lift |
| Industry history | `data/industry_pricing_history.csv` | 42 price-increase events | Prior on the churn lift |
| Survey | `data/pre_announcement_survey.csv` | 1,500 respondents (881 on Standard) | Second likelihood (stated intent) |
| Finance forecast | `data/finance_forecast.csv` | 12 months (May 2026 to Apr 2027) | All financial constants and organic churn |
| WTP segments | `data/wtp_segments.csv` | 4 segments | Hybrid option (standout) |

None of the files has missing values. Financial constants are read from the forecast in code, with no hard-coded literals:

| Constant | Value | Source column |
|---|---|---|
| PRICE_TODAY | $12.99 | `standard_price_today_usd` (first month) |
| PRICE_PROPOSED | $14.99 | `standard_price_proposed_usd` |
| MARGIN_PCT | 0.62 | `contribution_margin_pct` |
| CAC | $35 | `cac_per_sub_usd` |
| LTV_MONTHS | 30 | `avg_remaining_tenure_months` |
| N_BASE | 4,000,000 | `beginning_subscribers` (first month) |
| EXPECTED_NEW_12MO | 1,080,000 | sum of `expected_new_subscribers` over 12 months |

Margin, CAC, prices and tenure are the same in every forecast month.

## 2. Causal correction of the pilot (IPW)

- **Problem.** Pilot markets were chosen non-randomly. Pilot subscribers are more urban (SMD 0.51) and higher-income (SMD 0.47), and those groups churn more anyway, so the naive lift (9.23% pilot against 4.37% control = **4.86 pp**) overstates the price effect.
- **Propensity model.** Logistic regression of `in_pilot` on urban, income_bracket, tenure_months, engagement_score and plan_type dummies (drop-first, Basic as reference).
- **Overlap.** Propensity scores run from 0.074 to 0.703, with none below 0.02 or above 0.98, so no trimming is needed.
- **Estimator.** IPW with normalized (Hajek) weights: treated weighted by 1/ps, control by 1/(1-ps), weighted treated mean churn minus weighted control mean churn.
- **Result.** **3.70 pp**, bootstrap 95% CI 3.13 to 4.32 pp, SE 0.30 pp. The bootstrap uses 300 resamples, each re-fitting the propensity model. After weighting, every covariate SMD is below 0.005.
- **Doubly robust check (AIPW).** Logistic outcome models for churn, fit separately for pilot and control, combined with the same propensity scores, give 3.70 pp (SE 0.28 pp, 100 bootstraps). The conclusion is unchanged, and IPW remains the estimate carried forward.
- **Key assumption.** No unmeasured confounding. Any other factor that drove both pilot selection and churn, beyond the five covariates, would bias the estimate.

## 3. Bayesian updating

- **Units.** Every lift and SD is stored as a fraction (industry percentage points divided by 100) and shown in percentage points.
- **Prior.** Industry events with a 10% to 20% price increase (20 events, actual range 11.9% to 19.9%, bracketing Nimbus's 15.4%). Prior = Normal(mean 3.26 pp, SD 0.93 pp), the empirical mean and SD of their observed 3-month lifts. The events are treated as exchangeable with Nimbus regardless of company, region or year.
- **Update 1 (pilot).** Conjugate Normal-Normal with likelihood Normal(3.70 pp, 0.30 pp) gives Posterior 1 = 3.66 pp, SD 0.28 pp (91% weight on the pilot).
- **Survey likelihood.**
  - Stated cancel rate is taken from **Standard-plan respondents only** (20.8%, n = 881), because only the Standard tier's price changes. Using all respondents (21.5%) would move the survey lift by about +0.38 pp.
  - The stated-to-revealed ratio is **0.50**: people overstate cancellation intent, as the project instructions specify.
  - The organic 3-month churn baseline is **6.60%**: the Finance forecast's organic churn for the first three months (88,000 + 88,044 + 88,087) divided by 4,000,000.
  - Survey lift = 0.208 x 0.5 - 0.066 = **3.78 pp**. SE = binomial SE of the stated proportion x 0.5 = **0.68 pp**. The SE treats the adjustment ratio and organic baseline as known, so it understates the survey's true uncertainty.
- **Update 2 (survey).** Final posterior **POSTERIOR_MU = 3.68 pp, POSTERIOR_SD = 0.26 pp**.
- **Limitation.** The sequential updates treat the three evidence sources as independent. A shared bias, for example if all of them understated churn among price-sensitive subscribers, would not be captured.

## 4. Cost-benefit model (`option_profit`)

Output: 12-month incremental contribution profit relative to Hold.

- **Annual lift = 3-month lift (`annual_lift_from_3mo`).** Price-shock churn lands in the first quarter after the change and does not recur, so it is not compounded.
- **Full.**
  - Incremental churners = N_BASE x lift.
  - Only the retained base pays the +$2 for 12 months x margin; a churner is never counted on the revenue side.
  - Each churner costs PRICE_TODAY x LTV_MONTHS x margin of lost lifetime contribution, plus one replacement CAC.
  - Under Full, new sign-ups also pay $14.99, so the new-subscriber component below is added.
- **NewOnly.**
  - EXPECTED_NEW_12MO new sign-ups arrive evenly through the year, so they average **6 months** in the window at the new price.
  - The same incremental churn rate is applied to them. This is conservative, since people who join at $14.99 have already accepted the price.
  - Lost new subscribers cost their lifetime contribution, but **no replacement CAC**, because the acquisition budget is spent on the cohort either way.
  - Sensitivity: if new sign-ups had zero incremental churn, NewOnly would be about +$8.0M and Full about +$24.65M, so the ranking does not change.
- **Delay.**
  - The price rises for everyone after 6 months.
  - The original base and first-half sign-ups (established subscribers by month 7) get 6 months of uplift, with lost lifetime value and replacement CAC on their churners.
  - Second-half sign-ups join at the new price and pay it for about 3 months, with no replacement CAC.
  - A fixed **$250k** research cost is added.
  - The value of the information the larger pilot would produce is **not** modelled, which understates Delay. With the posterior already this tight (SD 0.26 pp, break-even 3.9 SDs away), that value is likely small.
- **Hold.** Exactly 0.
- **Horizon asymmetry.** Lost lifetime value uses the full 30-month remaining tenure, while the price uplift is counted for only 12 months. This follows the project specification and is conservative for Full, because the higher price keeps paying after month 12.

## 5. Monte Carlo

- **Draws.** 10,000, with a fixed seed (2026) for reproducibility.
- **Churn lift.** Normal(POSTERIOR_MU, POSTERIOR_SD). No draws fall below zero.
- **Margin.** Uniform 0.58 to 0.66 (+/- 4 pp, the suggested range).
- **CAC.** Uniform $29 to $41 (+/- $6, the suggested range).
- **Remaining lifetime.** Uniform 24 to 36 months (+/- 6, the suggested range).
- **Independence.** The inputs are drawn independently; correlation between them, for example longer-tenured churners in high-margin months, is not modelled.

## 6. Decision theory

- **Expected value.** The mean of the simulated 12-month profit.
- **CRRA utility.** Gamma = 2 (moderate risk aversion) on a wealth baseline of $500M, about Nimbus's annual contribution profit; this keeps wealth plus profit positive. The certainty equivalent is the inverse of mean utility, minus the baseline. Because the profit swings are small next to $500M, the certainty equivalents are within $0.1M of expected values. A lower baseline or higher gamma would penalize risk more, but Full's 5th percentile is still +$4.0M.
- **Minimax regret.** For each draw, regret = best option's profit minus this option's profit. The minimax choice is the option with the smallest maximum regret.
- **Result.** EV, CRRA and minimax regret all choose **Full**, so **RECOMMENDED = "Full"**.

## 7. Sensitivity and robustness

- **Tornado ranges.** Churn lift +/- 1 posterior SD, margin +/- 4 pp, CAC +/- $10 and lifetime +/- 6 months, each flexed with the others at base values. Remaining lifetime is the dominant driver (an $18.1M swing).
- **Break-even.** Found with `scipy.optimize.brentq`:
  - churn lift **4.71 pp** (posterior probability of exceeding it about 0.004%);
  - lifetime about 40 months;
  - CAC about $135.

  Each threshold holds the other inputs at base values; combinations of smaller adverse changes can also favor Hold.
- **Scenario-win share.** Full is best in 99.1% of draws.

## 8. Hybrid option (standout)

- **Segment lifts.** Each WTP segment's churn lift = posterior lift x (segment stated cancel rate / share-weighted average stated cancel rate). This assumes stated intent ranks the segments correctly, even if it overstates the level.
- **Result.** Raising the price only for Mainstream, Loyal and Premium-curious gives an expected $21.9M against $14.8M for Full. The Price-sensitive segment's estimated lift (6.5 pp) is above break-even.
- **Why it is not the formal recommendation.** Not chosen because segment-specific pricing on one plan is hard to implement and to defend, and the segment lifts rest on stated intent. It is proposed as a follow-up test (a targeted retention offer).

## 9. Known limitations

- The pilot measures 3 months of churn only. Delayed churn after month 3 is assumed to be zero.
- The model does not capture any effect of the price on new-subscriber acquisition volume, such as fewer sign-ups at $14.99.
- Competitive responses and brand effects are not modelled.
- The industry prior mixes companies, regions and years. The pilot dominates the posterior, so this matters little.
- The survey adjustment ratio (0.50) is a convention, not estimated from Nimbus data. The survey carries little weight in the final posterior.
