---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** This page explains how to send offline and custom data to the Automated Personalization (AP) and Auto-Target personalization algorithms in Adobe Target, and lists the best practices to follow.

**Intents:**

* Understand why offline data is valuable when building personalization models in Automated Personalization (AP) and Auto-Target activities.
* Identify the sources of data that the Target algorithms use, in addition to the methods to get data into Target.
* Apply the best practices when uploading data for the Target personalization algorithms.
* Find where to review the data that Target automatically collects.

**Glossary:**

* **Offline data:** data such as CRM information or customer churn propensity scores, which can be incredibly valuable when you build personalization models in Automated Personalization (AP) and Auto-Target activities.
* **Experience Cloud shared audiences:** audiences (Adobe Analytics, Audience Manager) that are also used in the Target algorithms, together with in-activity reporting audiences.

**Terminology:**

* Canonical name: Automated Personalization
* Acronym: AP (Automated Personalization)

**FAQ:**

* **What kind of offline data can I use in Automated Personalization and Auto-Target activities?** Offline data, such as CRM information or customer churn propensity scores, can be incredibly valuable when you build personalization models.
* **Which audiences are used in the Target algorithms in addition to the methods to get data into Target?** Experience Cloud shared audiences (Adobe Analytics, Audience Manager) and in-activity reporting audiences are also used in the Target algorithms.
* **Does more data improve the models?** The more high-quality data that is available to the Target personalization algorithms, the better the quality of the resulting models in your Automated Personalization and Auto-Target activities.
* **What happens if I concatenate multiple variables in the same attribute or variable?** The Target personalization algorithms treat each string as a unique value, which reduces the value of the information for personalization.

**Best practices:**

* Limit the use of multiple profile scripts or attributes that serve the same purpose.
* Do not pass a unique ID, such as a session ID, if it is not needed.
* Review what data Target automatically collects so that you do not send duplicate information. For example, Target uses IP addresses to determine the ZIP codes of visitors, so it is not necessary to pass this information as a separate variable.
* Do not pass multiple values in the same attribute or variable.
* Use a memorable and meaningful naming convention to make your Personalization Insights Reports more understandable.

**Related pages:**

* To review the data automatically collected and used by the Automated Personalization and Auto-Target personalization algorithms, or to avoid sending duplicate information: Automated Personalization Data Collection (c-activities/t-automated-personalization/ap-data.md)
* To make reports more understandable through a naming convention: Personalization Insights Reports (c-reports/c-personalization-insights-reports/personalization-insights-reports.md)

**Personas:**

* **developer:** Can apply the best practices of limiting the use of multiple profile scripts or attributes that serve the same purpose, and of not passing a unique ID, such as a session ID, if it is not needed. Where: "Best practices".
* **marketer:** Can apply the best practice of using a memorable and meaningful naming convention to make Personalization Insights Reports more understandable. Where: "Best practices".

**Onboarding:**

* **Level:** Intermediate, Experienced
* **First minimal step:** Review what data Target automatically collects so that you do not send duplicate information.
* **Next:** To review the data automatically collected by the personalization algorithms: Automated Personalization Data Collection (c-activities/t-automated-personalization/ap-data.md); To make reports more understandable through a naming convention: Personalization Insights Reports (c-reports/c-personalization-insights-reports/personalization-insights-reports.md)

+++

<!-- ai-section-version: 1 | source-hash: b7ba230f -->
