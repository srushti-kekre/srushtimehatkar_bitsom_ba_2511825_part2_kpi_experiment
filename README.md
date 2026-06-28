# Part 2: KPI Framework, Business Experiment Analysis & Decision Recommendation

**Student:** Srushti Mehatkar  
**Student ID:** bitsom_ba_2511825  
**Required repository:** `srushtimehatkar_bitsom_ba_2511825_part2_kpi_experiment`

## Business Context and Decision

A subscription-based digital product company tested a new onboarding and activation experience against its existing onboarding flow.

Leadership must decide whether the Treatment experience should be launched to all new users, restricted to selected users, continued as an experiment, or rejected.

The decision affects:

- New users receiving the onboarding experience
- Product and growth teams responsible for activation
- Customer support teams managing onboarding-related queries
- Finance and commercial teams monitoring revenue quality and refunds
- Leadership responsible for launch risk and resource allocation

The primary metric expected to improve is **Paid Conversion Rate**. A recommendation requires evidence of:

1. A statistically and practically meaningful conversion improvement
2. Stable or acceptable guardrail performance
3. No material experiment-group imbalance
4. Consistent or explainable segment-level performance
5. A rollout cohort whose performance is directly analysed rather than inferred

## Dataset Description

- Source: `data/campaign_experiment_data.xlsx`
- Raw rows: **1,408**
- Unique users after exact-duplicate removal: **1,400**
- Control users: **690**
- Treatment users: **710**
- Experiment dimensions: region, device type, traffic source and plan type
- Outcomes: funnel activity, paid conversion, revenue, support tickets, refunds, conversion time and engagement

## North Star Metric

### Paid Conversion Rate

Paid Conversion Rate is the North Star because the experiment is intended to move newly acquired users from onboarding into paid product usage.

It connects to business growth through:

- Expansion of the paid subscriber base
- Improved return on acquisition and onboarding investment
- Higher revenue opportunity from newly activated users
- Better conversion efficiency across the early customer journey

Landing visits, trial starts and onboarding completion are supporting metrics because they explain where the funnel changes. Engagement, revenue and conversion speed are quality indicators. Refunds and support tickets are guardrails.

Optimising paid conversion blindly could create low-quality growth through:

- Higher support demand
- Increased refunds
- Lower revenue per converted user
- Poorer plan mix
- Segment-specific deterioration
- Short-term conversions without sustainable product engagement

## KPI Tree

The KPI tree is available at `outputs/kpi_tree.png`.

It contains:

- North Star: Paid Conversion Rate
- Primary drivers:
  - Activation Funnel
  - Engagement Quality
  - Monetisation
- Two sub-drivers under each primary driver
- Separate guardrails:
  - Refund Rate
  - Support Ticket Rate
  - Revenue per Converted User

The guardrails are shown separately because they do not drive conversion; they prevent the company from improving conversion at an unacceptable business cost.

## Data Preparation and Validation

The detailed audit is in `analysis/experiment_analysis.xlsx`.

### Missing values

| Field | Raw missing | Treatment |
|---|---:|---|
| device_type | 18 | Filled as `Unknown` |
| traffic_source | 24 | Filled as `Unknown` |
| engagement_score | 14 | Retained as missing; averages use available observations |
| days_to_convert | 1336 | Structurally missing for non-converters |

All converted users have a valid `days_to_convert`, and no non-converted user has a populated conversion day.

### Duplicate users

- Duplicate user IDs: **8**
- Exact duplicate copies removed: **8**
- Conflicting duplicate user IDs: **0**
- Cross-group contamination: **0**

The first identical record was retained and the later copy was removed. No user appeared in both Control and Treatment.

### Binary validation

All required binary fields contain valid `0` or `1` values. Support ticket counts are non-negative integers.

### Revenue outliers

Revenue outliers were identified among converted users using the **1.5×IQR rule**.

- IQR upper threshold: **2,340.63 currency units**
- Flagged converted users: **4**
- Outliers were retained in the primary analysis.
- Median, outlier-excluded mean and P95-winsorised mean were used for sensitivity analysis.

### Segment balance

No tested segment shows statistically significant Control/Treatment imbalance at the 5% level:

| Segment | Chi-square p-value |
|---|---:|
| Region | 0.2637 |
| Device type | 0.9816 |
| Traffic source | 0.0732 |
| Plan type | 0.9648 |

Traffic source is the closest to the threshold and is considered in the interpretation.

## Experiment Analysis Approach

1. Preserved the source dataset.
2. Removed only exact duplicate copies.
3. Validated missing values, binary values, support counts and conversion-day logic.
4. Compared Control and Treatment across every required metric.
5. Analysed region, device type, traffic source and plan type.
6. Performed a one-tailed two-proportion z-test on Paid Conversion Rate.
7. Reported absolute lift, relative lift and a 95% confidence interval.
8. Used Fisher’s exact test for sparse refund events.
9. Tested support-ticket rates, revenue quality, engagement and conversion time.
10. Analysed the exact combined cohort proposed for rollout.

