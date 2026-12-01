---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** This page explains how to set the elements that appear in an Adobe Target report (metric, audience, date range, settings and view options) and how to save report configurations as Target presets.

**Intents:**

* Save, select, edit and delete a Target Preset for an activity's report.
* Change the metric, audience and date range displayed in a report.
* Choose the counting methodology, the control experience and the environment (host group) for a report.
* Download report data in a .csv format.
* Switch between Table View, Graph View, Automated Segments and Important Attributes views.
* Work with graphs of activities that have more than 16 experiences.

**Glossary:**

* **Target Preset** *(product-specific)*: a saved configuration of an individual activity's report (metrics, date ranges, audiences, advanced settings, and so forth).
* **Default/favorite preset** *(product-specific)*: a preset saved as the view that displays whenever you view that activity's report going forward.
* **Environment (host group)** *(product-specific)*: the setting selected in Settings to choose the host group used for the report.
* **Control** *(product-specific)*: the control experience selected in Settings to use when calculating and comparing lift.
* **Running Average** *(product-specific)*: the cumulative conversions (from the start of the reporting window to the date represented on the graph) divided by the cumulative visitors.
* **Last 7 Days, Last 15 Days, Last 30 Days** *(product-specific)*: pre-defined date ranges that are rolling ranges.

**Guardrails:**

* You can save up to ten different presets of an individual activity's report.
* A preset name can have up to 50 characters.
* Deleted presets cannot be recovered.
* Reset Report Data is a permanent action and cannot be undone. Current visitors remain in the activity.
* The start date of a report must be within the last two years.
* Offer group reports are limited to 99 days from the present day.
* Hourly reports are limited to 15 days.
* The lines for only 16 experiences can be shown at any given time in a graph.

**Prerequisites and permissions:**

* Reset Report Data is available only for those with Approver permissions.

**Applicability:**

* Applies to Revenue and Engagement metric types only: the Exclude Extreme Values toggle.
* Applies only when viewing reports in Table View: average lift, lift bounds and confidence interval. Does not apply to activities that use Analytics as the reporting source (A4T).
* Applies only to Automated Personalization (AP) and Auto-Target activities: the Automated Segments and Important Attributes view options.
* Applies to Multivariate Test (MVT) activities: Location Contribution.
* Applies only when viewing the report in Graph View: Experiences, Running Average and the Counting Methodology option for graphs (selected from the My Primary Goal drop-down list). The counting methodology for graphs is the same as the one selected in the Settings dialog.
* The Counting Methodology option for graphs is not supported for Automated Personalization (AP) activities.
* For Auto-Target activities, there is no option for selecting "Visitors" as the counting methodology. Auto-Target is the only activity type that cannot be plotted by visitors.
* For activities that use Analytics as the reporting source (A4T), Visitor, Visit or Impression cannot be plotted cumulatively.
* In Settings, the options vary depending on the selected activity type.

**Terminology:**

* Canonical name: Target Preset.
* Synonyms: "environment" = "host group".
* Acronym: A4T (Analytics as the reporting source)
* Acronym: AP (Automated Personalization)
* Acronym: MVT (Multivariate Test)
* Acronym: XT (Experience Targeting)
* Acronym: AEP (Adobe Experience Platform)

**FAQ:**

* How many presets can I save? You can save up to ten different presets of an individual activity's report.
* Who can display, edit and delete presets? All Target users can display, edit and delete the various presets, regardless of who created them.
* Can I recover a deleted preset? No, deleted presets cannot be recovered.
* Who can use Reset Report Data? It is available only for those with Approver permissions, and it is a permanent action that cannot be undone.
* When can I see average lift, lift bounds and confidence interval? Only when viewing reports in Table View, and not for activities that use Analytics as the reporting source (A4T).
* How many experiences can a graph plot at the same time? The lines for only 16 experiences can be shown at any given time.

**Troubleshooting:**

* A preset becomes invalid: alerts and messages inside reports let you know. The alert or message instructs you to choose another audience, metric, host group or experience to make a valid preset. Situations that might cause it: a reporting audience was removed from the activity but is referenced in the preset definition; one or more metrics were deleted but are referenced in the preset definition; one or more host groups (environments) do not exist but are referenced in the preset definition; one or more experiences were deleted after the preset was created but are referenced in the preset definition; the preset is semantically invalid because referred entities still exist but were updated in a manner that the preset definition has semantically changed.

**Examples:**

* A preset named "Revenue on Chrome" becomes semantically invalid when the activity is later updated to measure the Conversion metric instead of Revenue (example given for the semantically invalid preset case).

**Best practices:**

* If your organization is using Adobe Experience Platform (AEP) to send metrics data to Target, the environment in the AEP Datastream should match the environment in your Target report settings.

**Related pages:**

* Select a different success metric in the Report Metric drop-down list: success metric (c-activities/r-success-metrics/success-metrics.md)
* Select multiple metrics to view in reports: View Multiple Metrics in a Report (c-reports/c-report-settings/view-multiple-metrics.md)
* Change the displayed audience for the report: Audiences (c-target/target.md)
* Select the environment (host group) to use for the report: Hosts (administrating-target/hosts.md)
* Use the Exclude Extreme Values toggle: Excluding Extreme Orders (c-reports/c-report-settings/excluding-extreme-orders.md)
* Download report data in a .csv format: Downloading Data in a CSV File (c-reports/c-report-settings/downloading-data-in-csv-file.md)
* View the Automated Segments report: Automated segments report (c-reports/c-personalization-insights-reports/automated-segments-report.md)
* View the Important Attributes report: Important Attributes report (c-reports/c-personalization-insights-reports/important-attributes-report.md)
* Understand lift bounds and confidence level to determine a winner: Statistical calculations in A/Bn tests (c-reports/statistical-methodology/statistical-calculations.md)
* Activities that use Analytics as the reporting source: Analytics as the reporting source (A4T) (c-integrating-target-with-mac/a4t/a4t.md)
* Switch the report to show contribution by location for Multivariate Test (MVT) activities: Location Contribution (c-reports/multivariate-test-reports/location-contribution-report.md)
* Counting methodology caveat for Auto-Target activities: Auto-Target activities (c-activities/auto-target/auto-target-to-optimize.md)

**Personas:**

* **marketer:** Can save up to ten different presets of an individual activity's report after configuring it as desired, and can save one configuration as the default/favorite preset that displays whenever that activity's report is viewed. The page states that all Target users can display, edit, and delete the various presets, regardless of who created them. Where: "Target Preset".

**Onboarding:**

* **Level:** Beginner, Intermediate
* **First minimal step:** Configure the activity's report as desired, then next to Target Preset select the More Options icon and Save as New.
* **Next:** Select multiple metrics to view in reports: View Multiple Metrics in a Report (c-reports/c-report-settings/view-multiple-metrics.md); Download report data in a .csv format: Downloading Data in a CSV File (c-reports/c-report-settings/downloading-data-in-csv-file.md)

+++

<!-- ai-section-version: 1 | source-hash: 673d000f -->
