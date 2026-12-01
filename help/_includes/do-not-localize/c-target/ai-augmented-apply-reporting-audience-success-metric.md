---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** In Adobe Target, the Applied At drop-down list lets you apply a reporting audience to a success metric so you can view reporting numbers after the metric has been reached and for subsequent actions.

**Intents:**

* Apply an audience to a success metric with the Applied At drop-down list.
* Choose a success metric that qualifies the user for the reporting audience.
* Drill down on visitors who reached a certain step in an activity or who reached conversion.
* Understand which success metrics show data segmented by the audience.
* View the segmentation in an activity's report by selecting an audience in the Audience drop-down list.

**Glossary:**

* **Applied At** *(product-specific)*: drop-down list that lets you apply an audience to a success metric.
* **Primary Goal** *(product-specific)*: the last metric in the order of the metrics in the activity definition.
* **Campaign Entry** *(product-specific)*: option of the Applied At drop-down list, shown with Conversion when no success metrics are defined.
* **Conversion** *(product-specific)*: option of the Applied At drop-down list, shown with Campaign Entry when no success metrics are defined.

**Guardrails:**

* Success metrics are available only if you have configured them for your activity.
* Only success metrics starting from the one to which the audience is applied show reporting data segmented by the audience.
* Success metrics preceding the one to which the audience is applied are not segmented by the audience and show all visitor data.
* The metrics are considered based on their order in the activity definition, with the Primary Goal being the last.

**Applicability:**

* Applies: all activities (the Applied At drop-down list lets you apply an audience to a success metric).

**Terminology:**

* Canonical name: Applied At (drop-down list used to apply a reporting audience to a success metric).
* Do not confuse: the Applied At drop-down list (applies an audience to a success metric) and the Audience drop-down list in the activity's report (selects the audience to view the segmentation).

**FAQ:**

* **How do I apply an audience to a success metric?** Use the Applied At drop-down list, which is available for all activities.
* **Which options does the Applied At drop-down list provide?** It potentially provides three categories: any visitors to the activity, only visitors who reach a certain step in the activity, and only visitors who reach conversion.
* **What do I see in the Applied At drop-down list if I have not defined success metrics?** You see only two options: Campaign Entry and Conversion.
* **How do I view the segmentation in reporting?** Select the desired audience from the Audience drop-down list in the activity's report.
* **Which success metrics are segmented by the audience?** Only the success metrics starting from the one to which the audience is applied.

**Examples:**

* An activity for all visitors entering from the home page and reaching the conversion page, where you also want to drill down on visitors who added more than $50 into the cart before converting.
* An activity with Success Metric1, Success Metric2, Success Metric3, and the Primary Goal, with reporting Audience1 set on "Entry" and reporting Audience2 set on Success Metric2: Audience1 is applied to Visitors, Success Metric1, Success Metric2, Success Metric3, and Primary Goal; Audience2 is not applied to Visitors and Success Metric1, and is applied to Success Metric2, Success Metric3, and Primary Goal.

**Related pages:**

* Success metrics are available only if you have configured them for your activity: Success metrics (c-activities/r-success-metrics/success-metrics.md)

**Personas:**

* **marketer:** Can use the Applied At drop-down list, for all activities, to apply an audience to a success metric so you can view reporting numbers after the metric has been reached and for subsequent actions. The list potentially provides three categories: any visitors to the activity, only visitors who reach a certain step in the activity, and only visitors who reach conversion. The page states that if you have not defined success metrics, you see only two options: Campaign Entry and Conversion. Where: "Apply a reporting audience to a success metric".

**Onboarding:**

* **Level:** Intermediate
* **First minimal step:** Select the desired audience from the Audience drop-down list in the activity's report to view the segmentation.
* **Previous:** Success metrics are available only if you have configured them for your activity: Success metrics (c-activities/r-success-metrics/success-metrics.md)

+++

<!-- ai-section-version: 1 | source-hash: ece9c347 -->
