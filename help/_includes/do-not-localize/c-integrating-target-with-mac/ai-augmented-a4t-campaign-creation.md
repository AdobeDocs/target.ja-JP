---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** This page explains how to configure an activity in Adobe Target that uses Adobe Analytics as the reporting source (A4T).

**Intents:**

* Create an activity in Adobe Target that uses Adobe Analytics as the reporting source.
* Select a report suite and specify the tracking server for the activity.
* Specify the activity goal by choosing a success metric.
* Send a custom Target-based metric to Analytics.
* Find out where Analytics segments are available for reporting on the activity.

**Glossary:**

* **Report suite:** defines where the collected data is available. *(product-specific)*
* **Activity goal:** the conversion activity that signals a successful activity.
* **Target Conversion:** the metric in which a custom Target-based metric appears in the metrics selector in Analytics. It is sent to Analytics automatically from the Target server and is empty if you choose to use Analytics metrics. *(product-specific)*

**Guardrails:**

* An activity name cannot include the "%" character if Analytics is used as the reporting source.
* Do not use the same activity name for two activities from separate workspaces that are using A4T reporting.
* Virtual report suites are not included in the report suite list.
* Only report suites that are provisioned to connect to Target are available for selection.
* You cannot select a segment for reporting while creating the activity, because all segments available in Analytics can be applied when viewing a report.
* You are required to select a success metric to use as a goal for each activity.

**Prerequisites and permissions:**

* Before you set up an activity that uses Analytics as the reporting source, establish the goal for the activity.

**Terminology:**

* Canonical name: activity that uses Analytics as the reporting source
* Acronym: A4T (Adobe Analytics as the reporting source)
* Variants: Adobe Analytics, Analytics; Adobe Target, Target

**FAQ:**

* **Can I select a segment for reporting while creating the activity?** No. All segments available in Analytics can be applied when viewing a report, and Analytics segments are available in the Target Activities report.
* **Do I need to select a goal for the activity?** Yes. You are required to select a success metric to use as a goal for each activity.
* **Can I use another metric than the goal when evaluating test results?** Yes. Setting a goal does not mean you cannot use another metric when evaluating test results. The goal is a reminder of the one thing you want to improve with the activity.
* **What happens to a visitor after they reach the goal?** The visitor remains in the activity. The visitor continues to see activity content but is not counted as a new activity entry.
* **Which metrics can I choose as the goal?** You can choose any Analytics metric available in the Analytics metric selector.
* **Which report suites can I choose?** Any report suite that is available to you in Analytics, except virtual report suites, and only those provisioned to connect to Target.

**Troubleshooting:**

* **You get an error that no report suites are available, but your account is properly set up.** Check your Analytics company. If your Adobe Experience Cloud account is tied to more than one Analytics company, log out of Target, and log in to Analytics under the right company. Then return to Target, and the report suites load.
* **You do not see the report suite that you expect.** First try logging out and logging back in to the Adobe Experience Cloud to try again. If one or more report suites are still missing from the list, contact Customer Care.

**Examples:**

* Goal of an activity: improving revenue per visitor (RPV) or increasing clicks on your shopping cart.
* Custom Target-based metric sent to Analytics: monitoring clicking a page, which is not usually tracked by Analytics.

**Best practices:**

* It is best practice never to run a test without having a goal to improve in some specific way.

**Related pages:**

* For an Auto-Allocate or Auto-Target activity: A4T support for Auto-Allocate and Auto-Target activities (c-integrating-target-with-mac/a4t/a4t-at-aa.md)
* For specifying the tracking server: Using an Analytics Tracking Server (c-integrating-target-with-mac/a4t/analytics-tracking-server.md)
* For the workspaces whose activities must not share an activity name when using A4T reporting: workspaces (administrating-target/c-user-management/property-channel/property-channel.md)

**Personas:**

* **marketer:** Can create an activity that uses Analytics as the reporting source by selecting Create Activity, choosing Adobe Analytics in Settings and specifying the company. Can select a report suite, specify the tracking server and specify the activity goal by selecting a success metric. Any Analytics metric available in the Analytics metric selector can be the goal. The page states that an activity name cannot include the "%" character if Analytics is used as the reporting source. Where: "Create the activity".

**Onboarding:**

* **Level:** Intermediate
* **First minimal step:** Select Create Activity.
* **Next:** To specify the tracking server for the activity: Using an Analytics Tracking Server (c-integrating-target-with-mac/a4t/analytics-tracking-server.md); To create an Auto-Allocate or Auto-Target activity: A4T support for Auto-Allocate and Auto-Target activities (c-integrating-target-with-mac/a4t/a4t-at-aa.md)

+++

<!-- ai-section-version: 1 | source-hash: f8000208 -->
