---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** The Important Attributes report, one of the two Personalization Insights reports for Automated Personalization (AP) and Auto-Target (AT) activities, shows the top attributes that influenced the personalization model and their relative importance.

**Intents:**

* Access the Important Attributes report of an Automated Personalization or Auto-Target activity.
* Select a date range for the Important Attributes report.
* Interpret the bar graph and the Model Attribute Ranking chart.
* Download the Important Attributes report in CSV format.
* Exclude attributes from the models of Automated Personalization or Auto-Target activities with the Models API.
* Use Personalization Insights to discover new audiences to target, test hypotheses about which visitors respond to which experiences, identify underperforming content, understand which attributes were most critical to how the model learned, or identify additional data points to pass into Target.

**Glossary:**

* **Important Attributes report:** One of the two Personalization Insights reports, together with Automated Segments. It shows the top attributes that influenced the model and their relative importance. *(product-specific)*
* **Personalization Insights:** The set of reports made of Automated Segments and Important Attributes, available for Automated Personalization and Auto-Target activities. *(product-specific)*
* **Attribute:** Information about a visitor or his or her specific visit used by the personalization algorithms to learn how to personalize traffic, for example browser type, location, or time of day of visit.
* **Bar graph:** The multi-colored bar graph at the top of the report that visualizes the relative importance scores. Each color maps to the dot beside the respective attribute in the table.
* **Model Attribute Ranking chart:** The part of the report that lists the attributes that were most important to how Target's personalization model decided what content to show each visitor. *(product-specific)*
* **Importance score:** The percentage score assigned to each of the top 100 attributes used by the model. It shows, relative to the top 100 attributes, how important a specific attribute was to Target's personalization models in the activity. The importance scores across the top 100 attributes add to 100%. *(product-specific)*
* **Models API:** Also called the Blocklist API. It lets users view and manage the list of attributes (also called features) used in machine learning models for Automated Personalization and Auto-Target activities. *(product-specific)*
* **MAGIX:** Model Agnostic Globally Interpretable Explanations, the Adobe patent-pending technique used to create Personalization Insights. *(product-specific)*

**Guardrails:**

* Personalization Insights reports are available only for AP and AT activities that use a conversion optimization goal. Activities where the optimization goal was changed to conversion from revenue after the activity was already live are also not supported.
* Personalization Insights reports are available only if the Primary Goal is selected from the Report Metric drop-down list.
* Personalization Insights reports are supported in the default environment only.
* Personalization Insights reports are generated only for activities that are in the Live status and have been activated and receiving traffic for at least 15 days.
* Unlike the Summary report (performance reporting), Personalization Insights, including Important Attributes, is available only for fixed date ranges, not custom date ranges.
* The UI report includes the top 10 attributes only. The CSV download includes the full list of the top 100 attributes. An attribute that is not on the report did not make the list for the top 100 attributes; that does not mean that the attribute did not influence the activity.

**Prerequisites and permissions:**

* AP and AT activities are available as part of the Target Premium solution. They are not included with Target Standard without a Target Premium license.

**Terminology:**

* Canonical name: Important Attributes report
* Acronym: AP (Automated Personalization)
* Acronym: AT (Auto-Target)
* Acronym: MAGIX (Model Agnostic Globally Interpretable Explanations)
* Synonyms: "Models API" = "Blocklist API"; "attributes" = "features" (in the Models API context)

**FAQ:**

* **What is an attribute?** An attribute is information about a visitor or his or her specific visit used by the personalization algorithms to learn how to personalize traffic.
* **Can I see Personalization Insights for a custom date range?** No. Personalization Insights reporting (both Automated Segments and Important Attributes) is available only for fixed date ranges.
* **Is the information in the Automated Segments and Important Attributes reports the same as in the CSV download?** No. The UI report contains select information and the CSV download contains additional details. The Important Attributes report includes the top 100 visitor attributes and their relative importance, while the UI only includes the top 10 visitor attributes.
* **How is Personalization Insights created?** Personalization Insights is created using an Adobe patent-pending technique called MAGIX (Model Agnostic Globally Interpretable Explanations).
* **Are Personalization Insights available for revenue-based modeling goals/primary goal?** At this time, Personalization Insights is available only for conversion optimization goal activities.
* **I see one or more attributes that I do not want the model to use for training. Can I remove those attributes from the training model?** If you want to exclude one or more attributes from being used by the models for AP or AT activities, you can use the Models API to add those attributes to the "blocklist."

