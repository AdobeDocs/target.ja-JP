---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** The Personalization Insights reports (Automated Segments and Important Attributes) give users of Automated Personalization (AP) and Auto-Target (AT) activities more information on how the Target personalization models personalize visitor traffic.

**Intents:**

* Identify the two Personalization Insights reports and what each one shows.
* Check whether an AP or AT activity is supported by the Personalization Insights reports.
* Interpret the attributes represented in the Personalization Insights reports.
* Find the naming convention of the attributes passed to Target.
* Find how long data for AP and AT models persists.

**Glossary:**

* Personalization Insights reports *(product-specific)*: two specialized reports available to users of AP and AT activities, the Automated Segments report and the Important Attributes report. Their goal is to provide more information on how the Target personalization models behind AP and AT activities personalize visitor traffic.
* Automated Segments *(product-specific)*: report that shows how different automated segments defined by the Target personalization models responded to the offers/experiences in the activity.
* Important Attributes *(product-specific)*: report that shows the top attributes that influenced the model and their relative importance.
* Attributes automatically collected by Target *(product-specific)*: one of the two types of attributes represented in the Personalization Insights reports that are used in AP or Auto Target models. Target uses a base data set to build its personalization algorithms in AP and AT activities.
* Attributes passed to Target *(product-specific)*: the other type of attributes represented in the Personalization Insights reports. Target provides many ways to pass in additional data to enrich the base data set used to build its personalization algorithms in AP and AT activities.

**Guardrails:**

* The Personalization Insights reports are available only for AP and AT activities that are configured as follows: Target reporting > Conversion; Analytics reporting > Conversion; or Analytics reporting > Use an Analytics metric > Maximize Visit Conversion Rate.
* Activities where the optimization goal was changed to conversion from revenue after the activity was already live are not supported.
* The Personalization Insights reports are available only if the Primary Goal is selected from the Report Metric drop-down list.
* The Personalization Insights reports are supported in the default environment only.
* The Personalization Insights reports are generated only for activities that are in the Live status and have been activated and receiving traffic for at least 15 days.
* The Personalization Insights reports reflect only a sub-segment of all the traffic served by the AP or AT activity: all traffic that used the personalization model. They do not consider control traffic or traffic that is served by the overall winner model.
* Although the attributes automatically collected by Target are considered, an individual activity's models might not use all of these attributes in the final model.

**Prerequisites and permissions:**

* AP and AT activities are available as part of the Target Premium solution. They are not included with Target Standard without a Target Premium license.

**Terminology:**

* Canonical name: Automated Personalization — Acronym: AP
* Canonical name: Auto-Target — Acronym: AT — variant: "Auto Target"
* Canonical name: Personalization Insights reports
* Synonyms: "Page Parameters" = "mbox parameters"
* Naming convention in the Personalization Insights reports for the attributes passed to Target (data type: naming convention):
  * Profile Attributes, including profile scripts, Profile Update API, and in-page profile attributes: `Custom - Profile - [parameter name]`
  * Page Parameters: `Custom - Mbox Parameter - [parameter name]`
  * Customer Attributes: `Custom - Customer Attributes - [parameter name]`
  * Shared Audiences (Adobe Audience Manager or Adobe Analytics): `Custom - Experience Cloud Segment - [segment name]`
  * Shared Audiences (Adobe Experience Platform/Real-time CDP): `Custom - Adobe Experience Platform Segment - [segment name]`
  * Shared Attributes (Adobe Experience Platform/Real-time CDP), currently in Beta: `Custom - Adobe Experience Platform Attribute - [attribute name]`
  * In-Activity Reporting Audiences/Segments: `Custom - Reporting Segment - [segment name]`

**FAQ:**

* How long does data for Automated Personalization (AP) and Auto-Target models persist? AP and AT models are trained on the last 45 days of user behavior (user profiles, impression events, and conversion events) for the activity. They retain user behavior, training records, and model decision data for 90 days to produce Insights reports, and after 90 days training records and model decisions are discarded. They also retain aggregated experience/offer-level impression and conversion data for reporting purposes for two years; this data is aggregate-level data only and does not contain any individual-level profile data.
* Which reports are available for AP and AT activities? The Automated Segments report and the Important Attributes report are available.
* For how long must an activity be live before the Personalization Insights reports are generated? The reports are generated only for activities that are in the Live status and have been activated and receiving traffic for at least 15 days.

**Related pages:**

* AP and AT activities are available as part of this solution: Target Premium solution (c-intro/intro.md)
* The Personalization Insights reports are supported in this environment only: default environment (administrating-target/hosts.md)
* Basis for the Target personalization models: Random Forest algorithm (c-activities/t-automated-personalization/algo-random-forest.md)
* For data types, example attributes, and their Personalization Insights naming convention for the attributes automatically collected by Target: Data Collection for Target's Personalization Algorithms (c-activities/t-automated-personalization/ap-data.md)
* For the attributes passed to Target: Uploading Data for the Target Personalization Algorithms (c-activities/t-automated-personalization/uploading-data-for-the-target-personalization-algorithms.md)

**Personas:**

* **marketer:** Can use the Personalization Insights reports only for AP and AT activities that are configured with Target reporting > Conversion, Analytics reporting > Conversion, or Analytics reporting > Use an Analytics metric > Maximize Visit Conversion Rate. The page states that the reports are available only if the Primary Goal is selected from the Report Metric drop-down list. Where: "Guardrails".

**Onboarding:**

* **Level:** Intermediate
* **First minimal step:** Make sure that Primary Goal is selected from the Report Metric drop-down list, because the Personalization Insights reports are available only if it is selected.

+++

<!-- ai-section-version: 1 | source-hash: 33114885 -->