## Overall Experiment Summary

| Metric | Control | Treatment | Change |
|---|---:|---:|---:|
| Paid conversion rate | 3.19% | 7.04% | 3.85% |
| Landing page visit rate | 63.62% | 72.39% | 8.77% |
| Trial start rate | 25.07% | 29.01% | 3.94% |
| Onboarding completion rate | 15.65% | 21.13% | 5.47% |
| Support ticket rate | 14.78% | 24.79% | 10.01% |
| Refund rate | 0.00% | 0.42% | 0.42% |
| Average revenue per user | 51.97 | 54.25 | 2.28 |
| Revenue per converted user | 1,630.10 | 770.41 | -859.69 |
| Average engagement score | 57.03 | 62.94 | 5.91 |
| Average days to convert | 8.86 | 6.40 | -2.46 |

## Hypothesis Test Summary

- Null hypothesis: Treatment paid conversion rate is less than or equal to Control
- Alternate hypothesis: Treatment paid conversion rate is greater than Control
- Test: One-tailed two-proportion z-test
- Significance level: 5%
- Control: 22/690 converted
- Treatment: 50/710 converted
- Absolute lift: **3.85%**
- Relative lift: **120.87%**
- One-tailed p-value: **0.000549**
- 95% confidence interval for absolute lift: **1.56% to 6.15%**

The null hypothesis is rejected. The Treatment experience produces a statistically significant and potentially meaningful improvement in paid conversion.

## Guardrail Review

### Support ticket rate

Treatment increases the support-ticket rate from **14.78%** to **24.79%**.

- Absolute increase: **10.01%**
- Two-tailed p-value: **0.000003**

This is a **confirmed guardrail breach** and prevents a full rollout without support-process investigation.

### Refund rate

Three refund events occur in Treatment and none in Control. Fisher’s exact p-value is **0.250**. The direction is concerning, but the evidence is sparse and not statistically conclusive.

### Revenue quality

Raw revenue per converted user is lower in Treatment, but the estimate is influenced by four IQR outliers.

- Raw Welch p-value: **0.079**
- Outlier-excluded Welch p-value: **0.374**
- Control median: **813.14**
- Treatment median: **452.48**

Revenue quality remains a monitoring concern, not a confirmed deterioration.

### Engagement and speed

Treatment users have higher engagement and convert faster. Both differences are statistically significant and support continued controlled testing.

## Selected-Cohort Analysis

The proposed rollout cohort is defined as:

> Mobile device **AND** Free plan **AND** North/East region **AND** traffic source is not Social.

This exact combined cohort contains 93 Control and 93 Treatment users.

| Metric | Control | Treatment |
|---|---:|---:|
| Paid conversion rate | 2.15% | 10.75% |
| Support ticket rate | 15.05% | 21.51% |
| Refund rate | 0.00% | 1.08% |
| Average revenue per user | 10.80 | 76.34 |
| Average engagement score | 59.17 | 63.82 |
| Average days to convert | 11.50 | 6.70 |

The cohort’s conversion lift is **8.60%**, with a two-tailed p-value of **0.0170**.

Support tickets are directionally higher by **6.45%**, but the difference is not statistically conclusive at 5%.

## Final Recommendation

### Controlled selected-cohort launch

Do **not** launch the Treatment experience to all users.

Conduct a controlled rollout only to the validated Mobile–Free–North/East–non-Social cohort, subject to:

- Weekly support-ticket review
- Refund monitoring
- Revenue median and plan-mix monitoring
- Engagement and conversion-speed checks
- A predefined pause rule based on operational support capacity

The Social segment shows a negative directional result, but the difference is not statistically conclusive. Its exclusion from the initial rollout is therefore precautionary and should be revisited through further testing.

## Assumptions and Limitations

- No minimum detectable effect or business lift threshold was supplied.
- Segment findings are exploratory and may have limited statistical power.
- Engagement averages use available observations; missing scores are not imputed.
- Revenue is reported in **currency units** because the source does not identify a currency.
- Outliers are retained in the primary result and handled through sensitivity analysis.
- The selected cohort is supported by the current sample, but further validation is required before expansion.
- Short-term 30-day outcomes may not represent long-term retention or lifetime value.

## Screenshots Included

- `screenshots/summary_metrics.png`
- `screenshots/hypothesis_test_output.png`
- `screenshots/kpi_tree_preview.png`

## Supporting Script

`process_part2.py` is included as a calculation-verification script. It reproduces the key cleaning checks, experiment metrics, statistical tests and selected-cohort logic. It does not replace the required Excel deliverables.
