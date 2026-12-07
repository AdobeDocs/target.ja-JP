---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** The page explains what the two Personalization Insights reports (Automated Segments and Important Attributes) show for Automated Personalization (AP) and Auto-Target (AT) activities, when they are available, how to access them, and how to interpret the attributes they display.

**Intents:**

* Understand what the Automated Segments report and the Important Attributes report show about how the Target personalization models personalize visitor traffic.
* Check whether the Personalization Insights reports are available for an AP or AT activity.
* Access the reports from the Reports tab of an activity, select a date range, and download the report in CSV format.
* Interpret the attributes automatically collected by Target and the attributes passed to Target that appear in the reports.
* Use the information in Personalization Insights, for example to discover new audiences to target or to identify underperforming content.

**Glossary:**

* **Personalization Insights** *(product-specific)*: Two specialized reports, Automated Segments and Important Attributes, that give more information on how the Target personalization models behind AP and AT activities personalize visitor traffic.
* **Automated Segments** *(product-specific)*: A report that shows how different automated segments defined by the Target personalization models responded to the offers and experiences in the activity.
* **Important Attributes** *(product-specific)*: A report that shows the top attributes that influenced the model and their relative importance.
* **Attribute**: Information about a visitor or their specific visit that the personalization algorithms use to learn how to personalize traffic, for example the browser type, the location, or the time of day of the visit.
* **Attributes automatically collected by Target**: A base data set that Target uses to build its personalization algorithms in AP and AT activities.
* **Attributes passed to Target**: Additional data passed in to enrich the base data set.
* **Shared Attributes (Adobe Experience Platform/Real-time CDP)**: Attributes created through Adobe Experience Platform/Real-time CDP and shared with Target via Destinations. The page states that this feature is currently in Beta.
* **In-Activity Reporting Audiences/Segments**: Audiences defined in your AP or AT activity during setup in "Goals & Metrics."
* **MAGIX (Model Agnostic Globally Interpretable Explanations)** *(product-specific)*: The Adobe patent-pending technique used to create Personalization Insights.
* **Random Forest algorithm**: The basis for the Target personalization models behind AP and AT activities.

**Guardrails:**

* The reports are generated only for activities in the Live status that have been activated and receiving traffic for at least 15 days.
* The reports are available only if Primary Goal is selected from the Report Metric drop-down list.
* The reports reflect only a sub-segment of the traffic served by the activity: the traffic that used the personalization model. They do not consider control traffic or traffic that is served by the overall winner model.
* Personalization Insights is available only for fixed date ranges, selected from the Preset Date Range drop-down list. You can choose the End Date and the Duration; the Start date changes automatically. These durations can be selected for any end date where there is enough data in the activity to satisfy the duration.
* The UI report includes the top 10 visitor attributes for Important Attributes. The CSV download includes the top 100 visitor attributes and their relative importance.
* AP and AT models are trained on the last 45 days of user behavior (user profiles, impression events, and conversion events) for the activity.
* AP and AT models retain user behavior, training records, and model decision data for 90 days to produce Insights reports. After 90 days, training records and model decisions are discarded.
* AP and AT models retain aggregated experience and offer-level impression and conversion data for reporting purposes for two years. This data is aggregate-level only and does not contain any individual-level profile data.

**Prerequisites and permissions:**

* AP and AT activities are available as part of the Target Premium solution. They are not included with Target Standard without a Target Premium license.

**Applicability:**

* Applies: AP and AT activities configured with Target reporting > Conversion.
* Applies: AP and AT activities configured with Analytics reporting > Conversion.
* Applies: AP and AT activities configured with Analytics reporting > Use an Analytics metric > Maximize Visit Conversion Rate.
* Does not apply: activities where the optimization goal was changed to conversion from revenue after the activity was already live (not supported).
* Applies: the default environment only.

**Terminology:**

