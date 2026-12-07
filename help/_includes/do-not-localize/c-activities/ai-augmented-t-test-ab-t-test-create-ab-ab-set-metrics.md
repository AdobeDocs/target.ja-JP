---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** This page explains how to set the goal metric and additional metrics of an Adobe Target A/B, Experience Targeting (XT), or Multivariate Test (MVT) activity to determine when a visit is successful, and which characters are not allowed in metric names.

**Intents:**

* Select a success metric in the Reporting Settings section of the Goals & Settings page.
* Choose among the Conversion, Revenue, and Engagement categories of success metrics.
* Use a pre-built success metric or create a custom success metric.
* Mark a success metric as a primary metric.
* Provide an Estimated Value of the Conversion for a goal.
* Add more metrics to track more than the goal metric.
* Name or rename a metric without using a character that is not allowed.

**Glossary:**

* **Success metric:** a metric used in an A/B, XT, or MVT activity to determine when a visit is successful. Success metrics are divided into the categories Conversion, Revenue, and Engagement. *(product-specific)*
* **Primary metric:** a success metric marked as primary. Reports and Experience Cloud cards default to show the primary metric, if one is set. *(product-specific)*
* **Select Metrics:** the option that lists the success metrics you can choose for your activity. *(product-specific)*
* **Estimated Value of the Conversion:** an optional field, when enabled, that provides a value for your goal so that Target can calculate an estimated lift in revenue. Its data type is currency, and it is progressively shown after the user indicates the action taken to satisfy the goal. *(product-specific)*

**Guardrails:**

* The Estimated Value of the Conversion field is not available for the Page Score metrics.
* Incremental revenue for any non-revenue metric cannot be calculated without the Estimated Value of the Conversion field.
* When you name or rename a metric, the following characters are not allowed: `/` (forward slash), `?` (question mark), `#` (number sign), `:` (colon), `=` (equals to), `+` (plus), `-` (minus), `@` (at sign).

**Applicability:**

* Applies when Adobe Target is the reporting source. For the other reporting sources, the page points to separate pages (see Related pages).

**Terminology:**

* Canonical names: Experience Targeting — Acronym: XT; Multivariate Test — Acronym: MVT.

**FAQ:**

* **Where do I select a success metric?** In the Reporting Settings section of the Goals & Settings page.
* **Which categories of success metrics are available?** Conversion, Revenue, and Engagement.
* **Can I use my own success metric?** Yes. You can use any of the pre-built success metrics, or create a custom success metric.
* **What does the primary metric change?** Reports and Experience Cloud cards default to show the primary metric, if one is set.
* **Is the Estimated Value of the Conversion field required?** No, the field is optional. However, incremental revenue for any non-revenue metric cannot be calculated without it.
* **Which characters are not allowed in a metric name?** The forward slash, question mark, number sign, colon, equals to, plus, minus, and at sign.

**Related pages:**

* For detailed information about success metrics: Success Metrics (c-activities/r-success-metrics/success-metrics.md)
* For more information about the Estimated Value of the Conversion field: Estimating Lift in Revenue (administrating-target/r-target-account-preferences/estimating-lift-in-revenue.md)
* When Adobe Analytics is the reporting source: Adobe Analytics as the reporting source for Target (c-integrating-target-with-mac/a4t/a4t.md)
* When Adobe Customer Journey Analytics is the reporting source: Target reporting in Adobe Customer Journey Analytics (c-integrating-target-with-mac/cja/target-reporting-in-cja.md)

**Personas:**

* **marketer:** Can set the goal metric of an A/B, Experience Targeting (XT), or Multivariate Test (MVT) activity by selecting a success metric in the Reporting Settings section of the Goals & Settings page. Can choose among Conversion, Revenue, and Engagement, use a pre-built or custom success metric, mark a primary metric, and add more metrics. The page states that the characters / ? # : = + - @ are not allowed in metric names. Where: "Set a metric".

**Onboarding:**

* **Level:** Intermediate
* **First minimal step:** In the Reporting Settings section of the Goals & Settings page, select a success metric.

+++

<!-- ai-section-version: 1 | source-hash: 35dfb75d -->
