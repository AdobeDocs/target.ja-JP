---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** This page explains how to create an Adobe Target activity that uses Adobe Analytics as the reporting source (A4T), including how it differs from a regular activity.

**Intents:**

* Create an activity that uses Analytics as the reporting source.
* Choose the Adobe Analytics reporting source and company in the Settings step of the activity creation flow.
* Select a report suite and specify the tracking server.
* Specify the activity goal with any Analytics metric available in the Analytics metric selector.
* Understand how an A4T activity differs from a regular activity (activity names, goal, visitors after the goal, audiences for reporting).

**Glossary:**

* **A4T** *(product-specific)*: Adobe Analytics as the reporting source for an Adobe Target activity. An activity that uses it is referred to on the page as an A4T activity.
* **Activity goal:** The success metric of an activity, that is, the conversion activity that signals a successful activity. Each activity requires one.
* **Final success metric:** The metric to choose before setting up the activity. More metrics can be selected at any time in Analytics, but a particular metric that the test is expected to affect must still be specified.
* **Target Conversion metric** *(product-specific)*: A custom Target-based metric sent to Analytics automatically from the Target server. It appears as "Target Conversion" in the metrics selector in Analytics and is empty when Analytics metrics are used.
* **Report suite:** Defines where the collected data is available. Any report suite available in Analytics can be chosen.
* **Visitor after the goal:** The visitor remains in the activity after reaching the goal, continues to see the activity content, and is not counted as a new activity entry.

**Guardrails:**

* An activity name cannot include the "%" character if Analytics is used as the reporting source.
* The same activity name must not be used for two activities from separate workspaces that are using A4T reporting.
* A segment for reporting cannot be selected while the activity is created.
* When an activity is set up after Analytics is set as the reporting source, there is no option to set up audiences for reporting.
* Virtual report suites are not included in the report suite list.

**Terminology:**

* Canonical name: Adobe Analytics as the reporting source — Acronym: A4T — an activity that uses it is called an A4T activity
* Acronym: RPV — revenue per visitor (used on the page as an example of an activity goal)

**FAQ:**

* **Can a segment for reporting be selected when the activity is created?** No. All the segments available in Analytics can be applied when a report is viewed.
* **Can I set up audiences for reporting in an A4T activity?** No. There is no option to set up audiences for reporting, and Analytics segments are available in the Target Activities report.
* **Can an activity name include "%"?** Not if Analytics is used as the reporting source.
* **What happens to a visitor who reaches the goal?** The visitor remains in the activity and continues to see the activity content, but is not counted as a new activity entry.
* **Can a metric other than the goal be used to evaluate the results?** Yes. Setting a goal does not prevent the use of another metric when the test results are evaluated.
* **Which metrics can be chosen as the activity goal?** Any Analytics metric that is available in the Analytics metric selector.

**Troubleshooting:**

* **No report suites are available, although the account is properly set up.** Check the Analytics company. If the Adobe Experience Cloud account is tied to more than one Analytics company, log out of Target, and log in to Analytics under the right company. Then return to Target, and the report suites load.
* **The expected report suite is not listed.** Only report suites that are provisioned to connect to Target are available for selection. First log out and log back in to the Adobe Experience Cloud, then try again. If one or more report suites are still missing from the list, contact Customer Care.

**Best practices:**

* As a best practice, never run a test without a goal to improve in some specific way.

**Related pages:**

* Creating an Auto-Allocate or Auto-Target activity: A4T support for Auto-Allocate and Auto-Target activities (c-integrating-target-with-mac/a4t/a4t-at-aa.md)
* Specifying the tracking server: Use an Analytics tracking server (c-integrating-target-with-mac/a4t/analytics-tracking-server.md)
* Activity names across separate workspaces: workspaces (administrating-target/c-user-management/property-channel/property-channel.md)

**Personas:**

* **marketer:** Can create an activity that uses Adobe Analytics as the reporting source (A4T): choose Adobe Analytics and the company in the Settings step, select a report suite and specify the tracking server. The page also describes defining the experience and specifying the activity goal with any Analytics metric available in the Analytics metric selector. Where: "Create the activity".

**Onboarding:**

* **Level:** Intermediate
* **First minimal step:** Select Create Activity, select the activity type and, in the Settings step, choose Adobe Analytics and specify the company.
* **Next:** To create an Auto-Allocate or Auto-Target activity: A4T support for Auto-Allocate and Auto-Target activities (c-integrating-target-with-mac/a4t/a4t-at-aa.md); To specify the tracking server: Use an Analytics tracking server (c-integrating-target-with-mac/a4t/analytics-tracking-server.md)

+++

<!-- ai-section-version: 1 | source-hash: 05415712 -->