* Canonical name: Personalization Insights reports — variants: "Insights" reports; the two reports are Automated Segments and Important Attributes.
* Canonical name: Automated Personalization — Acronym: AP.
* Canonical name: Auto-Target — Acronym: AT.
* Canonical name: Model Agnostic Globally Interpretable Explanations — Acronym: MAGIX.
* Synonyms: "Page Parameters" = "mbox parameters" (the page says Page Parameters are also called mbox parameters).
* Do not confuse: the Summary report (performance reporting) ≠ Personalization Insights (available only for fixed date ranges).
* Do not confuse: Automated Segments report (how automated segments responded to offers and experiences) ≠ Important Attributes report (top attributes that influenced the model and their relative importance).
* Do not confuse: Page Parameters (not stored in the visitor's profile for future use) ≠ Profile Attributes (information included in the Target user profile).

**FAQ:**

* **Why are the Personalization Insights reports not available yet for my activity?** Fewer than 15 days may have passed since activation, the activity may not have had sufficient traffic during the specified time frame, or the activity has a revenue optimization goal.
* **Is the information in the reports the same as in the CSV download?** No. The UI report contains select information and the CSV download contains additional details. The Automated Segments download includes additional automated segments beyond the top segments in the UI. The Important Attributes download includes the top 100 visitor attributes, while the UI includes only the top 10.
* **Can I see Personalization Insights for a custom date range?** No. Both reports are available only for fixed date ranges.
* **How is Personalization Insights created?** It is created using an Adobe patent-pending technique called MAGIX (Model Agnostic Globally Interpretable Explanations).
* **How can I use the information in Personalization Insights?** Discover new audiences to target, test your hypotheses of what type of visitors respond to which experiences, identify underperforming content, understand which attributes were most critical to how the model learned, and identify opportunities for additional data points to pass into Target.
* **How long does data for AP and AT models persist?** Models are trained on the last 45 days of user behavior. User behavior, training records, and model decision data are retained for 90 days to produce Insights reports, and aggregated experience and offer-level data is retained for two years.

**Troubleshooting:**

* Symptom: offers or experiences with a lower conversion rate receive more traffic for a certain automated segment. Documented causes: a small number of views for some or all of the offers or experiences for that segment; lower-volume activities in which certain offers or experiences do not have models built; lower-volume activities in which models were built sooner for some offers or experiences than others; targeting rules on a specific offer that limit which visitors can see which offers or experiences; there are no confidence intervals in the insight reporting; if conversion rates are close enough, the model might serve traffic so that it is higher in the point amount, but they are not statistically different numbers. The page also states that the reports generalize behavior, so segments are not mutually exclusive and the same person can appear in multiple segments.

**Related pages:**

* For the Automated Segments report details: Automated Segments report (c-reports/c-personalization-insights-reports/automated-segments-report.md)
* For the Important Attributes report details: Important Attributes report (c-reports/c-personalization-insights-reports/important-attributes-report.md)
* For the algorithm that is the basis for the personalization models: Random Forest algorithm (c-activities/t-automated-personalization/algo-random-forest.md)
* For the availability of AP and AT activities: Target Premium solution (c-intro/intro.md)
* For the environment supported by the reports: default environment (administrating-target/hosts.md)
* For selecting an Automated Personalization activity: Automated Personalization (c-activities/t-automated-personalization/automated-personalization.md)
* For selecting an Auto-Target activity: Auto-Target (c-activities/auto-target/auto-target-to-optimize.md)
* For filtering a long list of activities: Display a report (c-reports/reports.md)
* For the report that displays first when you select Reports on an Automated Personalization activity: Automated Personalization Summary (c-reports/personalization-reports/reports-ap.md)
* For the report that displays first when you select Reports on an Auto-Target activity: Auto-Target Summary (c-reports/personalization-reports/auto-target-summary-report.md)
* For downloading a report: download the report in CSV format (c-reports/c-report-settings/report-settings.md)
* For data types, example attributes, and their Personalization Insights naming convention: Data Collection for Target's Personalization Algorithms (c-activities/t-automated-personalization/ap-data.md)
* For attributes passed to Target: Uploading Data for the Target Personalization Algorithms (c-activities/t-automated-personalization/uploading-data-for-the-target-personalization-algorithms.md)
* For the traffic needed to build the personalization models: sufficient personalized traffic (c-activities/auto-target/auto-target-to-optimize.md)

**Personas:**

* **marketer:** Can access the Automated Segments and Important Attributes reports from the Reports tab and download them in CSV format. The page states that the reports are generated only for Live activities that have been receiving traffic for at least 15 days. Where: "Access the reports".

**Onboarding:**

* **Level:** Intermediate
* **First minimal step:** Select Activities, then select the Automated Personalization or Auto-Target activity from the list.
* **Success check:** After 15 days have passed, the reports are available from the Reports tab, assuming there is sufficient personalized traffic in the activity.
* **Next:** For the Automated Segments report details: Automated Segments report (c-reports/c-personalization-insights-reports/automated-segments-report.md); For the Important Attributes report details: Important Attributes report (c-reports/c-personalization-insights-reports/important-attributes-report.md)

+++

<!-- ai-section-version: 1 | source-hash: cb91e5d7 -->
