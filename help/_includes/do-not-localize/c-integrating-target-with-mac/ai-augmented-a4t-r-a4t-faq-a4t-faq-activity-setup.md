---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** This FAQ answers frequently asked questions about activity setup and using Analytics as the reporting source for Target (A4T).

**Intents:**

* Find where to see the list of activity types that support Analytics as the reporting source (A4T).
* Check whether the same activity name can be used for two activities from separate workspaces when using A4T reporting.
* Understand why Advanced Settings cannot be accessed while configuring Goal Metrics for an A4T activity.
* Understand why no data appears after creating an activity.
* Enable the Reporting Source drop-down list when creating or editing an activity.
* Understand whether a visitor can move between targeted and control experiences in an Auto-Target activity that uses A4T.

**Glossary:**

* **A4T**: using Analytics as the reporting source for Target. *(product-specific)*
* **Classification file**: a file that Target sends to Analytics when an activity is created. Analytics does not show the data in the reports until the classification file has been updated. *(product-specific)*

**Guardrails:**

* Do not use the same activity name for two activities from separate workspaces that are using A4T reporting. This is supported when using Target as the reporting source, but not when using Analytics for Target as the reporting source.
* For activities using Analytics as the reporting source (A4T), the goal metric uses the "Increment Count & Keep User in Activity" and "On Every Impression" settings. These settings are not configurable.
* You cannot use an Analytics metric with a segment applied as the optimizing goal in an Auto-Allocate activity.

**Terminology:**

* Canonical name: Analytics as the reporting source for Target
* Acronym: A4T (Analytics as the reporting source for Target)
* Variants: "Analytics for Target"

**FAQ:**

* **Why cannot I access Advanced Settings while configuring my Goal Metrics?** For activities using Analytics as the reporting source (A4T), the goal metric uses the "Increment Count & Keep User in Activity" and "On Every Impression" settings, which are not configurable.
* **I just created an activity. Why do not I see any data coming in?** When an activity is created, Target sends a classification file to Analytics. Analytics does not show the data in the reports until the classification file has been updated, which can take 24 to 72 hours. If you do not see your data after 72 hours, contact Client Care. If you know when you launch an activity, you can create it a few days beforehand: the classifications are sent when the activity is saved, so data appears in the reports upon launch. It takes 45-90 minutes for data to be processed in Analytics.
* **Why cannot I select Analytics as my reporting source when I create an activity?** In Target, click Administration and, in the Experience Cloud solution used for reporting drop-down list, click Select per Activity. The Reporting Source drop-down list is then enabled in the Goal & Settings screen for creating and editing activities. To always use Analytics as the reporting source, select Adobe Analytics from the drop-down list in Administration.
* **Can a visitor switch between targeted and controlled experiences in different visits in an Auto-Target activity that uses A4T?** This assumes the visitorId does not change for a visitor between visits. If the traffic-allocation percentage is adjusted mid-activity, a visitor could move between targeted and control experiences. If the percentages are not adjusted mid-activity, a visitor who initially sees the control is always sent to control, and a visitor sent to targeted experiences is always sent to targeted experiences. In the targeted "bucket" of traffic, the visitor can be sent to a different experience from visit to visit if the machine-learning models determine that a different experience is relevant for the new visit. In the control "bucket" of traffic, a visitor always sees the same experience because experience assignment is based on a deterministic pseudo-random hash of the visitor's visitorId.
* **Can I use a binomial Analytics metric with a segment applied as the optimizing goal in an Auto-Allocate activity?** No. As a workaround, you can define a Custom Event that achieves the same objective and use that as the optimizing goal metric.

**Related pages:**

* For the full list of activity types that support Analytics as the reporting source (A4T): Adobe Analytics as the Reporting Source for Adobe Target (A4T) (c-integrating-target-with-mac/a4t/a4t.md)
* For workspaces, mentioned in the question about using the same activity name for two activities: workspaces (administrating-target/c-user-management/property-channel/property-channel.md)
* For more information about accessing Advanced Settings while configuring goal metrics: Metric definitions - A4T FAQ (c-integrating-target-with-mac/a4t/r-a4t-faq/a4t-faq-metric-definition.md)

**Personas:**

* **marketer:** Can create an activity a few days beforehand when the launch date is known, so the classifications are sent when the activity is saved and data appears in the reports upon launch. The page states that the classification file update can take 24 to 72 hours, that data processing in Analytics takes 45-90 minutes, and that Client Care is the contact if no data appears after 72 hours. Where: "I just created an activity. Why do not I see any data coming in?".
* **admin:** Can select Administration in Target and, in the Experience Cloud solution used for reporting drop-down list, select Select per Activity. This enables the Reporting Source drop-down list in the Goal & Settings screen for creating and editing activities. Can select Adobe Analytics in that list in Administration to always use Analytics as the reporting source. Where: "Why cannot I select Analytics as my reporting source when I create an activity?".

**Onboarding:**

* **Level:** Intermediate
* **First minimal step:** To select Analytics as the reporting source when you create an activity, select Administration in Target and, in the Experience Cloud solution used for reporting drop-down list, select Select per Activity.
* **Success check:** The Reporting Source drop-down list is enabled in the Goal & Settings screen for creating and editing activities.
* **Next:** See the full list of supported activity types for A4T: Adobe Analytics as the Reporting Source for Adobe Target (A4T) (c-integrating-target-with-mac/a4t/a4t.md); Learn why Advanced Settings cannot be accessed while configuring goal metrics: Metric definitions - A4T FAQ (c-integrating-target-with-mac/a4t/r-a4t-faq/a4t-faq-metric-definition.md)

+++

<!-- ai-section-version: 1 | source-hash: f027943f -->
