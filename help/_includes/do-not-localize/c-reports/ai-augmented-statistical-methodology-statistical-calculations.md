---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** This page documents the detailed statistical calculations (Welch's t-test and Bayesian) behind the Conversion Rate, Confidence Interval, Lift, Confidence and Chance to Beat Control metrics reported for manual A/Bn tests in Adobe Target.

**Intents:**

* Understand how the Conversion Rate (mean) and its Confidence Interval are calculated for each experience.
* Understand how Lift and the Confidence Interval of Lift are calculated against the control experience.
* Understand how Confidence is calculated with a two-tailed Welch's t-test.
* Understand how the Bayesian methodology expresses results, including Average Lift, the credible interval and Chance to Beat Control.
* Find out how to perform the calculations offline.

**Glossary:**

* **Conversion Rate (mean)** *(product-specific)*: for each experience, the ratio of the sum of the metric to the number of units assigned to that metric.
* **Counting methodology** *(product-specific)*: determines what each unit is in the sum. With Visitors, each unit is a unique visitor, defined as a unique participant in the activity for the life of the activity. With Visits, each unit is a unique visit, defined as a unique participant in an experience during a Target session (with a unique `sessionId`); a new visit is counted when the `sessionId` changes or the visitor reaches the conversion step. With Activity Impressions, each unit is a unique impression, defined as each time a visitor loads any page of the activity.
* **Confidence Interval of Conversion Rate:** the range of possible conversion rates that is consistent with the underlying data, used to quantify the uncertainty of the conversion rate, which is an estimate of the "true" conversion rate. Target always reports a 95% confidence interval.
* **Lift:** the relative "delta" in conversion rates between an experience and the control experience. If the conversion rate of the control experience is 0, there is no lift.
* **Confidence Interval of Lift:** the 95% confidence interval of the lift between an experience and the control experience, shown in a boxplot with the average value in the Average Lift and Confidence Interval column, calculated with the "Delta" method.
* **Confidence:** the probability (denoted as a percentage) of obtaining a result as extreme as the one that is observed, given the null hypothesis is true. In terms of p-values, the confidence displayed is 1 - p-value.
* **Welch's t-test:** a two-tailed test performed between the test experience and the control experience to test if the means of the test and control experiences are the same. It does not assume that the variance of each experience is equal.
* **Bayesian:** a statistical methodology whose report expresses results as probabilities, computed from the full posterior distribution of each experience's goal metric, instead of computing a p-value from an approximated distribution.
* **Average Lift and Credible interval** *(Bayesian)*: together measure performance improvement and its uncertainty. Average lift is the mean percentage change between a treatment and the control, while the credible interval defines the range within which the true lift falls at a specified probability.
* **Chance to Beat Control** *(Bayesian)*: the probability that an experience's goal metric outperforms the Control experience. It is the primary decision metric for a Bayesian activity: a challenger experience is a candidate to replace Control when its Chance to Beat Control meets the activity's decision threshold.

**Guardrails:**

* The Bayesian methodology is only available for activities whose primary goal metric is Conversion. Activities with a Revenue or Engagement primary goal always use Welch's t-test.
* The downloaded CSV report includes only raw data and does not include calculated metrics, such as revenue per visitor, lift, or confidence used for A/B tests.

**Terminology:**

* Canonical name: Welch's t-test
* Canonical name: Confidence Interval of Mean/Conversion Rate; "mean" = "conversion rate"
* Acronym: RPV (Revenue Per Visitor)
* Do not confuse: "Welch's t-test" ≠ "Student's t-test" (Welch's t-test is chosen instead of Student's t-test because the variance of each experience is not assumed to be equal)

**FAQ:**

* **Which statistical methodologies does an A/B Test (Manual) activity support?** It supports Welch's t-test and Bayesian, selected per activity in Goals & Settings.
* **Which methodology is used for activities with a Revenue or Engagement primary goal?** Welch's t-test is used for activities with a Revenue or Engagement primary goal.
* **What confidence level does the Confidence Interval use?** Target always reports a 95% confidence interval.
* **When does the lift arrow turn green or red?** The arrow displays in grey until the confidence passes 95%. After confidence passes that threshold, the arrow is green or red based on a positive or negative lift.
* **Why is it safe to monitor a Bayesian report continuously?** Results are expressed as probabilities computed from the full posterior distribution, so there is no statistical penalty for checking results before a fixed sample size is reached, and the Bayesian methodology can converge faster on smaller samples than Welch's t-test.
* **How can I perform the calculations offline?** Download the Target Complete Confidence Calculator Excel file to input the activity's value.

**Examples:**

* Conversion Rate report line (Welch's t-test): for Experience A, the Conversion Rate is 25.81% with a Confidence Interval of ±7.7% and 32 conversions were recorded; given that 124 Visitors saw the experience, this equates to 32/124 = 25.81%.
* Chance to Beat Control (Bayesian): "92% chance B beats A".

**Related pages:**

* Selecting the statistical methodology per activity, and more information about selecting a methodology: Goals & Settings (c-activities/t-test-ab/t-test-create-ab/ab-goals-and-settings.md)
* To download the report data as a CSV file: downloaded CSV report (c-reports/c-report-settings/downloading-data-in-csv-file.md)

**Personas:**

* **marketer:** Can read the lift arrow, which displays in grey until the confidence passes 95%. After confidence passes that threshold, the arrow is green or red based on a positive or negative lift. Can download the Target Complete Confidence Calculator Excel file to input the activity's value. Where: "FAQ".

**Onboarding:**

* **Level:** Experienced
* **First minimal step:** Download the Target Complete Confidence Calculator Excel file to input the activity's value.

+++

<!-- ai-section-version: 1 | source-hash: 6688d9a3 -->
