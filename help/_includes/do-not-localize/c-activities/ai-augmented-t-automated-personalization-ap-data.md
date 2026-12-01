---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** This page lists the default and custom data that Adobe Target collects and uses to build the personalization algorithms of Automated Personalization (AP) and Auto-Target (AT) activities, with the attribute names, system names and sample values.

**Intents:**

* Find which data Target collects by default for Automated Personalization and Auto-Target activities.
* Find which custom data you can provide to build the personalization models of Automated Personalization and Auto-Target activities.
* Identify the system prefix of a data category and its display name in Insights reports.
* Look up the description, sample values and system name of an environmental, geographical, session, device or mobile attribute.
* Find that features can be blocked from Target machine-learning algorithms and where to learn more (Models API (Blocklisting) Overview in the Adobe Target Developer Guide).

**Glossary:**

* **Training records** *(product-specific)*: the visitor data that the personalization algorithms learn on. When a visitor enters an Automated Personalization or Auto-Target activity, a snapshot of information is passed to a set of training records.
* **Default attribute categories** *(product-specific)*: the data that Automated Personalization and Auto-Target activities collect by default, without any configuration of Target or other Adobe solutions. The system prefixes are ENV (Environment parameters), GEO (Geography), MOB (Mobile device), SEG (Target reporting segments) and SES (Session behavior).
* **Custom attribute categories** *(product-specific)*: the customer-provided data that Automated Personalization and Auto-Target activities collect. This data is collected only if you provide it. The system prefixes are BOX (Page parameters), PRO (Target profile), CRS (Customer attributes), URL (URL parameters), REF (Referring URL), AAM (Adobe Experience Cloud shared audiences) and UPS (Adobe Experience Platform Real-time CDP audiences).
* **System prefix:** the column of the tables that gives the prefix of each data category (for example ENV or BOX). The tables also give the display name of each category in Insights reports.
* **Mbox parameters** *(product-specific)*: custom page parameters passed in the call to Target (data category Page parameters, system prefix BOX).

**Guardrails:**

* Geo - Latitude and Geo - Longitude values are rounded to 3 decimal places (approximately 100-meters accuracy).
* Negative values of Visitor Profile - Time in Visit Before Enter Activity should be considered as 0 (zero).

**Terminology:**

* Canonical names: Automated Personalization activities, Auto-Target activities.
* Acronym: AP (Automated Personalization)
* Acronym: AT (Auto-Target)

**FAQ:**

* **Which data do Automated Personalization and Auto-Target activities collect by default?** They collect Environment parameters (ENV), Geography (GEO), Mobile device (MOB), Target reporting segments (SEG) and Session behavior (SES), without any configuration of Target or other Adobe solutions.
* **Which data do Automated Personalization and Auto-Target activities collect only if I provide it?** The custom attribute categories: Page parameters (BOX), Target profile (PRO), Customer attributes (CRS), URL parameters (URL), Referring URL (REF), Adobe Experience Cloud shared audiences (AAM) and Adobe Experience Platform Real-time CDP audiences (UPS).
* **Can I augment the input data set?** Yes, you can augment the input data set at any time.
* **Can features be blocked from Target machine-learning algorithms?** Yes. Features can be blocked, preventing them from being used in any Automated Personalization or Auto-Target model or activity.
* **When is the snapshot of information taken?** When a visitor enters an Automated Personalization or Auto-Target activity, a snapshot of information is passed to a set of training records.

**Related pages:**

* To learn more about the Target personalization algorithms: Random Forest Algorithm (c-activities/t-automated-personalization/algo-random-forest.md)
* To see the naming convention used to indicate these attributes in reports: Personalization Insights Reports (c-reports/c-personalization-insights-reports/personalization-insights-reports.md)
* To learn how to upload additional data: Uploading data for the Target personalization algorithms (c-activities/t-automated-personalization/uploading-data-for-the-target-personalization-algorithms.md)

**Personas:**

* **marketer:** Can check which data Automated Personalization and Auto-Target activities collect by default and which custom data they collect only if provided, using the system prefixes ENV, GEO, MOB, SEG, SES, BOX, PRO, CRS, URL, REF, AAM and UPS. Can augment the input data set at any time. Where: "FAQ".
* **developer:** Can look up the system names of environmental attributes, such as ENV_DayOfWeek with sample values 0 to 6 (0 is Sunday), ENV_UserHour with sample values 0 to 23 (0 is midnight) and ENV_Browser. Where: "Environmental data".

**Onboarding:**

* **Level:** Intermediate, Experienced
* **First minimal step:** Review the table of default attribute categories to see the data collected without any configuration of Target or other Adobe solutions.
* **Next:** Learn more about how to upload additional data to augment the input data set: Uploading data for the Target personalization algorithms (c-activities/t-automated-personalization/uploading-data-for-the-target-personalization-algorithms.md); Learn more about the Target personalization algorithms: Random Forest Algorithm (c-activities/t-automated-personalization/algo-random-forest.md)

+++

<!-- ai-section-version: 1 | source-hash: e46c6958 -->
