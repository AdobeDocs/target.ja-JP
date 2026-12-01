---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** Using Adobe Analytics as the reporting source for Adobe Target (Analytics for Adobe Target, A4T) gives access to Analytics reports for Target activities, which can be viewed in both Analytics and Target.

**Intents:**

* View reports for Target activities in both Analytics and Target when Analytics is the reporting source.
* Identify the dimensions and metrics that Analytics makes available after the A4T integration is enabled.
* Understand how reports in Target differ when Analytics is used as the reporting source.
* Understand what is specified during activity creation for an A4T activity.
* Perform offline calculations for confidence and confidence intervals for A4T with the Complete Confidence Calculator Excel file and an Analytics Data Warehouse export.

**Glossary:**

* **Entrants:** the people who enter the tests.
* **Activity Conversion:** a specific new Analytics event that Analytics adds when Target calls Analytics for a conversion. It is tracked along with other data collected by Analytics.
* **Analytics for Target (dimension):** the parent ID passed in through the integration, in the format `Activity ID:Experience ID:3rd ID`. Target Activities, Target Experiences and Target Activity > Experience are classifications of this dimension. *(product-specific)*
* **3rd ID:** part of the Analytics for Target dimension that can be ignored.
* **Activity Impressions:** Analytics metric that matches the Entrants number in the Target report.
* **Activity Conversions:** Analytics metric that matches the Custom Conversions number in the Target report.
* **Sum of squares:** the value required to calculate the variance, which is used in the denominator of the t-statistic of the Welch's t-test calculation.

**Guardrails:**

* Reports powered by Target have a latency of four minutes.
* For activities powered by A4T, in both the Target and Analytics reports, it can take up to 24 hours after the activity is initially saved before the report data can be broken down by experiences. The data collected in that first 24 hours is still accurate and is assigned to the right experience.
* When the Select operation is used and you sort on Entrants, only experiences that received entrants during the selected time period are displayed in the reports.
* During activity creation, you must specify a goal for the activity on the Settings page. This goal becomes the default metric for the report and is always listed as the first option in the metrics selector.
* You cannot select segments for reporting like you would for a regular Target activity.
* For A4T, a Welch's t-test calculation is used for continuous variables (rather than binary metrics).
* File delivery of a Data Warehouse request can take up to 72 hours, depending on the amount of data requested.

**Terminology:**

* Acronym: A4T (Analytics for Adobe Target)
* Do not confuse: "Entrants" ≠ "visitors": Analytics and Target reports measure entrants, rather than visitors to the site.
* Do not confuse: "Adobe Analytics segments" ≠ "Target audiences": a test with Analytics uses Adobe Analytics segments rather than Target audiences.
* Do not confuse: "Visitor ID" ≠ "Experience Cloud Visitor ID": Visitor ID is the final ID used by Analytics, either AID (if the customer is legacy) or MID (if the customer is new or cleared cookies since the MC visitor ID service was launched). Experience Cloud Visitor ID is only set for customers who are new or cleared cookies since the MC visitor ID service was launched.

**FAQ:**

* **What do Analytics and Target reports measure when Analytics is the reporting source?** Entrants (the people who enter the tests), rather than visitors to the site.
* **How long can it take before report data can be broken down by experiences?** For activities powered by A4T, in both the Target and Analytics reports, it can take up to 24 hours after the activity is initially saved. The data collected in that first 24 hours is still accurate and is assigned to the right experience.
* **Which Analytics metrics match numbers in the Target report?** Activity Impressions matches the Entrants number, and Activity Conversions matches the Custom Conversions number.
* **Can I select segments for reporting in an A4T activity?** No. You cannot select segments for reporting like you would for a regular Target activity; a test with Analytics uses Adobe Analytics segments rather than Target audiences.
* **Do I need to know what I want to measure before the activity starts?** No. You can apply the metric or audience to the report in Target after the activity has started, or even after the test has completed.
* **Which Analytics tool can be used to analyze Target activities and experiences with lift and confidence?** In Analysis Workspace, the Analytics for Target panel.

**Troubleshooting:**

* **Symptom:** your Target Activities report in Analytics lists "unspecified" instead of listing your activities. **Cause:** an update is required to your provisioned account. **Fix:** contact Customer Care to resolve this issue.

**Examples:**

* Offline calculation for A4T (to get the sum of squares for the Complete Confidence Calculator): if you are optimizing to page views per visitor, you would export a sample of the total number of page views on a per visitor basis for a specified time frame, perhaps a couple of days (a few thousand data points is all you need). You would then square each value and sum the totals (the order of operations is critical here). Use the "revenue" section of the spreadsheet for these values.

**Best practices:**

* Be aware that any numbers that increase are shown as positives in the Target report, even when an increase is undesired. For example, even though you want a lower bounce rate, the higher bounce rate is shown as the winner with highest lift. Be aware of these and similar metrics, and whether you would prefer to decrease or increase the numbers, when making decisions based on your reports.
* For a Data Warehouse request, as best practice, choose no more than an hour or one day of data for your first request, then go to the Request Manager, duplicate your request, and ask for more data the second time.
* In the Breakdowns field of a Data Warehouse request, it is recommended you use "Visitor ID" if visitor ID level information is needed, rather than "Experience Cloud Visitor ID."

**Related pages:**

* For the details of the mathematical formulas used in the Welch's t-test calculation for A4T: Statistical calculations in A/Bn tests (c-reports/statistical-methodology/statistical-calculations.md)

**Personas:**

* **marketer:** Can use the dimensions and metrics that Analytics makes available after the A4T integration is enabled. The Analytics for Target dimension has the format `Activity ID:Experience ID:3rd ID`, and Activity Impressions matches the Entrants number in the Target report. Activity Conversions matches the Custom Conversions number. In Analysis Workspace, the Analytics for Target panel analyzes Target activities and experiences with lift & confidence. The page states that if the Target Activities report in Analytics lists "unspecified" instead of the activities, an update is required to the provisioned account, and Customer Care can resolve this issue. Where: "Reports in Analytics".

**Onboarding:**

* **Level:** Intermediate, Experienced
* **First minimal step:** In Analysis Workspace, use the Analytics for Target panel to analyze your Target activities and experiences with lift & confidence.
* **Next:** Details of the mathematical formulas used for the Welch's t-test calculation: Statistical calculations in A/Bn tests (c-reports/statistical-methodology/statistical-calculations.md)

+++

<!-- ai-section-version: 1 | source-hash: 46d61e34 -->
