---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** The page explains how to select multiple metrics to display in an Adobe Target report and how to work with them in the Table View and the Graph View.

**Intents:**

* Select multiple metrics to view in an Adobe Target report.
* Move metrics between the Hidden Metrics list and the Shown Metrics list of the Report Metric drop-down list.
* Reorder or remove the metrics in the Shown Metrics list.
* Expand a metric column in the Table View to display its Lift and Confidence.
* Select the individual metrics to display in the Graph View.

**Glossary:**

* **Report Metric** *(product-specific)*: The drop-down list of a report from which the metrics to display are selected. It displays the Shown Metrics and Hidden Metrics lists.
* **Shown Metrics** *(product-specific)*: The list of metrics displayed in the report. Metrics are moved to it from the Hidden Metrics list, and the order of the list is reflected in the Table View and the Graph View.
* **Hidden Metrics** *(product-specific)*: The list of metrics from which you move the desired metrics to the Shown Metrics list.
* **Table View** *(product-specific)*: A view of the report in which a metric column can be expanded to display Lift and Confidence.
* **Graph View** *(product-specific)*: A view of the report in which you select the individual metrics to display from a drop-down list.

**Guardrails:**

* You cannot add more than 20 metrics to a report for an activity that uses Analytics for Target (A4T) (hard limit). For activities that do not use A4T, you can add to reports as many metrics as you have in your activity.
* You cannot use the Download option to download reports to CSV if you have selected multiple metrics. You must select a single metric to enable the Download option.
* You cannot view multiple metrics for activities created before the July 2015 Target release (July 30, 2015).
* In the Table View, you can expand only one metric (column) at a time.

**Applicability:**

* Applies: the ability to view multiple metrics is available for A/B Test, Auto-Allocate, Auto-Target, and Experience Targeting (XT) activities only.

**Terminology:**

* Canonical name: Experience Targeting — Acronym: XT
* Canonical name: Analytics for Target — Acronym: A4T

**FAQ:**

* **Which activities support viewing multiple metrics in a report?** A/B Test, Auto-Allocate, Auto-Target, and Experience Targeting (XT) activities only.
* **How many metrics can I add to a report?** For an activity that uses Analytics for Target (A4T), you cannot add more than 20 metrics. For activities that do not use A4T, you can add as many metrics as you have in your activity.
* **How do I choose which metrics are displayed?** Move the metrics from the Hidden Metrics list to the Shown Metrics list of the Report Metric drop-down list, then select Save.
* **Can I change the order of the metrics?** Yes. Drag and drop the metrics in the Shown Metrics list into the desired order. The selected order is reflected in the Table View and the Graph View.
* **Why is the Download option not available?** You cannot use the Download option to download reports to CSV if you have selected multiple metrics. You must select a single metric to enable it.

**Related pages:**

* Activity types for which multiple metrics are available: A/B Test (c-activities/t-test-ab/test-ab.md)
* Activity types for which multiple metrics are available: Auto-Allocate (c-activities/automated-traffic-allocation/automated-traffic-allocation.md)
* Activity types for which multiple metrics are available: Auto-Target (c-activities/auto-target/auto-target-to-optimize.md)
* Activity types for which multiple metrics are available: Experience Targeting (c-activities/t-experience-target/experience-target.md)
* Activities that use A4T, which have a limit on the number of metrics in a report: Analytics for Target (c-integrating-target-with-mac/a4t/a4t.md)
* Downloading reports to CSV, which requires a single metric: Download option (c-reports/c-report-settings/downloading-data-in-csv-file.md)

**Personas:**

* **marketer:** Can select multiple metrics to view in an Adobe Target report by moving them from the Hidden Metrics list to the Shown Metrics list of the Report Metric drop-down list. Can reorder them by drag and drop, and select Save. In the Table View, can expand one metric column to display its Lift and Confidence. In the Graph View, can select the individual metrics to display from the drop-down list. The page states that you cannot add more than 20 metrics to a report for an activity that uses Analytics for Target (A4T). Where: "Select the metrics".

**Onboarding:**

* **Level:** Beginner
* **First minimal step:** Select Activities, select the desired activity from the list, then select the Reports tab to display its report.
* **Success check:** After you save the selection, the report displays the selected metrics in both the Table View and the Graph View, in the order of the Shown Metrics list.
* **Next:** Downloading reports to CSV, which requires a single metric: Download option (c-reports/c-report-settings/downloading-data-in-csv-file.md)

+++

<!-- ai-section-version: 1 | source-hash: 21c2c49f -->
