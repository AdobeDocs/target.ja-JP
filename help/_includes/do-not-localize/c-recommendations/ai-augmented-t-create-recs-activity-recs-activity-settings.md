---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** This page describes the settings that identify a Recommendations activity in Adobe Target, control when and where it displays, and define how its results are reported.

**Intents:**

* Rename a Recommendations activity and know which characters are not allowed in its name.
* Set the priority of an activity assigned to the same location with the same audience.
* Set the start and end of an activity, and know which time zone the time picker uses.
* Choose the reporting source (Adobe Target, Adobe Analytics, or Adobe Customer Journey Analytics).
* Configure the goal metric, additional metrics, and audiences for reporting.
* Enter an objective and notes for the activity.

**Glossary:**

* **Name:** the descriptive name that helps identify the activity.
* **Objective:** an optional description of the goal of the activity.
* **Priority:** the level, set with a slider, used when multiple activities are assigned to the same location with the same audience. If two or more activities are assigned to the location, the activity with the highest priority displays.
* **Duration:** when the activity starts and ends. The activity can start when it is activated or at a specific date and time, and it can end when it is deactivated or at a specific date and time.
* **Reporting Source:** the solution that the data is collected from: Adobe Target, Adobe Analytics, or Adobe Customer Journey Analytics.
* **Goal Metric:** the success metric that determines whether the activity is successful.
* **Additional Metrics:** additional success metrics configured for the reports.
* **Audiences for Reporting:** audiences that can be used to filter the reports.
* **Other Metadata:** notes about the activity.

**Guardrails:**

* The following characters are not allowed in an activity name: `/`, `?`, `#`, `:`, `=`, `+`, `-`, and `@`.
* If the name of a Recommendations activity already exists for another activity in Recommendations Classic, the new activity is resynced with a new name. The new name is the original name with a timestamp appended, to make it unique. It displays in both Target Standard/Premium and Recommendations Classic.
* The time picker uses a 24-hour clock, with 00:00 being midnight. The time zone is the one configured in the browser. To use a different time zone, set the browser to that time zone and restart the browser.
* If a reporting solution is specified in the account settings, that solution is used and the Reporting Source setting is not visible.
* The reporting source cannot be changed after the activity goes live, to keep reports consistent.

**Terminology:**

* Canonical name: Recommendations activity settings

**FAQ:**

* **Which characters are not allowed in an activity name?** The characters `/`, `?`, `#`, `:`, `=`, `+`, `-`, and `@`.
* **What happens when the name of a Recommendations activity already exists in Recommendations Classic?** The new activity is resynced with a new name, which is the original name with a timestamp appended.
* **Which activity displays when several activities are assigned to the same location with the same audience?** The activity with the highest priority displays.
* **Which time zone does the time picker use?** The time zone configured in the browser. To use a different time zone, set the browser to that time zone and restart the browser.
* **Why is the Reporting Source setting not visible?** A reporting solution is specified in the account settings, so that solution is used.
* **Can the reporting source be changed after the activity goes live?** No. It cannot be changed after the activity goes live, to keep reports consistent.

**Related pages:**

* Reporting solution specified for the account: account settings (administrating-target/reporting.md)
* Differences between the reporting solutions and the advantages of each: Adobe Analytics as the reporting source for Target (c-integrating-target-with-mac/a4t/a4t.md)
* Selection of the Analytics report suite and the tracking server: Reporting Source (c-activities/t-test-ab/t-test-create-ab/ab-goals-and-settings.md)
* Integration between Adobe Customer Journey Analytics and Target: Target reporting in Adobe Customer Journey Analytics (c-integrating-target-with-mac/cja/target-reporting-in-cja.md)

**Personas:**

* **marketer:** Can rename a Recommendations activity through the More Actions icon and Rename, set its priority with a slider, and set when it starts and when it ends. Can choose the Reporting Source (Adobe Target, Adobe Analytics, or Adobe Customer Journey Analytics), configure Goal Metric, Additional Metrics and Audiences for Reporting, and enter an Objective and Other Metadata notes. The page states that the characters `/`, `?`, `#`, `:`, `=`, `+`, `-`, and `@` are not allowed in an activity name, and that the reporting source cannot be changed after the activity goes live. Where: "Recommendations activity settings".

**Onboarding:**

* **Level:** Intermediate
* **First minimal step:** Select the More Actions icon, then select Rename to give the activity a descriptive name.

+++

<!-- ai-section-version: 1 | source-hash: 3f07047d -->
