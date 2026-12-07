---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** This page explains how to save report presets, and how to choose the metric, audience, date range, report settings, table view options and graph view options of an Adobe Target activity report.

**Intents:**

* Save, select, edit and delete a Target Preset for the report of an activity.
* Set a preset as the default (favorite) preset.
* Choose the report metric, the audience and the date range of a report.
* Configure the counting methodology, control, environment, Exclude Extreme Values, Reset Report Data and dimension in the Report Settings dialog box.
* Switch between Table View, Graph View, Automated Segments and Important Attributes.
* Understand why a preset becomes invalid and how the graph plots experiences.

**Glossary:**

* **Report settings:** the elements that determine what appears in a report, such as the metric, the audience, the date range, the counting methodology and the view. They can be saved as presets for later use. *(product-specific)*
* **Target Preset:** a saved configuration of the report of an individual activity (metrics, date ranges, audiences, advanced settings, and so forth). All Target users can display, edit and delete the presets, regardless of who created them. *(product-specific)*
* **Default (favorite) preset:** the preset saved as the default, which is the view that displays whenever you view the report of that activity. It is set with the Set as default preset toggle. *(product-specific)*
* **Report Metric:** the toolbar field used to select a different success metric, or multiple metrics, to display in the graph and chart. By default, the primary metric is the one determined in the success metrics setup when the activity is created. If the setup changes and the activity is saved again, the primary metric for reporting is updated.
* **Preset Date Range:** the toolbar field used to choose Last 7 Days, Last 15 Days, Last 30 Days, Start of Activity, or Start of activity - End of Activity. These ranges are rolling ranges: if the start date of the activity is less than the number of days chosen, the calendar displays the range from the start date, and the range then rolls forward once the start date becomes older than the number of days chosen.
* **Counting methodology:** the option in the Report Settings dialog box with the values Visitors, Visits and Activity Impressions. It can also be chosen for the graph, from the My Primary Goal drop-down list, and is then the same as the one selected in the Report Settings dialog box. *(product-specific)*
* **Control:** the control experience used when calculating and comparing lift.
* **Environment (host group):** the host group used for the report.
* **Exclude Extreme Values:** a toggle in the Report Settings dialog box.
* **Reset Report Data:** an option that removes old reporting data while current visitors remain in the activity.
* **Dimension:** the option in the Report Settings dialog box with the values Revenue per Visitor (RPV), Order Rate, Average Order Value (AOV) and Total Sales.
* **Table View and Graph View:** the two view icons that display the report as a table or as a graph.
* **Location Contribution:** an icon in Table View that switches the report to show the contribution by location for Multivariate Test (MVT) activities.
* **Running average:** the cumulative conversions (from the start of the reporting window to the date represented on the graph) divided by the cumulative visitors.
* **Graph modes:** the graph is plotted in Daily mode by default; the drop-down list is named Running Average, Running Average Lift, Daily or Daily Lift depending on the selected view. Auto-Target activities have four modes: Daily Control, Daily Targeted, Cumulative Control and Cumulative Targeted.

**Guardrails:**

* You can save up to ten different presets of the report of an activity (hard limit).
* Deleted presets cannot be recovered.
* Reset Report Data is a permanent action and cannot be undone.
* The start date of any report must be within the last two years.
* Offer group reports are limited to 99 days from the present day.
* Hourly reports are limited to 15 days.
* In a graph, the lines for only 16 experiences can be shown at any given time. When an activity has more than 16 experiences, the remaining experiences are greyed out in the Experiences pane and no corresponding plot lines display in the graph.

**Prerequisites and permissions:**

* Reset Report Data is available only to users with Approver permissions.
* If your organization uses Adobe Experience Platform (AEP) to send metrics data to Target, the environment in the AEP datastream must match the environment in your Target report settings.

**Applicability:**

* The options available in the Report Settings dialog box vary depending on the selected activity type.
* Exclude Extreme Values applies only to activities with Revenue and Engagement metric types.
* Counting methodology: the Visitors option does not apply to Auto-Target activities (the only activity type that you cannot plot by visitors); plotting visitors, visits or impressions cumulatively does not apply to activities that use Analytics as the reporting source (A4T); the counting methodology for graphs does not apply to Automated Personalization (AP) activities.
* Automated Segments and Important Attributes views apply only to Automated Personalization (AP) and Auto-Target (AT) activities.
* Average Lift, Lift Bounds and Confidence Interval apply only in Table View and do not apply to activities that use A4T.
* Location Contribution applies to Multivariate Test (MVT) activities.
* Experiences, Running Average and the other graph view options apply only in Graph View.
* The view formats available depend on the activity type.

**Terminology:**

