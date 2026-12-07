---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** Explains how Analytics for Target (A4T) reports work in Analytics and Target, and how to calculate confidence offline for A4T activities.

**Intents:**

* Understand that Analytics and Target reports measure entrants, not visitors to the site.
* Identify the Analytics dimensions and metrics provided for A4T reports.
* Understand how reports in Target differ when Analytics is the reporting source.
* Calculate the confidence and confidence intervals for A4T offline with the Complete Confidence Calculator.
* Export visitor-level data from Analytics with Data Warehouse.

**Glossary:**

* **Analytics for Target (A4T)** *(product-specific)*: Using Adobe Analytics as the reporting source for Adobe Target, which provides access to Analytics reports for Target activities.
* **Entrants**: The people who enter the tests. Analytics and Target reports measure entrants.
* **Activity Conversion**: A specific new Analytics event that Analytics adds when Target calls Analytics after a conversion is made.
* **Analytics for Target (dimension)**: The parent ID passed in through the integration, in the format `Activity ID:Experience ID:3rd ID`. Target Activities, Target Experiences and Target Activity > Experience are classifications of this dimension. The page states that 3rd ID can be ignored.
* **Activity Impressions**: Analytics metric that matches the Entrants number in the Target report.
* **Activity Conversions**: Analytics metric that matches the Custom Conversions number in the Target report.
* **Complete Confidence Calculator** *(product-specific)*: A Target Excel file used to calculate the confidence and confidence intervals for A4T offline.
* **Welch's t-test**: The calculation used for A4T for continuous variables (rather than binary metrics).
* **Sum of squares**: The value required to calculate the variance, which is used in the denominator of the t-statistic.
* **Visitor ID**: The final ID used by Analytics, either AID (if the customer is legacy) or MID (if the customer is new or cleared the cookies since the MC visitor ID service was launched).
* **Experience Cloud Visitor ID**: An ID set only for customers who are new or who cleared the cookies since the MC visitor ID service was launched.

**Guardrails:**

* Reports powered by Target have a latency of four minutes.
* For activities powered by A4T, in both the Target and Analytics reports, it can take up to 24 hours after the activity is initially saved before the report data can be broken down by experiences. The data collected during the first 24 hours is still accurate and is assigned to the right experience.
* Segments for reporting cannot be selected as in a regular Target activity, because a test with Analytics uses Adobe Analytics segments instead of Target audiences.
* A goal must be specified for the activity on the Settings page during activity creation.
* Data Warehouse file delivery can take up to 72 hours, depending on the amount of data requested.
* If the Data Warehouse granularity is toggled to anything other than "None", the file size increases drastically.
* Any number that increases is shown as a positive in the report, even when an increase is undesired. For example, a higher bounce rate is shown as the winner with the highest lift.

**Prerequisites and permissions:**

* The offline confidence calculation requires a data export from Analytics.
* For the sum of squares, a visitor-level export is needed for the metric that is being optimized, for a sample time period.

**Terminology:**

* Canonical name: Analytics for Target — Acronym: A4T — variants: "Analytics as the reporting source".
* Acronym: OOTB — out-of-the-box (Standard breakdowns and metrics in the Data Warehouse request).
* Do not confuse: "entrants" (the people who enter the tests) ≠ "visitors to the site".
* Do not confuse: "Visitor ID" ≠ "Experience Cloud Visitor ID".

**FAQ:**

* **What do A4T reports measure?** Both Analytics and Target reports measure entrants (the people who enter the tests), rather than visitors to the site.
* **Where can the reports of an activity be viewed?** In both Analytics and Target. The full Analytics report can be viewed directly from the activity report page.
* **When can a metric or an audience be applied to the report in Target?** After the activity has started, or even after the test has completed. It is not necessary to know beforehand exactly what to measure.
* **Which Analytics metrics match the Target report?** Activity Impressions matches the Entrants number, and Activity Conversions matches the Custom Conversions number.
* **How is the confidence calculated for A4T?** A Welch's t-test calculation is used for continuous variables. Additional hits from a visitor who purchases multiple times or reaches a success metric multiple times are counted, which makes the metric a continuous variable.
* **How long can it take to get the Data Warehouse file?** Up to 72 hours, depending on the amount of data requested.

**Troubleshooting:**

* **The Target Activities report in Analytics lists "unspecified" instead of listing the activities:** An update to the provisioned account is required. Contact Customer Care to resolve this issue.

**Examples:**

* Optimizing to page views per visitor: export a sample of the total number of page views on a per visitor basis for a specified time frame, perhaps a couple of days (a few thousand data points is all that is needed). Then square each value and sum the totals (the order of operations is critical here). Use this "sum of squares" value in the "revenue" section of the Complete Confidence Calculator spreadsheet.

**Best practices:**

* Recommendation: for the Data Warehouse Reporting Date, choose no more than an hour or one day of data for the first request, then duplicate the request from the Request Manager and ask for more data.
* Recommendation: use "Visitor ID" rather than "Experience Cloud Visitor ID" if visitor ID level information is needed.

**Related pages:**

* For the complete activity creation procedure: Create an activity that uses Analytics as the reporting source (c-integrating-target-with-mac/a4t/campaign-creation.md)
* For the details of the mathematical formulas used in the confidence calculation: Statistical calculations in A/Bn tests (c-reports/statistical-methodology/statistical-calculations.md)

**Personas:**

* **marketer:** Can view the reports of an activity in both Analytics and Target, and apply a metric or an audience to the Target report after the activity has started or completed. Can use the Analytics for Target panel in Analysis Workspace to analyze activities and experiences with lift and confidence. Can calculate confidence offline with the Complete Confidence Calculator, using a visitor-level Data Warehouse export. The page states that report data can take up to 24 hours to be broken down by experiences, and Data Warehouse file delivery can take up to 72 hours. Where: "FAQ".

**Onboarding:**

* **Level:** Intermediate, Experienced
* **First minimal step:** Log in to Adobe Analytics, select Tools > Data Warehouse, and fill in the fields on the Data Warehouse Request tab to request visitor-level data.
* **Success check:** In Analytics, the Activity Impressions metric matches the Entrants number in the Target report, and Activity Conversions matches the Custom Conversions number.

+++

<!-- ai-section-version: 1 | source-hash: b5114a15 -->
