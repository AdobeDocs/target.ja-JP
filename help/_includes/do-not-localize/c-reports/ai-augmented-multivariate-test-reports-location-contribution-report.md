---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** The Location Contribution report shows the performance of each element and each offer of a multivariate test (MVT) activity in Adobe Target, through an element table and an offer table.

**Intents:**

* Display the Location Contribution report from the Reports tab of an MVT activity.
* Identify which of the elements where offers were added results in the most conversions.
* Compare the conversion rate, the lift, and the confidence of each offer in each element.
* Determine which offers are the most successful.
* Change the metric, the start and end dates, or the audience used in the report.

**Glossary:**

* **Location Contribution report** *(product-specific)*: Report of an MVT activity that shows the performance of each element and each offer. Its top shows the metric, the start and end dates, and the audience used in the report.
* **Element table** *(product-specific)*: First table of the report. It shows the relative influence of each element.
* **Offer table** *(product-specific)*: Second table of the report. It provides an offer-level report with the conversion rate, the lift, and the confidence of each offer in each element. Its second column shows the values of the selected metric (conversion rate, RPV, AOV, orders, or engagement metrics) for the offer and one standardization.
* **Reports tab**: Tab of the activity that holds the Location Contribution icon used to display the report.

**Guardrails:**

* The audience and metric pickers are available only if Analytics is used as the reporting source (A4T).
* The data for the report is fetched from the Target backend, even if the activity is configured to use Analytics as the reporting source (A4T).
* The data for the report is fetched for the "Production" environment, even if a different default environment is defined at the Target account level.

**Terminology:**

* Canonical name: Location Contribution report — variants: Location Contribution report (MVT).
* Canonical name: multivariate test — Acronym: MVT.
* Acronym: A4T — used on the page for Analytics as the reporting source.
* Do not confuse: "Element table" ≠ "Offer table" (the first shows the relative influence of each element; the second is an offer-level report).

**FAQ:**

* **Where do I display the Location Contribution report?** Click the Location Contribution icon on the Reports tab of the activity.
* **What does the element table show?** It shows the relative influence of each element, that is, which of the elements where you have added offers results in the most conversions.
* **What does the offer table show?** It shows the conversion rate, the lift, and the confidence of each offer in each element, which helps you determine which offers are the most successful.
* **Can I change the metric, the dates, or the audience?** Yes, you can change any of these factors at the top of the report. The audience and metric pickers are available only if Analytics is used as the reporting source (A4T).
* **Where does the data for the report come from?** It is fetched from the Target backend, for the "Production" environment, even if the activity uses Analytics as the reporting source (A4T).

**Related pages:**

* For the other views and reports: Display a report (c-reports/reports.md)

**Personas:**

* **marketer:** Can display the Location Contribution report from the Reports tab of a multivariate test (MVT) activity and use its element table and offer table. The element table shows which of the elements where offers were added results in the most conversions. The offer table shows the conversion rate, the lift, and the confidence of each offer in each element, which helps determine the most successful offers. The metric, the start and end dates, and the audience can be changed. The page states that the audience and metric pickers are available only if Analytics is used as the reporting source (A4T). Where: "Report tables".

**Onboarding:**

* **Level:** Intermediate
* **First minimal step:** Click the Location Contribution icon on the Reports tab of the multivariate test activity to display the report.
* **Success check:** The report shows the metric, the start and end dates, and the audience at the top, followed by the element table and the offer table.

+++

<!-- ai-section-version: 1 | source-hash: cf057363 -->
