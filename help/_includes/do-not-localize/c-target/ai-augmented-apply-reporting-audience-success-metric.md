---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** The page explains how to apply a reporting audience to a success metric with the Applied At drop-down list, so that reporting shows data for that audience from the chosen point of the activity onward, and how to view the segmentation in reporting.

**Intents:**

* Apply an audience to a success metric with the Applied At drop-down list.
* Choose among the categories of the Applied At drop-down list: Any visitors to the activity, Only visitors who reach a certain step in the activity, Only visitors who reach conversion.
* Understand which success metrics show data segmented by the audience.
* View the segmentation in reporting with the Audience drop-down list in the report of the activity.

**Glossary:**

* **Reporting audience** *(product-specific)*: An audience applied to a success metric so that reporting numbers can be viewed after the metric has been reached and for subsequent actions.
* **Applied At** *(product-specific)*: The drop-down list that applies an audience to a success metric, for all activities.
* **Any visitors to the activity** *(product-specific)*: Category of the Applied At drop-down list. The visitor must have reached an mbox on the entry page of the activity.
* **Only visitors who reach a certain step in the activity** *(product-specific)*: Category of the Applied At drop-down list. The visitor must have reached an mbox that defines a point in the middle of the activity.
* **Only visitors who reach conversion** *(product-specific)*: Category of the Applied At drop-down list. The visitor must have reached the conversion mbox at the end of the activity.
* **Audience** drop-down list *(product-specific)*: The drop-down list in the report of the activity that you use to select the audience whose segmentation you want to view.

**Guardrails:**

* Success metrics are available only if they are configured for the activity.
* If no success metrics are defined, the Applied At drop-down list shows only two options: Campaign Entry and Conversion.
* Only the success metrics starting from the one to which the audience is applied show reporting data segmented by the audience. The success metrics that precede it are not segmented by the audience and show all visitor data.
* The metrics are considered in their order in the activity definition, with the Primary Goal being last.

**Terminology:**

* Canonical name: Applied At (drop-down list)

**FAQ:**

* **Which activities can use the Applied At drop-down list?** The page states that, for all activities, the Applied At drop-down list applies an audience to a success metric.
* **What does applying an audience to a success metric do?** Reporting numbers can be viewed after the metric has been reached and for subsequent actions.
* **Which categories does the Applied At drop-down list potentially provide?** Any visitors to the activity, Only visitors who reach a certain step in the activity, and Only visitors who reach conversion. Each category corresponds to an mbox that the visitor must have reached.
* **What does the Applied At drop-down list show when no success metrics are defined?** Only two options: Campaign Entry and Conversion.
* **Which success metrics show data segmented by the audience?** Only the success metrics starting from the one to which the audience is applied.
* **How do I view the segmentation in reporting?** Select the desired audience from the Audience drop-down list in the report of the activity.

**Examples:**

* An activity targets all visitors who enter from the home page and reach the conversion page. To drill down on the visitors who added more than $50 to the cart before converting, apply the audience to the success metric that is reached at that point.
* An activity has Success Metric1, Success Metric2, Success Metric3 and the Primary Goal. Reporting Audience1 is set on "Entry" and reporting Audience2 is set on Success Metric2. Audience1 is applied to Visitors, Success Metric1, Success Metric2, Success Metric3 and Primary Goal. Audience2 is not applied to Visitors and Success Metric1, and is applied to Success Metric2, Success Metric3 and Primary Goal.

**Related pages:**

* For success metrics that are available only if they are configured for the activity: Success metrics (c-activities/r-success-metrics/success-metrics.md)

**Personas:**

* **marketer:** Can apply an audience to a success metric with the Applied At drop-down list, choosing among Any visitors to the activity, Only visitors who reach a certain step in the activity and Only visitors who reach conversion. Can select the audience from the Audience drop-down list in the activity report to view the segmentation. The page states that only the success metrics starting from the one to which the audience is applied show data segmented by the audience, and that if no success metrics are defined, the list shows only Campaign Entry and Conversion. Where: "Choose where the audience applies".

**Onboarding:**

* **Level:** Intermediate
* **First minimal step:** Open the Applied At drop-down list for a success metric and apply the audience to the metric from which you want segmented reporting data.
* **Success check:** Select the audience from the Audience drop-down list in the report of the activity. The success metrics starting from the one to which the audience is applied show data segmented by that audience.

+++

<!-- ai-section-version: 1 | source-hash: d862c55f -->
