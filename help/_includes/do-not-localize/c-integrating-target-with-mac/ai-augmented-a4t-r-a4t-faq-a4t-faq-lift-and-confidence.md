---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** This FAQ answers questions about how lift and confidence are calculated, and which metrics and tools support them, when using Adobe Analytics as the reporting source for Adobe Target (A4T).

**Intents:**

* Understand how lift is calculated.
* Understand how confidence is calculated.
* Find out why lift and confidence are not available on calculated metrics.
* Identify which metrics are supported in lift and confidence.
* Find out whether lift and confidence work in Ad Hoc and Report Builder.
* Find out whether offline calculations are possible for A4T.

**Glossary:**

* **Lift:** the percent difference between your control page results and a successful test variant.
* **Confidence level:** a probability, expressed as a percentage, that is equal to `1 - p-value`, where the `p-value` is computed from a t-test.

**Guardrails:**

* Calculated metrics are not currently supported in lift and confidence functions.
* The numerator in the lift function cannot be a calculation itself.
* Average Order Value (Revenue/Order, per Visitor) is not supported because the numerator is a calculated metric.
* Calculated metrics that are the sum of standard events are an example of an unsupported use case.
* The confidence calculation does not apply a Bonferroni correction for multiple offers, and extreme orders are not considered.

**Applicability:**

* Lift and confidence do not work in Ad Hoc or Report Builder.

**Terminology:**

* Acronym: A4T (Adobe Analytics as the reporting source for Adobe Target)
* Acronym: AOV (Average Order Value)
* Acronym: RPV (Revenue/Visitor)
* Synonyms: "Non-calculated events" = "standard events"

**FAQ:**

* **Can I perform offline calculations for A4T?** Yes, but it requires a step with data exports in Analytics.
* **How is lift calculated?** Lift is the percent difference between your control page results and a successful test variant.
* **How is confidence calculated?** The confidence level is a probability, expressed as a percentage, that is equal to `1 - p-value`, where the `p-value` is computed from a t-test.
* **Why cannot I see lift and confidence on calculated metrics?** Calculated metrics are not currently supported in lift and confidence functions. Analytics calculates metrics at an aggregate-level, rather than at a visitor-level, and confidence, in particular, is a visitor-level calculation.
* **How does A4T handle confidence calculations?** Adobe Analytics treats all metrics as non-binary, so the calculations used by A4T allow for each user to have a continuous metric outcome (not just 1 or 0 for each user), and the variance for each experience must be calculated appropriately.
* **Do lift and confidence work in Ad Hoc and Report Builder?** No. Lift and confidence do not work in Ad Hoc or Report Builder, and they cannot be calculated yourself for continuous variables. It is possible to calculate them manually for binary metrics.

**Examples:**

* Standard events supported in lift and confidence, where they become the numerator in the lift function: orders, revenue, activity conversions, custom events 1-1000, and so on.
* Common optimization metrics supported in lift and confidence: conversion rate (Orders/Visitor) and RPV (Revenue/Visitor).

**Best practices:**

* Recommended for Average Order Value: consider the two influencing metrics of AOV, Revenue Per Visitors and Conversion Rate.
* Recommended method to track several lead forms: implement a single lead submission event in Analytics and then use an eVar to collect the type of lead form, which requires fewer variables and ensures that you can use the single lead submission metric in lift and confidence functions.

**Related pages:**

* For the statistical calculations behind offline calculations for A4T and confidence: Statistical calculations in A/Bn tests (c-reports/statistical-methodology/statistical-calculations.md)

**Personas:**

* **marketer:** Can use standard events such as orders, revenue, activity conversions and custom events 1-1000 in lift and confidence, along with RPV (Revenue/Visitor). The page recommends, to track several lead forms, implementing a single lead submission event in Analytics and then using an eVar to collect the type of lead form. The page states that calculated metrics are not currently supported in lift and confidence functions, and that Average Order Value is not supported. Where: "Why cannot I see lift and confidence on calculated metrics?".

**Onboarding:**

* **Level:** Intermediate, Experienced
* **First minimal step:** If you track several lead forms, implement a single lead submission event in Analytics and then use an eVar to collect the type of lead form, which is a recommended method.

+++

<!-- ai-section-version: 1 | source-hash: 38079d98 -->
