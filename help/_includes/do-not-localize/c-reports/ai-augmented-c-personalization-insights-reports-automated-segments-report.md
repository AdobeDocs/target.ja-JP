---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** The Automated Segments report shows how the automated segments defined by Target's personalization models responded to the offers/experiences in an Automated Personalization (AP) or Auto-Target (AT) activity.

**Intents:**

* Access the Automated Segments report of an Automated Personalization or Auto-Target activity.
* Select a fixed date range (15 days, 30 days, or 60 days) for the report.
* Interpret the elements of the report: the left-hand side panel, the center graph, the pie charts, and the dual-axis bar chart.
* Download the report in CSV format for analysis in Excel and other tools.
* Discover new audiences to target, and identify underperforming content.
* Derive insight into what content worked for what kind of visitors.

**Glossary:**

* **Automated segment** *(product-specific)*: like an audience, but defined by Target's personalization models instead of by the marketer. Each automated segment is made up of specific values (or value ranges) of specific attributes.
* **Attribute**: information about a visitor or the specific visit of that visitor, used by the personalization algorithms to learn how to personalize traffic. For example, an attribute might be browser type, location, or time of day of visit.
* **Personalization Insights** *(product-specific)*: the two specialized reports available to users of Automated Personalization and Auto-Target activities, Automated Segments and Important Attributes.
* **Personalized visits** / **personalized traffic**: visits that include only traffic for which Target's personalization model selected the offer or experience. They exclude control traffic, traffic served by the overall winner model, and random traffic used to continue training the models.
* **Targeted traffic**: traffic included in the Summary/Performance report of AP/AT, which includes control versus "targeted" traffic. Targeted traffic includes personalized traffic, as well as traffic that was served using the overall winner model and some randomly served traffic used to continue to learn.
* **MAGIX** *(product-specific)*: Model Agnostic Globally Interpretable Explanations, an Adobe patent-pending technique used to create Personalization Insights.

**Guardrails:**

* The left-hand side panel lists up to 100 of the largest automated segments identified by Target's personalization models for this activity.
* Automated segments can overlap. Automated segments can be defined by one, two, three, or four attributes.
* Personalization Insights, including Automated Segments, is available only for fixed date ranges: 15 days, 30 days, and 60 days. You can select these durations for any end date (where there is enough data in the activity to satisfy the duration).

**Prerequisites and permissions:**

* AP and AT activities are available as part of the Target Premium solution. They are not included with Target Standard without a Target Premium license.

**Applicability:**

* Applies: AP and AT activities that use a conversion optimization goal.
* Does not apply: activities where the optimization goal was changed to conversion from revenue after the activity was already live.
* Applies: only if the Primary Goal is selected from the Report Metric drop-down list.
* Applies: the default environment only.
* Applies: only to activities that are in the Live status and have been activated and receiving traffic for at least 15 days.

**Terminology:**

* Canonical name: Automated Segments report (one of the two Personalization Insights reports, with the Important Attributes report).
* Acronym: AP (Automated Personalization)
* Acronym: AT (Auto-Target)
* Acronym: MAGIX (Model Agnostic Globally Interpretable Explanations)

**FAQ:**

* What decides the order of the automated segments? A score is computed for each segment, based on its size and how differently it performed to the content in your activity, so larger segments with larger differences in how they responded to the different content appear closer to the top of the segment list. The order of the attributes within a card is not based on any logic.
* Are the automated segments mutually exclusive? No, there is overlap between the automated segments.
* Is the information in the Automated Segments and Important Attributes reports the same as in the CSV download? No, the UI report contains select information and the CSV download contains additional details. The Automated Segment Insights report download includes additional Automated Segments beyond the top segments included in the UI, along with how those segments performed against your offers or experiences. The Important Attributes report includes the top 100 visitor attributes and their relative importance, while the UI only includes the top 10 visitor attributes.
* Can I see Personalization Insights for a custom date range? No, Personalization Insights reporting (both Automated Segments and Important Attributes) is available only for fixed date ranges: 15 days, 30 days, and 60 days.
* Is Personalization Insights available for revenue-based modeling goals/primary goal? At this time, Personalization Insights is available only for conversion optimization goal activities.
* How is Personalization Insights created? Personalization Insights is created using an Adobe patent-pending technique called MAGIX (Model Agnostic Globally Interpretable Explanations).

