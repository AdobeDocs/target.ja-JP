---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** Set the goal metric and additional metrics of an Adobe Target A/B, Experience Targeting (XT), or Multivariate Test (MVT) activity to determine when a visit is successful, and know which characters are not allowed in metric names.

**Intents:**

* Select a success metric in the Reporting Settings section of the Goals & Settings page.
* Mark a success metric as a primary metric.
* Provide an Estimated Value of the Conversion so that Target can calculate an estimated lift in revenue.
* Track more than the goal metric by adding a new metric.
* Name or rename a metric without using characters that are not allowed.

**Glossary:**

* **Success metric** *(product-specific)*: a metric used in an Adobe Target A/B, Experience Targeting (XT), or Multivariate Test (MVT) activity to determine when a visit is successful. Success metrics are divided into the categories Conversion, Revenue, and Engagement. You can use any of the pre-built success metrics, or create a custom success metric.
* **Primary metric** *(product-specific)*: a success metric marked as primary. Reports and Experience Cloud cards default to show the primary metric, if one is set.
* **Estimated Value of the Conversion** *(product-specific)*: a field that provides a value for your goal, which enables Target to calculate an estimated lift in revenue.

**Guardrails:**

* The following characters are not allowed when you name or rename a metric: `/` (forward slash), `?` (question mark), `#` (number sign), `:` (colon), `=` (equals to), `+` (plus), `-` (minus), `@` (at sign).
* The Estimated Value of the Conversion field is not available for the Page Score metrics.
* Without the Estimated Value of the Conversion field, incremental revenue for any non-revenue metric cannot be calculated.

**Applicability:**

* This page applies when Adobe Target is the reporting source.

**Terminology:**

* Canonical name: Experience Targeting — Acronym: XT (Experience Targeting)
* Canonical name: Multivariate Test — Acronym: MVT (Multivariate Test)

**FAQ:**

* **Which categories of success metrics can I choose?** The Select Metrics option lists success metrics divided into the categories Conversion, Revenue, and Engagement.
* **Can I create my own success metric?** Yes. You can use any of the pre-built success metrics, or create a custom success metric.
* **Which metric do reports and Experience Cloud cards show by default?** They default to show the primary metric, if one is set.
* **Is the Estimated Value of the Conversion field required?** No. The field is optional; however, incremental revenue for any non-revenue metric cannot be calculated without it.
* **How do I track more than the goal metric?** Click Add a new metric, then select and configure each additional metric.
* **Which button do I click when I am finished setting my metrics?** Click Continue in an XT activity, or Save and Close in an MVT activity.

**Related pages:**

* Details about success metrics: Success Metrics (c-activities/r-success-metrics/success-metrics.md)
* Reporting source other than Adobe Target (Adobe Analytics): Adobe Analytics as the reporting source for Target (c-integrating-target-with-mac/a4t/a4t.md)
* Reporting source other than Adobe Target (Adobe Customer Journey Analytics): Target reporting in Adobe Customer Journey Analytics (c-integrating-target-with-mac/cja/target-reporting-in-cja.md)
* More information about the Estimated Value of the Conversion field: Estimating Lift in Revenue (administrating-target/r-target-account-preferences/estimating-lift-in-revenue.md)

**Personas:**

* **marketer:** Can select a success metric in the Reporting Settings section of the Goals & Settings page, from the categories Conversion, Revenue, and Engagement. Can use any of the pre-built success metrics, or create a custom success metric. Can mark a success metric as a primary metric, which reports and Experience Cloud cards default to show if one is set. Can use the Estimated Value of the Conversion field, if enabled, so that Target can calculate an estimated lift in revenue. Can select Add a new metric to track more than the goal metric. Can select Continue in an XT activity, or Save and Close in an MVT activity, when finished. The page states that the Estimated Value of the Conversion field is optional and is not available for the Page Score metrics. Where: "Set a metric".

**Onboarding:**

* **Level:** Intermediate
* **First minimal step:** Select a success metric in the Reporting Settings section of the Goals & Settings page.

+++

<!-- ai-section-version: 1 | source-hash: 1d8508bb -->
