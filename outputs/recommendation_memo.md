# Recommendation Memo

## Executive Summary

The new onboarding experience increases Paid Conversion Rate from **3.19%** to **7.04%**.

The absolute lift is **3.85%**, and the one-tailed p-value is **0.000549**. The primary experiment outcome is statistically significant.

However, Treatment increases the support-ticket rate from **14.78%** to **24.79%**. The **10.01%** increase is statistically significant and represents a confirmed guardrail breach.

### Recommendation

**Do not launch to all users.**

Conduct a controlled launch only for the directly validated cohort:

> Mobile users on the Free plan in North/East regions, excluding Social traffic.

The exact combined cohort shows conversion increasing from **2.15%** to **10.75%**, an **8.60%** lift with a two-tailed p-value of **0.0170**.

## North Star Metric

**Paid Conversion Rate**

This metric directly reflects the campaign’s objective of converting newly onboarded users into paying subscribers and connects the onboarding investment to commercial growth.

Funnel, engagement and revenue metrics are supporting measures. Refunds, support tickets and revenue per converted user are guardrails.

## KPI Tree Explanation

The KPI tree decomposes Paid Conversion Rate into:

1. Activation Funnel
2. Engagement Quality
3. Monetisation

Each driver has two sub-drivers. Refund Rate, Support Ticket Rate and Revenue per Converted User are shown separately as guardrails.

## Experiment Result Summary

| Metric | Control | Treatment |
|---|---:|---:|
| Landing page visit rate | 63.62% | 72.39% |
| Trial start rate | 25.07% | 29.01% |
| Onboarding completion rate | 15.65% | 21.13% |
| Paid conversion rate | 3.19% | 7.04% |
| Average revenue per user | 51.97 | 54.25 |
| Revenue per converted user | 1,630.10 | 770.41 |
| Support ticket rate | 14.78% | 24.79% |
| Refund rate | 0.00% | 0.42% |
| Average engagement score | 57.03 | 62.94 |
| Average days to convert | 8.86 | 6.40 |

Revenue is reported in **currency units**, because the dataset does not specify a currency.

## Hypothesis Test Interpretation

- Test: One-tailed two-proportion z-test
- Null: Treatment conversion ≤ Control conversion
- Alternate: Treatment conversion > Control conversion
- Significance level: 5%
- One-tailed p-value: 0.000549
- 95% CI for absolute lift: 1.56% to 6.15%

The null hypothesis is rejected. Treatment improves paid conversion.

## Guardrail Analysis

### Support demand

The support-ticket increase is statistically significant and operationally material. This blocks a full rollout until ticket categories, onboarding friction and support capacity are reviewed.

### Refunds

Three Treatment users requested refunds versus none in Control. Fisher’s exact p-value is 0.250. The direction warrants monitoring, but the sample is too sparse for a conclusive difference.

### Revenue quality

Raw revenue per converted user is lower in Treatment. However, four IQR outliers materially affect the mean, and the difference is not statistically significant at 5%.

Leadership should monitor:

- Median revenue per converted user
- Plan mix
- Winsorised revenue
- Revenue by acquisition source

### Engagement and conversion speed

Treatment improves engagement and reduces conversion time. These results support continued controlled use of the experience.

## Segment-Level Insight

The proposed rollout is supported by analysis of the actual combined cohort—not by separately selecting the best-looking dimensions.

The Mobile–Free–North/East–non-Social cohort contains 93 users in each group and shows:

- Conversion lift: 8.60%
- Two-tailed conversion p-value: 0.0170
- Support-ticket increase: 6.45%
- Support-ticket p-value: 0.255

Social traffic is directionally weaker in Treatment, but the difference is not statistically conclusive. Its exclusion is a precautionary phase-one decision.

## Final Recommendation

### Launch only for the selected cohort

Proceed with a controlled rollout to the validated cohort for four weeks.

Do not expand to the full user base until:

1. Support-ticket drivers are identified
2. Support capacity and a pause threshold are approved
3. Refunds remain within an acceptable threshold
4. Revenue median and plan mix remain stable
5. The selected-cohort conversion lift is sustained

## Risks and Limitations

- Segment analyses are exploratory and may be underpowered.
- No minimum detectable effect was provided.
- The dataset covers 30-day outcomes, not long-term retention or lifetime value.
- Revenue is skewed and influenced by outliers.
- Engagement averages use available observations.
- Refund-event counts are sparse.
- The selected cohort requires further validation before broader expansion.

## Next Steps

1. Launch the selected cohort under controlled exposure.
2. Categorise Treatment support tickets to identify onboarding friction.
3. Monitor conversion, support, refunds, median revenue and engagement weekly.
4. Re-test Social traffic separately with revised messaging.
5. Reassess broader rollout after four weeks of stable guardrail performance.
