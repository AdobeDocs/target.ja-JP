---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** The Important Attributes report shows the top attributes that influenced the personalization model of an Automated Personalization (AP) or Auto-Target (AT) activity and their relative importance, and the page explains how to access and interpret it.

**Intents:**

* Access the Important Attributes report for an AP or AT activity.
* Choose among the available date ranges of 15 days, 30 days, and 60 days.
* Interpret the bar graph and the Model Attribute Ranking chart.
* Understand what the importance score of an attribute means.
* Download the report in CSV format to see the full list of the top 100 attributes.
* Exclude attributes from being used by the models by using the Models API.

**Glossary:**

* **Important Attributes report** *(product-specific)*: one of the two Personalization Insights reports available to users of AP and AT activities. It shows the top attributes that influenced the model and their relative importance.
* **Personalization Insights reports** *(product-specific)*: the two reports available to users of AP and AT activities, of which the Important Attributes report is one.
* **Bar graph** *(product-specific)*: the multi-colored bar graph at the top of the screen that visualizes the relative importance scores. Each color maps to the dot beside the respective attribute in the table.
* **Model Attribute Ranking chart** *(product-specific)*: the chart that includes the top 10 attributes that were most important to how the Target personalization model decided what content to show each visitor.
* **Importance score** *(product-specific)*: a percentage score assigned to each of the top 100 attributes used by the model. It shows how important a specific attribute was to the personalization models in this activity, relative to the top 100 attributes.
* **Models API** *(product-specific)*: also called the Blocklist API. It lets users view and manage the list of attributes (also called features) used in machine learning models for AP and AT activities.

**Guardrails:**

* The report is not available until at least 15 days after you have activated the activity.
* The available date ranges are 15 days, 30 days, and 60 days.
* The report in the UI includes only the top 10 attributes. The CSV download includes the full list of the top 100 attributes.
* The importance scores across the top 100 attributes add up to 100%.
* An attribute that is not in the report did not necessarily fail to influence the activity: it only means that the attribute did not make the list of the top 100 attributes.

**Terminology:**

* Canonical name: Important Attributes report.
* Canonical name: Automated Personalization — Acronym: AP.
* Canonical name: Auto-Target — Acronym: AT.
* Synonyms: "Models API" = "Blocklist API"; "attributes" = "features" (in the context of the attributes used in machine learning models).

**FAQ:**

* **What is the attribute importance score in the Important Attributes report?** It shows which variables the algorithm considered most important when it determined how to split all the visitors into the segments that it identified. A percentage score is assigned to each of the top 100 attributes used by the model.
* **Can I remove an attribute that I do not want the model to use for training?** Yes. Use the Models API (also called the Blocklist API) to add those attributes to the blocklist.
* **Why is an attribute that I am looking for not in the report?** It does not mean that the attribute did not influence the activity. It only means that the attribute did not make the list of the top 100 attributes.
* **How many attributes does the report show?** The report in the UI includes only the top 10. The CSV download includes the full list of the top 100 attributes.
* **When is the report available?** Not until at least 15 days after you have activated the activity.

**Related pages:**

* Requirements that an activity must meet to display the report: Considerations (c-reports/c-personalization-insights-reports/personalization-insights-reports.md)
* Steps to access the reports: Access the reports (c-reports/c-personalization-insights-reports/personalization-insights-reports.md)
* Questions that apply to both Personalization Insights reports: Frequently asked questions (c-reports/c-personalization-insights-reports/personalization-insights-reports.md)
* Adding attributes that the Target personalization models can use: Uploading Data for the Target Personalization Algorithms (c-activities/t-automated-personalization/uploading-data-for-the-target-personalization-algorithms.md)

**Personas:**

* **marketer:** Can access the Important Attributes report for an Automated Personalization (AP) or Auto-Target (AT) activity, choose a date range of 15 days, 30 days, or 60 days, and read the bar graph and the Model Attribute Ranking chart. Can download the report in CSV format to get the full list of the top 100 attributes, while the UI shows only the top 10. Can use the Models API, also called the Blocklist API, to add attributes to the blocklist so the models do not use them. The page states that the report is not available until at least 15 days after you have activated the activity. Where: "Access the report".

**Onboarding:**

* **Level:** Intermediate
* **First minimal step:** Follow the steps in Access the reports and select the Important Attributes icon for your AP or AT activity.
* **Success check:** The report shows a multi-colored bar graph and a Model Attribute Ranking chart with the top 10 attributes, each with an importance score.
* **Previous:** To check the requirements that an activity must meet to display the report: Considerations (c-reports/c-personalization-insights-reports/personalization-insights-reports.md)
* **Next:** To add attributes that the Target personalization models can use: Uploading Data for the Target Personalization Algorithms (c-activities/t-automated-personalization/uploading-data-for-the-target-personalization-algorithms.md)

+++

<!-- ai-section-version: 1 | source-hash: f2238b1d -->