**Troubleshooting:**

* Personalization Insights reports are not available yet for my activity. Causes: 15 days have not passed since you activated the activity; your activity has not had sufficient traffic during the specified time frame (after 15 days have passed, assuming there is sufficient personalized traffic in your activity to build the personalization models, the reports are available); your activity has a revenue optimization goal.
* Why are only some of my offers / experiences showing up in the Automated Segments report? AP and AT activities build one model per offer (in the case of AP) and one model per experience (in the case of AT), and start serving personalized traffic and create Personalization Insights with as little as two models built. If you do not see all of your offers / experiences, it is likely you do not have models built for those specific offers/experiences. To check, look at the Summary report of the activity for a clock icon beside that offer / experience, which indicates that models are not built yet.
* Why are some offers / experiences with a lower conversion rate receiving a larger amount of traffic compared to other offers / experiences for a certain automated segment? Potential reasons: a small number of views for some or all of the offers / experiences for a certain automated segment; lower-volume activities where certain offers / experiences do not have models built, or where models built sooner for some offers / experiences than others; targeting rules on a specific offer that limit which visitors can see which offers / experiences.
* Why does the total visitor traffic data in the Automated Segments report not match my AP or AT Summary/Performance report? The Personalization Insights reports include only visitors who saw a piece of content selected by Target's personalization models (personalized traffic), while the summary performance report in AP/AT includes control versus targeted traffic.
* Why do all cards in a multi-card AP experience show the same conversion rate when using "Any Card Clicked"? In Automated Personalization, optimization and reporting are evaluated at the experience level, not at the individual card or component level. The Any Card Clicked success metric records one conversion when a visitor clicks at least one card in the experience, so all cards in that experience can display the same conversion counts and conversion rates in reports, including Automated Segments. This behavior is expected.

**Examples:**

* Automated Segment Example 1, an automated segment defined based on only one attribute: visitors included in this automated segment saw this AP activity on a weekday outside of typical working hours or on a weekend.
* Automated Segment Example 2, an automated segment defined based on two attributes: visitors included in this automated segment who saw this AP activity had fewer than three page views in their current visit and were geographically based within the Latitude 42.57 and 47.29 (approximately between New Hampshire/Oregon and Washington/Maine for a US-based company).

**Related pages:**

* To open an Automated Personalization activity from the list of activities: Automated Personalization (c-activities/t-automated-personalization/automated-personalization.md)
* To open an Auto-Target activity from the list of activities: Auto-Target (c-activities/auto-target/auto-target-to-optimize.md)
* For the report that displays first after clicking Reports on an Automated Personalization activity: Automated Personalization Summary (c-reports/personalization-reports/reports-ap.md)
* For the report that displays first after clicking Reports on an Auto-Target activity: Auto-Target Summary (c-reports/personalization-reports/auto-target-summary-report.md)
* To download the report in CSV format: download the report in CSV format (c-reports/c-report-settings/report-settings.md)
* For the environment in which Personalization Insights reports are supported: default environment (administrating-target/hosts.md)
* To learn more about Target's personalization models: Random Forest Algorithm (c-activities/t-automated-personalization/algo-random-forest.md)
* To learn more about the attributes Target's personalization models use to create the automated segments: Data Collection for Target's Personalization Algorithms (c-activities/t-automated-personalization/ap-data.md)

**Personas:**

* **marketer:** Can select the Automated Segments icon after selecting Activities, the activity, and Reports. Can select a fixed date range of 15 days, 30 days, or 60 days, and optionally download the report in CSV format. The page states that the report will not be available until at least 15 days after you activate the activity, assuming sufficient personalized traffic. Where: "Access the Automated Segments report".

**Onboarding:**

* **Level:** Intermediate
* **First minimal step:** Select Activities, then select the desired Automated Personalization or Auto-Target activity from the list.

+++

<!-- ai-section-version: 1 | source-hash: 7aeee276 -->
