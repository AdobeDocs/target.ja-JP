---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** This page explains the data points and visualization representations in Adobe Target reports (lift, lift bounds, boxplot graph and confidence) that help you understand the lift bounds and confidence level of your activity to more accurately determine a winner, and how lift bounds are calculated.

**Intents:**

* Interpret the lift, lift bounds, boxplot graph and confidence shown in a Target report.
* Understand how the confidence interval is derived from the variance and the sample size.
* Understand how lift bounds are calculated, with the formulas and an example calculation.
* Know when lift bounds are not displayed.

**Glossary:**

* **Lift** *(product-specific)*: the large number and arrow in the report, which reflect the expected value of the lift. This number is the midpoint of the range of the lift bounds. The arrow displays in grey until the confidence passes 95%, then in red or green based on negative or positive lift, respectively.
* **Lift bounds** *(product-specific)*: the 95% confidence interval of the lift, displayed as a range below the average lift. They represent the lift that the specific experience or offer has over the control experience or offer.
* **Boxplot graph** *(product-specific)*: the graph in the Target interface that represents the expected value and 95% confidence interval of the success metric in question. It is a graphical way to view the lift and lift bounds information.
* **Confidence**: the probability (expressed as a percentage) of obtaining a result less extreme than the one actually observed, if the null hypothesis is true, that is, if there is no difference in conversion rates between that experience or offer and the control experience or offer. In terms of p-values, the displayed confidence is `1 - p-value`.
* **Lift variance**: the value calculated from the Standard Error of Experience N's success metric and the Standard Error of the Control Experience's success metric, used as an input to the lift bounds.
* **t-value**: the critical statistic for the 95% confidence level, which is 1.96.

**Guardrails:**

* Lift bounds are not displayed for any activity when the total number of visits or visitors is fewer than 30.
* For Auto-Allocate activities, no lift bounds are displayed until one experience has attained 60% confidence.

**Applicability:**

* Applies when viewing reports in Table View.
* Does not apply to activities that use Analytics as the reporting source (A4T).

**Terminology:**

* Canonical name: Average Lift, Lift Bounds, and Confidence Interval
* Acronym: A4T (Analytics as the reporting source)

**FAQ:**

* How is the confidence interval determined? The confidence interval is derived from the variance and the sample size (number of visitors): the smaller the variance and the larger the sample size, the narrower the confidence interval.
* What does the length of the boxplot bar represent? The length of the boxplot bar represents how large the confidence interval is, and the bar shifts and changes as you collect more data in your activity.
* What do the colors of the boxplot graph mean? The graph displays any overlap between the confidence interval of a specific experience and the confidence interval of the control in grey, and any range of the experience's confidence interval that is above or below that of the control as green or red, respectively.
* When does the lift arrow turn red or green? The expected lift arrow displays in grey until the confidence passes 95%, then displays as red or green based on negative or positive lift, respectively.
* Why can manual calculations differ from the numbers displayed in the report? Expect minor variances between manual calculations using the formulas and the numbers displayed in the report, because the page views numbers used in manual calculations are rounded off, while the lift shown in the Target report is based on the exact numbers obtained from the total engagement and the engagement count, which can be obtained via the performance report API.
* How is the standard error calculated for revenue success metric activities? The standard error for revenue success metric activities is based on the sample variance of the revenue.

**Examples:**

* Example calculation of lift bounds, with two experiences: Experience A (Control) with 219, 328 visitors, 2,466 conversions and a 1.12% conversion rate, and Experience B with 218, 362 visitors, 3,040 conversions and a 1.39% conversion rate. The page uses it to show how the standard errors, the lift variance and the lift bounds for Experience B are calculated.

**Related pages:**

* Activities that use Analytics as the reporting source, for which this feature is not available: Analytics as the reporting source (A4T) (c-integrating-target-with-mac/a4t/a4t.md)

**Personas:**

* **marketer:** Can interpret the lift, lift bounds and confidence information in a Target report. The page states that this feature is available only when viewing reports in Table View and is not available for activities that use Analytics as the reporting source (A4T). Where: "Average Lift, Lift Bounds, and Confidence Interval".

**Onboarding:**

* **Level:** Intermediate, Experienced
* **First minimal step:** View the report in Table View, the only view in which this feature is available, for an activity that does not use Analytics as the reporting source (A4T).

+++

<!-- ai-section-version: 1 | source-hash: 677e8793 -->
