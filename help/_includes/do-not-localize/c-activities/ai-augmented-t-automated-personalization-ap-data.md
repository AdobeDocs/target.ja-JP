---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** This page lists the data that Target collects by default and the custom data you can provide to build the personalization models of Automated Personalization and Auto-Target activities, with attribute tables for device and mobile, environmental, geographical and session data.

**Intents:**

* Identify which data Target collects by default for Automated Personalization and Auto-Target activities.
* Identify which custom data you can provide to build the personalization models.
* Match a data category to its system prefix and to its display name in Insights reports.
* Look up an environmental, geographical, mobile device or session attribute by its attribute name or system name.
* Find out how to block features from Target machine-learning algorithms.

**Glossary:**

* **Training records** *(product-specific)*: the visitor data that the personalization algorithms learn on. When a visitor enters an Automated Personalization or Auto-Target activity, a snapshot of information is passed to a set of training records.
* **Default Target attribute categories** *(product-specific)*: the data collected by Automated Personalization and Auto-Target activities by default, without any configuration of Target or other Adobe solutions.
* **Custom Target attribute categories** *(product-specific)*: the customer-provided data collected by Automated Personalization and Auto-Target activities. This data is collected only if you provide it.
* **System prefix** *(product-specific)*: the prefix listed for each data category in the default and custom attribute category tables (for example ENV, GEO, MOB, SEG, SES, BOX, PRO, CRS, URL, REF, AAM, UPS).
* **Display name in Insights reports**: the naming convention used to indicate an attribute in Personalization Insights Reports.
* **System name**: the identifier of an attribute in the device and mobile, environmental, geographical and session tables (for example `ENV_Browser`).

**Terminology:**

* Canonical name: Automated Personalization — Acronym: AP
* Canonical name: Auto-Target — Acronym: AT
* Synonyms: "Page parameters" = "mbox parameters"
* Do not confuse: "Default Target attribute categories" ≠ "Custom Target attribute categories" (default data is collected without configuration; custom data is collected only if you provide it)

**FAQ:**

* **Which data does Target collect by default?** Environment parameters (ENV), Geography (GEO), Mobile device (MOB), Target reporting segments (SEG) and Session behavior (SES).
* **Which data is collected only if I provide it?** Page parameters (BOX), Target profile (PRO), Customer attributes (CRS), URL parameters (URL), Referring URL (REF), Adobe Experience Cloud shared audiences (AAM) and Adobe Experience Platform Real-time CDP audiences (UPS).
* **Can I add data to the input data set?** Yes. You can augment the input data set at any time.
* **Can I block a feature from the algorithms?** Yes. Features can be blocked from Target machine-learning algorithms, which prevents them from being used in any Automated Personalization or Auto-Target model or activity.
* **How should I treat a negative value for Time in Visit Before Enter Activity?** Negative values happen when the session start and the last update time are triggered by the same Target call, and they should be considered as 0 (zero).

**Examples:**

* Mobile - Device - Brand (system name `MOB_targeting.mobile.vendor`) has the sample value Apple.
* Geo - Latitude (system name `GEO_Latitude`) has the sample value 47.269, rounded to 3 decimal places (approximately 100-meters accuracy).

**Related pages:**

* To learn more about the Target personalization algorithms: Random Forest Algorithm (c-activities/t-automated-personalization/algo-random-forest.md)
* To see the naming convention used for these attributes in reports: Personalization Insights Reports (c-reports/c-personalization-insights-reports/personalization-insights-reports.md)
* To upload additional data to augment the input data set: Uploading data for the Target personalization algorithms (c-activities/t-automated-personalization/uploading-data-for-the-target-personalization-algorithms.md)

**Personas:**

* **marketer:** Can match each data category to its display name in Insights reports, for example Geo - [geo attribute] for the GEO category and Reporting Segment - [Segment Name] for the SEG category. Can augment the input data set at any time. Where: "Glossary".
* **developer:** Can provide custom data such as page parameters (BOX), custom profile attributes uploaded via API or page parameter and profile scripts (PRO), and Customer Attributes (CRS). Can look up attributes by system name, for example `ENV_Browser` or `GEO_Latitude`. Can block features from the machine-learning algorithms through the Models API. The page states that the Geo - Latitude and Geo - Longitude values are rounded to 3 decimal places (approximately 100-meters accuracy). Where: "FAQ".

**Onboarding:**

* **Level:** Intermediate, Experienced
* **First minimal step:** Review the table of default attribute categories to see the data that Target collects without any configuration.
* **Next:** To augment the input data set with additional data: Uploading data for the Target personalization algorithms (c-activities/t-automated-personalization/uploading-data-for-the-target-personalization-algorithms.md); To learn more about the Target personalization algorithms: Random Forest Algorithm (c-activities/t-automated-personalization/algo-random-forest.md)

+++

<!-- ai-section-version: 1 | source-hash: 63c37b84 -->
