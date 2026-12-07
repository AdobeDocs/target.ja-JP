---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** This FAQ answers questions about activity setup, the reporting source and the goal metrics when Analytics is used as the reporting source for Target (A4T).

**Intents:**

* Find where to see the activity types that support Analytics as the reporting source (A4T).
* Understand what to do about activity names across workspaces when A4T reporting is used.
* Find out that the goal metric Advanced Settings are not configurable for A4T activities.
* Fix the case where Analytics cannot be selected as the reporting source when an activity is created.
* Understand why no data comes in for an activity that was just created, and how long it takes.
* Understand how visitors are assigned to targeted and control experiences in an Auto-Target activity that uses A4T.
* Find out which Analytics metrics cannot be used as the optimizing goal in an Auto-Allocate activity.

**Glossary:**

* **A4T (Analytics for Target)** *(product-specific)*: Using Adobe Analytics as the reporting source for Adobe Target.
* **Experience Cloud solution used for reporting**: The Administration drop-down list in the Reporting Settings options. Its Select per Activity option enables the Reporting Source drop-down list in the Goal & Settings screen, and its Adobe Analytics option always uses Analytics as the reporting source.
* **Classification file** *(product-specific)*: A file that Target sends to Analytics when an activity is created. Analytics does not show the data in reports until the classification file has been updated.

**Guardrails:**

* Do not use the same activity name for two activities from separate workspaces that are using A4T reporting. Using the same activity name for two activities is not supported when Analytics for Target is the reporting source. It is supported when Target is the reporting source.
* For activities that use Analytics as the reporting source (A4T), the Increment Count & Keep User in Activity and On Every Impression settings of the goal metric are not configurable.
* An Analytics metric with a segment applied cannot be used as the optimizing goal in an Auto-Allocate activity. As a workaround, define a Custom Event that achieves the same objective and use it as the optimizing goal metric.

**Terminology:**

* **Canonical names:** Analytics for Target (A4T); Adobe Analytics as the Reporting Source for Adobe Target (A4T); Auto-Target; Auto-Allocate.
* **Acronym:** A4T = Analytics for Target.

**FAQ:**

* **Where is the list of activity types that support Analytics as the reporting source (A4T)?** See "Supported Activity Types" in Adobe Analytics as the Reporting Source for Adobe Target (A4T).
* **Can two activities from separate workspaces use the same activity name with A4T reporting?** No. Do not use the same activity name for two activities from separate workspaces that are using A4T reporting. It is not supported when Analytics for Target is the reporting source.
* **Can the goal metric Advanced Settings be changed for an A4T activity?** No. The goal metric uses the Increment Count & Keep User in Activity and On Every Impression settings, and they are not configurable.
* **What can be done when Analytics cannot be selected as the reporting source when an activity is created?** The Reporting Settings options can be changed in Administration. In the Experience Cloud solution used for reporting drop-down list, select Select per Activity to enable the Reporting Source drop-down list in the Goal & Settings screen. To always use Analytics, select Adobe Analytics in Administration.
* **Why is no data coming in for an activity that was just created?** Target sends a classification file to Analytics when an activity is created, and reports do not show the data until the classification file has been updated, which can take 24 to 72 hours. If the data still does not appear after 72 hours, contact Client Care.
* **Can a visitor switch between targeted and control experiences in an Auto-Target activity that uses A4T?** Only if the traffic-allocation percentage is adjusted mid-activity, assuming that the visitorId does not change between visits. Otherwise a visitor in the control bucket always sees the same experience, and a visitor in the targeted bucket is always sent to targeted experiences.

**Examples:**

* When the launch date of an activity is known, the activity can be created a few days beforehand, and the classifications are sent when the activity is saved, so data appears in the reports upon launch. It takes 45 to 90 minutes for data to be processed in Analytics.

**Related pages:**

* Full list of activity types that support Analytics as the reporting source: Adobe Analytics as the Reporting Source for Adobe Target (A4T) (c-integrating-target-with-mac/a4t/a4t.md)
* Separate workspaces for activities that use A4T reporting: workspaces (administrating-target/c-user-management/property-channel/property-channel.md)
* Goal metric settings that are not accessible: Metric definitions - A4T FAQ (c-integrating-target-with-mac/a4t/r-a4t-faq/a4t-faq-metric-definition.md)

**Personas:**

* **marketer:** Can find the activity types that support Analytics as the reporting source (A4T) under "Supported Activity Types". Can create an activity a few days before its launch date so that data appears in the reports upon launch. The page states that the goal metric Advanced Settings Increment Count & Keep User in Activity and On Every Impression are not configurable for A4T activities. Where: "Reporting source and data".
* **admin:** Can change the Reporting Settings options in Administration. Can select Select per Activity in the Experience Cloud solution used for reporting drop-down list to enable the Reporting Source drop-down list in the Goal & Settings screen. Can select Adobe Analytics in that list to always use Analytics as the reporting source. The page states: do not use the same activity name for two activities from separate workspaces that are using A4T reporting. Where: "Reporting source and data".

**Onboarding:**

* **Level:** Intermediate
* **First minimal step:** In Administration, select Select per Activity in the Experience Cloud solution used for reporting drop-down list.
* **Success check:** The Reporting Source drop-down list is enabled in the Goal & Settings screen, and data appears in the reports after the classification file has been updated, which can take 24 to 72 hours.
* **Next:** For goal metric settings that are not accessible: Metric definitions - A4T FAQ (c-integrating-target-with-mac/a4t/r-a4t-faq/a4t-faq-metric-definition.md); To see the full list of supported activity types: Adobe Analytics as the Reporting Source for Adobe Target (A4T) (c-integrating-target-with-mac/a4t/a4t.md)

+++

<!-- ai-section-version: 1 | source-hash: bc8f0674 -->
