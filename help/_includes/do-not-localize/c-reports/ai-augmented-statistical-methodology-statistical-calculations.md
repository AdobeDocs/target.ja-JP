---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** This page documents the statistical calculations behind the Conversion Rate, Lift, Confidence and Bayesian decision metrics of manual A/Bn tests in Adobe Target, using Welch's t-test and Bayesian methodologies.

**Intents:**

* Understand how Conversion Rate and its Confidence Interval are calculated for each experience.
* Understand how Lift and the Confidence Interval of Lift compare an experience with the control experience.
* Understand how Confidence is derived from a two-tailed Welch's t-test.
* Understand which statistical methodology an A/B Test (Manual) activity supports and when each one is available.
* Understand the Bayesian decision metrics Average lift and credible interval, and Chance to Beat Control.
* Find the resources for performing the calculations offline.

**Glossary:**

* **Conversion rate (mean):** The ratio of the sum of the metric to the number of units assigned to that metric, for each experience. The page also calls it the mean.
* **Counting methodology:** Defines what a unit is in the calculation. The page names three: Visitors, Visits and Activity Impressions.
* **Visitors:** Each unit is a unique visitor, defined as a unique participant in the activity for the life of the activity.
* **Visits:** Each unit is a unique visit, defined as a unique participant in an experience during a Target session (with a unique `sessionId`). When the `sessionId` changes, or the visitor reaches the conversion step, a new visit is counted. *(product-specific)*
* **Activity Impressions:** Each unit is a unique impression, defined as each time a visitor loads any page of the activity.
* **Confidence Interval of Conversion Rate:** The range of possible conversion rates that is consistent with the underlying data.
* **Lift:** The relative "delta" in conversion rates between an experience and the control experience.
* **Confidence Interval of Lift:** Shown as a boxplot in the Average Lift and Confidence Interval column. It represents the average value and the 95% confidence interval of the lift.
* **Confidence:** A probability (denoted as a percentage) of obtaining a result as extreme as the one that is observed, given that the null hypothesis is true. The confidence displayed is *1 - p-value*.
* **Welch's t-test:** A frequentist methodology, based on a fixed-sample-size hypothesis test, that reports a Confidence percentage and a confidence interval. Target performs a two-tailed Welch's t-test between the test experience and the control experience.
* **Bayesian:** A methodology that reports results as probabilities, such as Chance to Beat Control and credible intervals. They are computed from the full posterior distribution of the goal metric of each experience.
* **Average lift and credible interval:** Together they measure the performance improvement and its uncertainty in a Bayesian activity. Average lift is the mean percentage change between a treatment and the control. The credible interval defines the range within which the true lift falls at a specified probability.
* **Chance to Beat Control:** The probability that the goal metric of an experience outperforms the Control experience, for example "92% chance B beats A". It is the primary decision metric for a Bayesian activity.

**Guardrails:**

* In the Welch's t-test calculations, Target always reports a 95% confidence interval.
* If the conversion rate of the control experience is 0, there is no lift.
* In the Welch's t-test report, a Confidence number is reported next to the currently leading or winning experience, and only until the Confidence of the leading experience reaches at least 60%. If the "Control" experience is winning, no Confidence figure is reported.
* The downloaded CSV report includes only raw data. It does not include calculated metrics such as revenue per visitor, lift, or the confidence used for A/B tests.

**Applicability:**

* Welch's t-test: used for activities with a Revenue or Engagement primary goal.
* Bayesian: available only for activities whose primary goal metric is Conversion.
* Activities with a Revenue or Engagement primary goal always use Welch's t-test.

**Terminology:**

* Canonical name: Revenue Per Visitor — Acronym: RPV
* Synonyms: "conversion rate" = "mean"

**FAQ:**

* **Which statistical methodologies does an A/B Test (Manual) activity support?** Welch's t-test and Bayesian. You select the methodology per activity in Goals & Settings.
* **Which methodology applies to an activity with a Revenue or Engagement primary goal?** Welch's t-test, which is always used for these activities. Bayesian is available only for activities whose primary goal metric is Conversion.
* **What confidence interval does Target report for the conversion rate?** In the Welch's t-test calculations, Target always reports a 95% confidence interval.
* **Why is Welch's t-test chosen instead of Student's t-test?** The sample sizes and the variances of the two groups are usually not known to be the same before the experiment runs. Target also allows you to send unequal percentages of traffic to each experience. For these reasons, the variance of each experience is not assumed to be equal.
* **Why does the Lift arrow display in grey?** In the Welch's t-test report, the arrow displays in grey until the confidence passes 95%. After that, it is green or red, based on a positive or negative lift.
* **Can I monitor a Bayesian report before a fixed sample size is reached?** Yes. The page states that you can monitor a Bayesian report continuously, since there is no statistical penalty for checking results before a fixed sample size is reached.
* **How do I compute the calculated metrics offline?** Download the Complete Confidence Calculator Excel file and enter the values of the activity.

**Related pages:**

* To select the statistical methodology of an activity: Goals & Settings (c-activities/t-test-ab/t-test-create-ab/ab-goals-and-settings.md)
* To get the raw data of a report: downloaded CSV report (c-reports/c-report-settings/downloading-data-in-csv-file.md)

**Personas:**

* **marketer:** Can select the statistical methodology per activity in Goals & Settings, either Welch's t-test or Bayesian, and read Conversion Rate, Confidence Interval of Conversion Rate, Lift, Confidence and Chance to Beat Control. Can download the Complete Confidence Calculator Excel file and enter the values of the activity to compute calculated metrics offline. The page states that Bayesian is available only for activities whose primary goal metric is Conversion. Where: "Statistical methodologies".

**Onboarding:**

* **Level:** Experienced
* **First minimal step:** Download the Target Complete Confidence Calculator Excel file and enter the values of the activity to compute the statistical quantities offline.

+++

<!-- ai-section-version: 1 | source-hash: 10a54727 -->
