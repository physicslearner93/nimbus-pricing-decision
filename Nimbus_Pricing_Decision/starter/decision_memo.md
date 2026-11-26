# Decision Memo: Standard Tier Pricing

**To:** CFO, Nimbus Streaming
**From:** Ayobami Olanrewaju, Strategy / Decision Science
**Date:** November 25, 2026
**Re:** Recommendation on the proposed $12.99 to $14.99 Standard tier price change

---

## Recommendation

Proceed with **Full rollout** to $14.99 for all Standard subscribers. Expected 12-month incremental contribution: **$14.8M** (90% interval **$4.0M to $25.0M**). Full rollout is the highest-value choice in **99.1%** of 10,000 simulated scenarios and has a 0.9% chance of losing money against holding the price.

All three decision rules agree:

| Rule | Full | New customers only | Delay 6 months | Hold |
|---|---|---|---|---|
| Expected value | **$14.8M** | -$1.8M | -$16.7M | $0 |
| Risk-adjusted (certainty equivalent) | **$14.7M** | -$1.9M | -$16.8M | $0 |
| Worst-case regret | **$7.6M** | $32.4M | $40.8M | $34.2M |

## What's behind the number

1. **The pilot overstated churn, and we corrected it.** Pilot markets were more urban and higher-income than control markets (both imbalances well above the usual threshold), and those subscribers churn more anyway. The raw pilot showed 4.9 extra points of 3-month churn. After reweighting pilot and control subscribers to look alike (inverse propensity weighting), the estimated price effect is **3.7 points** (95% bootstrap CI 3.1 to 4.3), about a quarter lower, assuming no unmeasured confounding and a correctly specified propensity model. A doubly robust check gives the same 3.7 points.
2. **Three sources agree on about 3.7 points.** Twenty comparable industry price increases (12% to 20%) averaged 3.3 points of extra churn. Our pilot says 3.7, and the customer survey, adjusted for people overstating their intent to cancel, says 3.8. Combining all three gives a best estimate of **3.68 points, with a standard deviation of 0.26 points**.
3. **How that becomes dollars.** At 3.68 points, about 147,000 of our 4M Standard subscribers cancel because of the increase. The 3.85M who stay pay $2 more for 12 months (**+$57.3M** of contribution). Against that, we lose the remaining lifetime contribution of those who leave (**-$35.6M**, using 30 months of remaining tenure) and pay to replace them (**-$5.2M** acquisition cost). New sign-ups paying $14.99 are close to neutral under conservative assumptions (-$1.9M). Net: **+$14.8M**. Delaying is worse because it takes the same churn hit with only half a year of the higher price, and "new customers only" gives up the $57M from the existing base.

## What could change the answer

**Break-even: the price increase stops paying off if price-driven churn exceeds 4.7 points** in the first quarter, against our estimate of 3.68. On our evidence the chance of that is well under 1%.

| Driver (flexed, one at a time) | Profit range for Full | Swing |
|---|---|---|
| Remaining lifetime of a lost subscriber (24 to 36 months) | $23.8M to $5.7M | $18.1M |
| 3-month churn lift (3.42 to 3.94 points, +/- 1 SD) | $18.5M to $11.0M | $7.5M |
| Acquisition cost per replacement ($25 to $45) | $16.2M to $13.3M | $2.9M |
| Contribution margin (58% to 66%) | $13.5M to $16.0M | $2.6M |

Full stays profitable across every one of these ranges. Holding the other inputs at base values, Full breaks even (and Hold becomes better) if:

- price-driven churn is above about **4.7 points**; or
- a lost subscriber would otherwise have stayed about **40 months or more** (Finance assumes 30); or
- replacement acquisition cost rises to about **$135** per subscriber (today $35).

Combinations of smaller adverse changes can also favor Hold, for example churn of 4.2 points together with a 36-month lifetime and higher CAC. This is what happens in the 0.9% of simulations where Hold wins.

One refinement is worth testing: our price-sensitive segment (28% of the base) is likely to churn at about 6.5 points, above break-even. Shielding that group, for example with a targeted retention offer, could lift the expected gain to about $22M before the cost of the offer.

## Recommended next steps

1. **Roll out Full with a churn tripwire.** Track weekly cancellations among Standard subscribers on the new price against the randomly selected holdout in step 2 (measured over the same weeks). **If cumulative incremental churn in the first 6 weeks is running above 2.4 points (half of the 4.7-point break-even), pause and review**, for example by offering affected subscribers a retention discount.
2. **Keep a small holdout.** Hold a randomly selected 2% of Standard subscribers at $12.99 for one quarter. This estimates the incremental churn effect of the price increase and confirms or corrects the 3.68-point estimate.
3. **Test a retention offer for price-sensitive subscribers** within 60 days. The modeled Hybrid improves 12-month incremental contribution by about $7.1M before implementation or offer costs.

*See `nimbus_decision_starter.ipynb` for full methodology, data lineage, and uncertainty quantification, and `assumptions_and_sources.md` for every input and assumption.*