**Troubleshooting:**

* **Personalization Insights reports are not available yet for my activity.** One documented cause is that the activity has not had sufficient traffic during the specified time frame. After 15 days have passed, assuming there is sufficient personalized traffic in the activity to build the personalization models, the Automated Segments and Important Attributes reports will be available.
* **Why are some offers/experiences with a lower conversion rate receiving a larger amount of traffic compared to other offers/experiences for a certain automated segment?** Potential reasons are a small number of views for some or all of the offers/experiences for that automated segment; lower-volume activities in which certain offers or experiences do not have models built; lower-volume activities in which models were built sooner for some offers/experiences than others; targeting rules on a specific offer that limit which visitors can see which offers/experiences; and the absence of confidence intervals in the insight reporting, so that if conversion rates are close enough, the model might serve traffic so that it is higher in the point amount although the numbers are not "statistically different". Each individual is served based on his or her total profile, while the Insights reports generalize this behavior, so segments are not mutually exclusive and the same person can appear in multiple segments.
* **Adobe Experience Platform segment names do not display in the Important Attributes report for Automated Personalization (AP) and Auto-Target (AT) activities.** This is a known issue (TOP-3813) that is currently being investigated by the Target engineering team.

**Related pages:**

* To use the default environment, in which Personalization Insights reports are supported: default environment (administrating-target/hosts.md)
* To select an Automated Personalization activity from the Activities list: Automated Personalization (c-activities/t-automated-personalization/automated-personalization.md)
* To select an Auto-Target activity from the Activities list: Auto-Target (c-activities/auto-target/auto-target-to-optimize.md)
* To check what sufficient personalized traffic is for building the personalization models: sufficient personalized traffic (c-activities/auto-target/auto-target-to-optimize.md)
* To view the report that displays after clicking Reports for an Automated Personalization activity: Automated Personalization Summary (c-reports/personalization-reports/reports-ap.md)
* To view the report that displays after clicking Reports for an Auto-Target activity: Auto-Target Summary (c-reports/personalization-reports/auto-target-summary-report.md)
* To download the report in CSV format: download the report in CSV format (c-reports/c-report-settings/report-settings.md)
* To add more attributes that Target's personalization models can use: Uploading Data for Target's Personalization Algorithms (c-activities/t-automated-personalization/uploading-data-for-the-target-personalization-algorithms.md)
* To learn what attributes Target uses in its personalization models: Data Collection for Target's Personalization Algorithms (c-activities/t-automated-personalization/ap-data.md)

**Personas:**

* **marketer:** Can read the bar graph, which visualizes the relative importance scores and maps to the dot color beside each attribute in the table, and hover over a color to see the attribute it represents. Can use the Model Attribute Ranking chart, which includes the top 10 attributes that were most important to how Target's personalization model decided what content to show each visitor. The page states that the importance scores across the top 100 attributes add to 100%. Where: "Interpret the Important Attributes report".

**Onboarding:**

* **Level:** Intermediate
* **First minimal step:** Select Activities, then select the desired Automated Personalization or Auto-Target activity from the list.
* **Previous:** Select an Automated Personalization activity from the Activities list: Automated Personalization (c-activities/t-automated-personalization/automated-personalization.md); Select an Auto-Target activity from the Activities list: Auto-Target (c-activities/auto-target/auto-target-to-optimize.md)
* **Next:** Download the report in CSV format: download the report in CSV format (c-reports/c-report-settings/report-settings.md); Add more attributes that Target's personalization models can use: Uploading Data for Target's Personalization Algorithms (c-activities/t-automated-personalization/uploading-data-for-the-target-personalization-algorithms.md)

+++

<!-- ai-section-version: 1 | source-hash: 7ec6b98d -->