* Canonical name: Target Preset — variants: preset, Presets (toolbar field name).
* "Default preset" = "default (favorite) preset".
* "Environment" = "host group".
* Acronym: AEP — Adobe Experience Platform.
* Acronym: A4T — Analytics as the reporting source.
* Acronym: AP — Automated Personalization.
* Acronym: MVT — Multivariate Test.
* Acronym: XT — Experience Targeting.
* Acronym: RPV — Revenue per Visitor.
* Acronym: AOV — Average Order Value.

**FAQ:**

* **How many presets can I save for an activity report?** Up to ten different presets of the report of an individual activity.
* **Who can display, edit and delete presets?** All Target users, regardless of who created them.
* **What happens when I edit a preset and click Save?** An asterisk displays after the preset name to indicate that the preset has changed.
* **Who can use Reset Report Data?** Only users with Approver permissions. It removes old reporting data, current visitors remain in the activity, and it cannot be undone.
* **Which date ranges can I select?** Last 7 Days, Last 15 Days, Last 30 Days, Start of Activity, or Start of activity - End of Activity. The start date must be within the last two years.
* **Why do some graph experiences appear greyed out?** When an activity has more than 16 experiences, only 16 plot lines can be shown at a time and the remaining experiences are greyed out in the Experiences pane.

**Troubleshooting:**

* Alerts and messages inside reports indicate that a preset is invalid. The alert or message instructs you to choose another audience, metric, host group, or experience to make a valid preset. Documented situations that make a preset invalid:
    * A reporting audience was removed from the activity but is referenced in the preset definition.
    * One or more metrics were deleted but are referenced in the preset definition.
    * One or more host groups (environments) do not exist but are referenced in the preset definition.
    * One or more experiences were deleted after the preset was created but are referenced in the preset definition.
    * The referenced entities still exist but were updated in a way that changes the meaning of the preset definition (see Examples).

**Examples:**

* Preset named "Revenue on Chrome": if you later update the activity to measure the Conversion metric instead of Revenue, the update invalidates the preset definition semantically.

**Related pages:**

* To select multiple metrics in a report: View Multiple Metrics in a Report (c-reports/c-report-settings/view-multiple-metrics.md)
* For the success metric of the activity: success metric (c-activities/r-success-metrics/success-metrics.md)
* To change the audience displayed in the report: Audiences (c-target/target.md)
* To download the report data in .csv format: Downloading Data in a CSV File (c-reports/c-report-settings/downloading-data-in-csv-file.md)
* For the environment (host group) option: Hosts (administrating-target/hosts.md)
* For the Exclude Extreme Values toggle: Excluding Extreme Orders (c-reports/c-report-settings/excluding-extreme-orders.md)
* For the counting methodology of Auto-Target activities: Auto-Target activities (c-activities/auto-target/auto-target-to-optimize.md)
* For activities that use Analytics as the reporting source: Analytics as the reporting source (A4T) (c-integrating-target-with-mac/a4t/a4t.md)
* For the Automated Segments view: Automated Segments report (c-reports/c-personalization-insights-reports/automated-segments-report.md)
* For the Important Attributes view: Important Attributes report (c-reports/c-personalization-insights-reports/important-attributes-report.md)
* For lift bounds and confidence level: Statistical calculations in A/Bn tests (c-reports/statistical-methodology/statistical-calculations.md)
* For the Location Contribution icon: Location Contribution (c-reports/multivariate-test-reports/location-contribution-report.md)

**Personas:**

* **marketer:** Can save up to ten different presets of the report of an activity, set one as the default (favorite) preset with the Set as default preset toggle, and select, edit or delete presets. Can choose the Report Metric, the Audience and the Preset Date Range (Last 7 Days, Last 15 Days, Last 30 Days, Start of Activity, or Start of activity - End of Activity). Can open Report Settings to set the counting methodology (Visitors, Visits or Activity Impressions), the control, the environment, Exclude Extreme Values and the dimension (RPV, Order Rate, AOV or Total Sales). Can switch between Table View and Graph View. The page states that deleted presets cannot be recovered. Where: "Target Preset".

**Onboarding:**

* **Level:** Beginner, Intermediate
* **First minimal step:** Select Activities, select the activity from the list, then select the Reports tab to display its report.
* **Success check:** The report displays the elements chosen in the report settings, and an asterisk displays after the preset name when a preset has changed.
* **Next:** To select multiple metrics in a report: View Multiple Metrics in a Report (c-reports/c-report-settings/view-multiple-metrics.md); To download the report data in .csv format: Downloading Data in a CSV File (c-reports/c-report-settings/downloading-data-in-csv-file.md)

+++

<!-- ai-section-version: 1 | source-hash: a791a4b4 -->
