---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** This page explains how to select multiple metrics to view in an Adobe Target report, and which activities and limits apply.

**Intents:**

* Select multiple metrics to display in a report by using the Report Metric drop-down list.
* Move metrics between the Hidden Metrics and Shown Metrics lists.
* Rearrange or remove metrics in the Shown Metrics list.
* Expand a metric column in the Table View to display Lift and Confidence.
* Select individual metrics to display in the Graph View.

**Glossary:**

* **Report Metric** drop-down list: the list that displays the Shown Metrics and Hidden Metrics lists. *(product-specific)*
* **Shown Metrics:** the list that holds the metrics displayed in the report; metrics are moved to it from the Hidden Metrics list. *(product-specific)*
* **Hidden Metrics:** the list from which metrics are moved to the Shown Metrics list. *(product-specific)*

**Guardrails:**

* You cannot add more than 20 metrics to a report for an activity that uses Analytics for Target (A4T) (hard limit). For activities that do not use A4T, you can add as many metrics as you have in your activity.
* You cannot use the Download option to download reports to CSV if you have selected multiple metrics. You must select a single metric only to enable the Download option.
* There must be at least one metric in the Shown Metrics list.
* You can expand only one metric/column at a time in the Table View to display Lift and Confidence.

**Applicability:**

* Applies: viewing multiple metrics is available for A/B Test, Auto-Allocate, Auto-Target, and Experience Targeting (XT) activities only.
* Does not apply: activities created before the July 2015 Target release (July 30, 2015) cannot display multiple metrics.
* Applies: you can select multiple metrics from both the Table View and Graph View modes of the report.

**Terminology:**

* Acronym: A4T (Analytics for Target)
* Acronym: XT (Experience Targeting)

**FAQ:**

* Which activities can display multiple metrics in a report? A/B Test, Auto-Allocate, Auto-Target, and Experience Targeting (XT) activities only, and not activities created before the July 2015 Target release (July 30, 2015).
* How many metrics can I add to a report? You cannot add more than 20 metrics for an activity that uses Analytics for Target (A4T); for activities that do not use A4T, you can add as many metrics as you have in your activity.
* Can I use the Download option to download a report to CSV with multiple metrics selected? No. You must select a single metric only to enable the Download option.
* Can I select multiple metrics in both the Table View and the Graph View? Yes, you can select multiple metrics from both modes of the report.
* How many metrics must be in the Shown Metrics list? There must be at least one metric in the Shown Metrics list.

**Related pages:**

* Activities for which viewing multiple metrics is available: A/B Test (c-activities/t-test-ab/test-ab.md)
* Activities for which viewing multiple metrics is available: Auto-Allocate (c-activities/automated-traffic-allocation/automated-traffic-allocation.md)
* Activities for which viewing multiple metrics is available: Auto-Target (c-activities/auto-target/auto-target-to-optimize.md)
* Activities for which viewing multiple metrics is available: Experience Targeting (c-activities/t-experience-target/experience-target.md)
* Activities that use A4T, which have a 20-metric limit per report: Analytics for Target (c-integrating-target-with-mac/a4t/a4t.md)
* Downloading reports to CSV, which is not possible with multiple metrics selected: Download option (c-reports/c-report-settings/downloading-data-in-csv-file.md)

**Personas:**

* **marketer:** Can select multiple metrics to display in a report for A/B Test, Auto-Allocate, Auto-Target and Experience Targeting (XT) activities only (not for activities created before the July 2015 Target release, July 30, 2015), by using the Report Metric drop-down list. Metrics move from the Hidden Metrics list to the Shown Metrics list, either with Select or by drag and drop. Can rearrange or remove metrics in the Shown Metrics list, and expand one metric column in the Table View to display Lift and Confidence. The page states that you cannot add more than 20 metrics to a report for an activity that uses Analytics for Target (A4T). Where: "View multiple metrics in a report".

**Onboarding:**

* **Level:** Beginner
* **First minimal step:** Select Activities, select the desired activity from the list, then select the Reports tab to display a report.
* **Success check:** After you rearrange the metrics in the Shown Metrics list, the selected order is reflected in the Table View and Graph View.

+++

<!-- ai-section-version: 1 | source-hash: 890be0ef -->
