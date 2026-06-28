# Hypothesis Test Notes

## Business Decision

Leadership must decide whether the new onboarding experience should be launched to all users, restricted to selected users, continued as an experiment or rejected.

A launch decision requires:

- Improvement in Paid Conversion Rate
- Statistical and practical evidence
- Acceptable guardrail performance
- No material group-assignment imbalance
- Direct evidence for any recommended rollout segment

## Primary Metric

**Paid Conversion Rate**

This metric is selected because the experiment is intended to convert newly onboarded users into paying subscribers. Funnel and engagement metrics explain the mechanism, but paid conversion is the downstream commercial outcome.

## Hypotheses

- **Null hypothesis (H0):** Treatment paid conversion rate is less than or equal to Control paid conversion rate.
- **Alternate hypothesis (H1):** Treatment paid conversion rate is greater than Control paid conversion rate.
- **Test type:** Two-proportion z-test with a one-tailed decision rule
- **Significance level:** 0.05
- **Decision rule:** Reject H0 when the one-tailed p-value is below 0.05.

A one-tailed test is used because the business question is explicitly whether Treatment improves conversion. The direction is stated before interpreting the result.

## Test Inputs

| Input | Control | Treatment |
|---|---:|---:|
| Paid conversions | 22 | 50 |
| Valid users | 690 | 710 |
| Conversion rate | 3.1884% | 7.0423% |

## Test Output

| Measure | Result |
|---|---:|
| Absolute lift | 3.8538% |
| Relative lift | 120.87% |
| Z statistic | 3.2640 |
| One-tailed p-value | 0.000549 |
| Two-tailed p-value | 0.001099 |
| 95% CI lower bound | 1.5603% |
| 95% CI upper bound | 6.1474% |

## Statistical Decision

The one-tailed p-value is below 0.05, so H0 is rejected.

Treatment produces a statistically significant paid-conversion improvement.

The estimated absolute lift is **3.85%**, and the 95% confidence interval is approximately **1.56% to 6.15%**.

No minimum business lift or minimum detectable effect was provided. The confidence interval is therefore reported to help leadership assess practical significance.

## Guardrail Statistical Evidence

### Support ticket rate

- Control: 14.78%
- Treatment: 24.79%
- Absolute increase: 10.01%
- Two-tailed p-value: 0.000003

**Interpretation:** This is a statistically significant guardrail breach. It blocks an unrestricted launch.

### Refund rate

- Control refunds: 0
- Treatment refunds: 3
- Test: Fisher’s exact test
- Two-tailed p-value: 0.250

**Interpretation:** Refunds appear only in Treatment, but the event count is too sparse for a conclusive difference. A proportion z-test is not used because of the zero cell and low event count.

### Revenue per converted user

- Raw Control mean: 1,630.10
- Raw Treatment mean: 770.41
- Raw Welch p-value: 0.079
- Control median: 813.14
- Treatment median: 452.48
- Outlier-excluded p-value: 0.374

**Interpretation:** Revenue is directionally lower in Treatment, but the result is outlier-sensitive and not statistically conclusive at 5%.

### Average days to convert

- Control: 8.86
- Treatment: 6.40
- Welch p-value: 0.0083

**Interpretation:** Treatment converts faster, which is a positive supporting result.

### Engagement score

- Control: 57.03
- Treatment: 62.94
- Welch p-value: 4.54637e-15

**Interpretation:** Treatment engagement is materially and statistically higher. Missing engagement values are excluded rather than imputed.

### Social segment conversion

- Control: 7.75%
- Treatment: 6.06%
- Two-tailed p-value: 0.590

**Interpretation:** Social is directionally lower in Treatment, but the difference is not statistically conclusive. Exclusion from the initial rollout is precautionary, not proof of harm.

## Selected-Cohort Test

The proposed rollout intersection is:

> Mobile AND Free plan AND North/East AND non-Social traffic.

| Input | Control | Treatment |
|---|---:|---:|
| Users | 93 | 93 |
| Paid conversions | 2 | 10 |
| Conversion rate | 2.15% | 10.75% |

- Absolute lift: 8.60%
- Two-tailed p-value: 0.0170
- 95% CI: 1.65% to 15.55%

This combined cohort shows statistically significant improvement and supports a controlled rollout.

Its support-ticket increase is 6.45%, with p=0.255. The increase is not statistically conclusive, but operational safeguards remain necessary.

## Business Interpretation

The experiment succeeds on its North Star, but the full Treatment population creates a confirmed support burden.

The statistical evidence therefore supports:

- No full launch
- A controlled selected-cohort rollout
- Continued guardrail monitoring
- Further investigation of support-ticket causes
- Further testing before expanding to Social traffic or the entire population
