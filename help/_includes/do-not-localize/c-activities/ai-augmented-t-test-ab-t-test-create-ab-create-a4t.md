---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** This page explains how to configure an Adobe Target activity to use Adobe Analytics as the reporting source (Analytics for Target, A4T), what to prepare before you start, and how to choose the goal of the activity.

**Intents:**

* Configure an activity so that Analytics is its reporting source (A4T).
* Know what to establish before you create the activity.
* Select Analytics as the reporting source on the Goals & Settings page of the activity.
* Set the goal of the activity.

**Glossary:**

* **Analytics for Target (A4T)** *(product-specific)*: measures the results of an Adobe Target activity with the data and metrics of Adobe Analytics.
* **Goal**: the conversion activity that signals a successful activity.

**Guardrails:**

* Each activity requires a success metric as its goal.
* Any metric that is available in the Analytics metric selector can be used as the goal.
* Additional metrics can be selected in Analytics at any time, but you must still specify the one metric that this test is expected to affect.
* When Analytics is the reporting source, the activity does not offer an option to set up audiences for reporting. Analytics segments are available in the Target Activities report instead.

**Prerequisites and permissions:**

* The Adobe Analytics option is available when your Adobe Experience Cloud account is linked to both Analytics and Target, even if the integration between Target and Analytics has not been set up for your account.
* Before you create the activity, establish its goal, then choose the final success metric that measures this goal.

**Terminology:**

* Canonical name: Analytics for Target
* Acronym: A4T (Analytics for Target)
* Acronym: RPV (revenue per visitor)
* Synonyms: "Adobe Analytics" = "Analytics"; "Adobe Target" = "Target"

**FAQ:**

* **Do I need to specify a tracking server when I use at.js version 0.9.1 or later?** If you use at.js version 0.9.1 or later, you do not need to specify a tracking server when you create an activity that uses Adobe Analytics as the reporting source. The at.js library automatically sends the tracking server values to Target, and the Tracking Server field on the Goals & Settings page can remain empty.
* **Where do I select Analytics as the reporting source?** The reporting source is selected on the Goals & Settings page of the activity, where you choose an Analytics company and the report suite that receives the Target activity data, and you verify the tracking server.
* **Can I evaluate the test results with metrics other than the goal?** Yes. Setting a goal does not prevent you from using other metrics to evaluate the test results. The goal identifies the one thing that you want to improve with the test.
* **What happens to a visitor who completes the goal?** After a visitor completes your goal, that visitor is no longer included in the activity. If the visitor reenters the activity after completing it, that visitor is counted as a new visitor.

**Examples:**

* Examples of a goal for an activity: improving revenue per visitor (RPV) or increasing clicks to your shopping cart.

**Best practices:**

* It is best practice never to run a test without a goal to improve in a specific way.

**Related pages:**

* For detailed information about setting up Analytics as the data source for Target: Adobe Analytics as the Reporting Source for Adobe Target (c-integrating-target-with-mac/a4t/a4t.md)
* For the steps, the report suite requirements, and the tracking server details of selecting the reporting source: Reporting Source (c-activities/t-test-ab/t-test-create-ab/ab-goals-and-settings.md)

**Personas:**

* **marketer:** Can select Analytics as the reporting source on the Goals & Settings page of the activity, choose an Analytics company and the report suite that receives the Target activity data, and verify the tracking server. The page states that if you use at.js version 0.9.1 or later, you do not need to specify a tracking server, and the Tracking Server field can remain empty. The page also states that when Analytics is the reporting source, the activity does not offer an option to set up audiences for reporting, and Analytics segments are available in the Target Activities report instead. Where: "Select Analytics as the reporting source".

**Onboarding:**

* **Level:** Intermediate
* **First minimal step:** Establish the goal of the activity before you create it, then choose the final success metric that measures this goal.
* **Next:** You need the steps, report suite requirements and tracking server details: Reporting Source (c-activities/t-test-ab/t-test-create-ab/ab-goals-and-settings.md); You need detailed information about setting up Analytics as the data source for Target: Adobe Analytics as the Reporting Source for Adobe Target (c-integrating-target-with-mac/a4t/a4t.md)

+++

<!-- ai-section-version: 1 | source-hash: a92618a1 -->
