---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** This FAQ answers frequently asked questions about metric definitions and about using Adobe Analytics as the reporting source for Adobe Target (A4T).

**Intents:**

* Find how long activity membership lasts after a visitor's last interaction with the activity.
* Understand why the Advanced Settings options are not available for goal metrics in A4T activities.
* Understand what calculated metrics are and how they replace the `SiteCatlayst:Event` mbox.
* Find out whether A4T attributes conversions to multiple campaigns.

**Terminology:**

* Acronym: A4T (Adobe Analytics as the reporting source for Adobe Target)

**FAQ:**

* **What is the expiration for activity membership?** The default expiration for the activity is 90 days after a visitor's last interaction with the activity. ClientCare can adjust this setting if needed. The setting is global for all activities, so it should not be adjusted for one case.
* **Why can I not access the Advanced Settings options while configuring my goal metrics?** The Advanced Settings options are not available for activities that use Analytics as the reporting source (A4T). For activities using A4T, the goal metric always uses the "Increment Count & Keep User in Activity" and "On Every Impression" settings, and these settings are not configurable.
* **How do I access the Advanced Settings options?** In a non-A4T activity, click the vertical ellipses > Advanced Settings. In a non-A4T activity, the Advanced Settings options let you manage how you measure success.
* **What are calculated metrics and how do they replace the `SiteCatlayst:Event` mbox?** Calculated metrics let you create custom metrics that are derived from segments or mathematical calculations. Where you might have used the `SiteCatlayst:Event` mbox with `evar27=shoes` and the event `purchase`, you now create a segment where `evar27=shoes` and then create a calculated metric where the event is `purchase` with the segment applied. You can create these metrics at any time, even after the activity is underway, and use them on any report in Analytics.
* **Does A4T attribute conversions to multiple campaigns?** Yes, using the "Full Allocation" setting.

**Related pages:**

* To manage how you measure success in a non-A4T activity (adding dependencies, choosing whether to keep the user in the activity or remove them, counting the metric once per entrant or on every impression): Advanced Settings options (c-activities/r-success-metrics/success-metrics.md)

**Personas:**

* **marketer:** Can create a segment where `evar27=shoes` and then a calculated metric where the event is `purchase` with the segment applied, instead of using the `SiteCatlayst:Event` mbox. These metrics can be created at any time, even after the activity is underway, and used on any report in Analytics. Can see that A4T attributes conversions to multiple campaigns, using the "Full Allocation" setting. The page states that for activities using A4T, the goal metric always uses the "Increment Count & Keep User in Activity" and "On Every Impression" settings, which are not configurable. Where: "FAQ".

**Onboarding:**

* **Level:** Intermediate
* **First minimal step:** To replace a former `SiteCatlayst:Event` mbox use (for example `evar27=shoes` and the event `purchase`), create a segment, then create a calculated metric where the event is `purchase` with the segment applied.

+++

<!-- ai-section-version: 1 | source-hash: 2eede7f2 -->
