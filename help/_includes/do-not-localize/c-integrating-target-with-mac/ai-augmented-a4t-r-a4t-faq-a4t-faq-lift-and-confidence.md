---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** This FAQ answers questions about how lift and confidence are calculated, which metrics they support, and where they are available when Analytics is used as the reporting source for Target (A4T).

**Intents:**

* Find out how lift and confidence are defined and calculated.
* Find out which metrics are supported in lift and confidence and which are not.
* Understand how the confidence calculation in A4T differs from the use of binary metrics in a regular t-test.
* Find out whether lift and confidence can be used in Ad Hoc Analysis or Report Builder.
* Find out where to look for offline calculations for A4T.

**Glossary:**

* **A4T:** Analytics is used as the reporting source for Target. *(product-specific)*
* **Lift:** The percent difference between the results of the control page and a successful test variant.
* **Confidence:** A probability, expressed as a percentage, that is equal to `1 - p-value`, where the `p-value` is computed from a t-test.
* **Non-calculated (standard) events:** Events that are supported in lift and confidence. They become the numerator in the lift function. Examples are orders, revenue, activity conversions, and custom events 1-1000.
* **Normalizing metric:** The denominator of the lift function (impressions, visits or visitors).

**Guardrails:**

* Calculated metrics are not currently supported in lift and confidence functions.
* The numerator of the lift function cannot be a calculation itself.
* Lift and confidence do not work in Ad Hoc Analysis or Report Builder.
* Lift and confidence cannot be calculated manually for continuous variables. It is possible to calculate them manually for binary metrics.

**Terminology:**

* Acronyms used on the page: AOV (Average Order Value), RPV (Revenue/Visitor)
* Synonyms: "non-calculated events" = "standard events"

**FAQ:**

* **Can offline calculations be performed for A4T?** Yes, but they require a step with data exports in Analytics.
* **How are lift and confidence calculated?** Lift is the percent difference between the results of the control page and a successful test variant. Confidence is equal to `1 - p-value`, where the `p-value` is computed from a t-test.
* **Why are lift and confidence not available on calculated metrics?** Analytics calculates metrics at an aggregate level, rather than at a visitor level, and confidence, in particular, is a visitor-level calculation.
* **Which metrics are supported in lift and confidence?** Non-calculated (standard) events are supported. Common optimization metrics, such as conversion rate (Orders/Visitor) and RPV (Revenue/Visitor), are supported.
* **How is confidence calculated differently in A4T?** Analytics treats all metrics as non-binary, so it computes confidence and p-values differently from the use of binary metrics in a regular t-test. The calculations allow each user to have a continuous metric outcome (not just 1 or 0) and the variance for each experience is calculated appropriately. Extreme orders are not considered, and the confidence calculation does not apply a Bonferroni correction for multiple offers.
* **Do lift and confidence work in Ad Hoc Analysis and Report Builder?** No.

**Examples:**

* Unsupported: Average Order Value (Revenue/Order, per Visitor), because the numerator is a calculated metric.
* Unsupported: calculated metrics that are the sum of standard events, for example ten different lead forms tracked in ten separate events and added together to get the total lead submissions.
* Supported: conversion rate (Orders/Visitor) and RPV (Revenue/Visitor).

**Best practices:**

* Recommendation for AOV: consider the two influencing metrics of AOV, Revenue Per Visitor and Conversion Rate.
* Recommended method to track lead forms: implement a single lead submission event in Analytics and then use an eVar to collect the type of lead form. This method requires fewer variables and ensures that the single lead submission metric can be used in lift and confidence functions.

**Related pages:**

* For offline calculations for A4T and for how confidence is calculated: Statistical calculations in A/Bn tests (c-reports/statistical-methodology/statistical-calculations.md)

**Personas:**

* **marketer:** Can find out how lift and confidence are calculated for A4T: lift is the percent difference between the control page and a successful test variant, and confidence equals `1 - p-value`, computed from a t-test. Can use non-calculated (standard) events such as orders, revenue, activity conversions and custom events 1-1000 as the numerator, with impressions, visits or visitors as the denominator. Can use conversion rate (Orders/Visitor) and RPV (Revenue/Visitor). The page states that lift and confidence do not work on calculated metrics such as Average Order Value, or in Ad Hoc Analysis or Report Builder. Where: "How lift and confidence are calculated".

**Onboarding:**

* **Level:** Intermediate, Experienced
* **First minimal step:** Use a non-calculated (standard) event, such as orders or revenue, as the numerator of the lift function, with impressions, visits or visitors as the denominator.
* **Success check:** Lift and confidence are available for the metric. Common optimization metrics such as conversion rate (Orders/Visitor) and RPV (Revenue/Visitor) are supported in lift and confidence.

+++

<!-- ai-section-version: 1 | source-hash: 0c2aa76d -->
