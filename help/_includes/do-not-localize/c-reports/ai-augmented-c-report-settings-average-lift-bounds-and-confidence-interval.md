---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** Explains how to read the lift, lift bounds, boxplot graph, and confidence information in Adobe Target reports, and how the lift bounds are calculated, so that you can more accurately determine a winner.

**Intents:**

* Interpret the lift value and the arrow shown in an Adobe Target report.
* Read the lift bounds as the 95% confidence interval of the lift.
* Read the boxplot graph and its grey, green, and red colors.
* Understand what the displayed confidence means.
* Understand how the lift bounds are calculated, using the example calculation of the page.
* Find out when lift bounds are not displayed.

**Glossary:**

* **Lift** *(product-specific)*: The large number and arrow in the report. It reflects the expected value of the lift and is the midpoint of the range of the lift bounds. The expected lift arrow displays in grey until the confidence passes 95%. After this threshold, the arrow displays as red or green based on negative or positive lift, respectively.
* **Lift bounds** *(product-specific)*: The 95% confidence intervals of the lift that the specific experience or offer has over the control experience or offer, displayed as a range below the average lift. Loosely speaking, the actual lift has about a 95% chance of being between these bounds.
* **Boxplot graph** *(product-specific)*: A graph in the Target interface that represents the expected value and 95% confidence interval of the success metric in question. It is a graphical way to view the lift and lift bounds information.
* **Confidence:** The probability (expressed as a percentage) of obtaining a result less extreme than the one actually observed, if the null hypothesis is true, that is, if there is no difference in conversion rates between the experience or offer and the control experience or offer. In terms of p-values, the displayed confidence is `1 - p-value`.
* **Confidence interval:** Derived from the variance and the sample size (number of visitors). The smaller the variance and the larger the sample size, the narrower the confidence interval.
* **Lift variance:** Calculated from the Standard Error of the success metric of Experience N and the Standard Error of the success metric of the Control Experience.
* **Standard error:** Calculated in the same way for Experience N and the Control. For activities with the revenue success metric, it is based on the sample variance of the revenue.

**Guardrails:**

* Lift bounds are not displayed for any activity when the total number of visits or visitors is fewer than 30.
* For Auto-Allocate activities, no lift bounds are displayed until one experience has attained 60% confidence.

**Applicability:**

* Applies only when viewing reports in Table View.
* Does not apply: activities that use Analytics as the reporting source (A4T).

**Terminology:**

* Canonical name: Average Lift, Lift Bounds, and Confidence Interval.
* Acronym: A4T = Analytics as the reporting source.
* Synonyms: "experience or offer" = "experience/offer"; "control experience" = "control".
* Do not confuse: "Lift" (the expected value, the midpoint of the lift bounds) ≠ "Lift bounds" (the 95% confidence interval of the lift).

**FAQ:**

* **What does the large number and arrow in the report show?** The expected value of the lift, which is the midpoint of the range of the lift bounds.
* **Why is the expected lift arrow grey?** It displays in grey until the confidence passes 95%. After this threshold, it displays as red or green based on negative or positive lift, respectively.
* **What do the colors of the boxplot graph mean?** Any overlap between the confidence interval of a specific experience and the confidence interval of the control displays in grey. Any range of the confidence interval of a specific experience that is above or below that of the control displays as green or red, respectively.
* **What do the lift bounds represent?** The 95% confidence intervals of the lift that the specific experience or offer has over the control experience or offer.
* **How can the confidence interval be narrower?** The smaller the variance and the larger the sample size, the narrower the confidence interval.
* **Why do manual calculations differ from the report?** Expect minor variances. The page views numbers used in manual calculations are rounded off, while the lift shown in the Target report is based on the exact numbers obtained from the total engagement and the engagement count.
* **When are lift bounds not displayed?** When the total number of visits or visitors is fewer than 30 for any activity, and for Auto-Allocate activities until one experience has attained 60% confidence.

**Examples:**

* Example activity with two experiences: Experience A (Control) has 2,466 conversions, and a 1.12% conversion rate. Experience B has 3,040 conversions, and a 1.39% conversion rate. The page uses these results to calculate the Standard Error of each experience, the Lift Variance for Experience B, and the Lift Bounds for Experience B.

**Related pages:**

* Activities that use Analytics as the reporting source: Analytics as the reporting source (A4T) (c-integrating-target-with-mac/a4t/a4t.md)

**Personas:**

* **marketer:** Can interpret the lift, lift bounds, boxplot graph and confidence in Target reports viewed in Table View to more accurately determine a winner. The page states that lift bounds are not displayed when the total number of visits or visitors is fewer than 30. Where: "Interpret the data".

**Onboarding:**

* **Level:** Intermediate, Experienced
* **First minimal step:** View the report in Table View and read the large lift number and arrow, then the lift bounds displayed as a range below it.
* **Success check:** The lift bounds display as a range below the average lift, and the lift arrow displays as red or green instead of grey once the confidence passes 95%.

+++

<!-- ai-section-version: 1 | source-hash: d161447e -->
