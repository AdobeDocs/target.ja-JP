---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** This page answers frequently asked questions about metric definitions when Adobe Analytics is used as the reporting source for Adobe Target (A4T).

**Intents:**

* Find the default expiration of the activity membership.
* Find out why the Advanced Settings options are not accessible for goal metrics in A4T activities.
* Find how calculated metrics are used in place of the `SiteCatalyst:Event` mbox.
* Find out whether A4T attributes conversions to multiple campaigns.

**Glossary:**

* **A4T:** Adobe Analytics used as the reporting source for Adobe Target. *(product-specific)*
* **Calculated metrics:** custom metrics that are derived from segments or mathematical calculations. They can be created at any time, even after the activity is underway, and then used on any report in Analytics.
* **`SiteCatalyst:Event` mbox:** an mbox that was used in the past, where `evar27=shoes` and the event is `purchase`. *(product-specific)*
* **Advanced Settings:** options that manage how success is measured in non-A4T activities.

**Guardrails:**

* The default expiration for the activity is 90 days after the last interaction of a visitor with the activity (default). The actions of a visitor are counted in the activity until then, even if the visitor does not see the activity again.
* Client Care can adjust the expiration setting if needed. The setting is global for all activities, however, so it should not be adjusted for one case.
* The Advanced Settings options are not available for activities that use Analytics as the reporting source (A4T).
* For activities that use A4T, the goal metric always uses the Increment Count & Keep User in Activity and On Every Impression settings. These settings are not configurable.

**Terminology:**

* Acronym: A4T (Adobe Analytics as the reporting source for Adobe Target)

**FAQ:**

* **How long does the activity membership last by default?** The default expiration for the activity is 90 days after the last interaction of a visitor with the activity.
* **Can the expiration of the activity membership be adjusted?** Yes, Client Care can adjust it if needed. The setting is global for all activities, so it should not be adjusted for one case.
* **Why are the Advanced Settings options not available for my goal metric?** The options are not available for activities that use Analytics as the reporting source (A4T). The goal metric always uses the Increment Count & Keep User in Activity and On Every Impression settings, which are not configurable.
* **Does A4T attribute conversions to multiple campaigns?** Yes, A4T attributes conversions to multiple campaigns when the "Full Allocation" setting is used.

**Examples:**

* Calculated metrics replacing the `SiteCatalyst:Event` mbox: in the past, the mbox was used where `evar27=shoes` and the event is `purchase`. Now, a segment is created where `evar27=shoes`, and then a calculated metric is created where the event is `purchase`, with the segment applied.

**Related pages:**

* Options of Advanced Settings that manage how success is measured in non-A4T activities: Advanced Settings options (c-activities/r-success-metrics/success-metrics.md)

**Personas:**

* **marketer:** Can create calculated metrics, which are custom metrics derived from segments or mathematical calculations. The page states that these metrics can be created at any time, even after the activity is underway, and then used on any report in Analytics. Where: "Calculated metrics and the SiteCatalyst:Event mbox".

**Onboarding:**

* **Level:** Intermediate
* **First minimal step:** Create a calculated metric derived from a segment or a mathematical calculation.
* **Next:** To see how the Advanced Settings options manage how success is measured in non-A4T activities: Advanced Settings options (c-activities/r-success-metrics/success-metrics.md)

+++

<!-- ai-section-version: 1 | source-hash: 70537853 -->
