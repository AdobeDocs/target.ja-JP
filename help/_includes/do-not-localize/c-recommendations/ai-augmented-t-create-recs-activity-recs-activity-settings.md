---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** The settings that describe and control a Recommendations activity in Adobe Target identify the activity, control when and where it displays, and define how its results are reported.

**Intents:**

* Rename a Recommendations activity and know which characters are not allowed in its name.
* Set the priority of a Recommendations activity.
* Set when a Recommendations activity starts and ends.
* Choose the reporting source, goal metric, additional metrics and audiences for reporting of a Recommendations activity.
* Enter an objective and notes for a Recommendations activity.

**Glossary:**

* Priority: the level, set with a slider, that is used when multiple activities are assigned to the same location with the same audience; if two or more activities are assigned to the location, the activity with the highest priority displays.
* Reporting Source: specifies the solution that the data is collected from: Adobe Target, Adobe Analytics, or Adobe Customer Journey Analytics.
* Goal Metric: selects the success metric that determines whether the activity is successful.
* Additional Metrics: configures additional success metrics for the reports.
* Audiences for Reporting: defines audiences that can be used to filter the reports.

**Guardrails:**

* The following characters are not allowed in an activity name: `/`, `?`, `#`, `:`, `=`, `+`, `-`, and `@`.
* The reporting source cannot be changed after the activity goes live, to keep reports consistent.
* The time picker uses a 24-hour clock, with 00:00 being midnight. The time zone is the one configured in the browser. To use a different time zone, set the browser to that time zone and restart the browser.

**Terminology:**

* Canonical name: Recommendations activity settings.
* Names used on the page: Target Standard/Premium, Recommendations Classic.

**FAQ:**

* Q: How do I rename a Recommendations activity? A: Click the More Actions icon, then click Rename to give the activity a descriptive name that helps identify it.
* Q: What happens if the name of a Recommendations activity already exists for another activity in Recommendations Classic? A: The new activity is resynced with a new name, which is the original name with a timestamp appended to make it unique. It displays in both Target Standard/Premium and Recommendations Classic.
* Q: Which activity displays when multiple activities are assigned to the same location with the same audience? A: The activity with the highest priority displays.
* Q: When can a Recommendations activity start and end? A: It can start when it is activated, or at a specific date and time. Likewise, it can end when it is deactivated, or at a specific date and time.
* Q: Why is the Reporting Source setting not visible? A: If a reporting solution is specified in the account settings, that solution is used and this setting is not visible.
* Q: Is the objective of an activity required? A: No, describing the goal of the activity in Objective is optional.

**Related pages:**

* Reporting solution specified in the account settings: account settings (administrating-target/reporting.md)
* Differences between the reporting solutions and the advantages of each, when Adobe Analytics is the reporting source: Adobe Analytics as the reporting source for Target (c-integrating-target-with-mac/a4t/a4t.md)
* Selection of the Analytics report suite and the tracking server: Reporting Source (c-activities/t-test-ab/t-test-create-ab/ab-goals-and-settings.md)
* More information about the integration between Adobe Customer Journey Analytics and Target: Target reporting in Adobe Customer Journey Analytics (c-integrating-target-with-mac/cja/target-reporting-in-cja.md)

**Personas:**

* **marketer:** Can set the duration of a Recommendations activity so that it starts when it is activated or at a specific date and time, and ends when it is deactivated or at a specific date and time. The page states that the time picker uses a 24-hour clock, with 00:00 being midnight, and that the time zone is the one configured in the browser. Where: "Duration".

**Onboarding:**

* **Level:** Intermediate
* **First minimal step:** Select the More Actions icon, then select Rename to give the activity a descriptive name that helps identify it.

+++

<!-- ai-section-version: 1 | source-hash: 2d1786be -->
