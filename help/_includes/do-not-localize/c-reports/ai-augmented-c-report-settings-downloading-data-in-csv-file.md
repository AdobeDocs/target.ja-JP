---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** The page explains how to download Target activity report data in CSV format, what the Export Report to CSV and Export Order Details to CSV reports contain, and which caveats apply.

**Intents:**

* Download a report in CSV format from the Reports tab of an activity, using the Download icon.
* Choose between the Export Report to CSV and the Export Order Details to CSV reports.
* Identify which activity types allow the download of each report.
* Identify the information contained in the Order Details report.
* Identify which calculated metrics the CSV report does not include.

**Glossary:**

* **Download** *(product-specific)*: the icon on the Reports tab used to select the report type to download for analysis in Excel and other tools.
* **Export Report to CSV** *(product-specific)*: the option that downloads the Success Metrics report. It provides information about your success metrics, plus mean time to conversion in hours and the sum of revenues, squared, which are not available in the Target UI.
* **Mean time to conversion** *(product-specific)*: shows, in hours, how long it takes the average visitor to reach the conversion point.
* **Sum of revenues, squared** *(product-specific)*: provided for offline statistical confidence calculations.
* **Export Order Details to CSV** *(product-specific)*: the option that downloads the Order Details report. It provides information about your orders and works only if you have orders.
* **Order Details report information** *(product-specific)*: Order date and time (the date and time at which the order was placed), Order amount (available if you inserted a Place Order mbox), Order flag (indicates duplicate or extreme orders), Product ID and Experience.
* **Experience column** *(product-specific)*: in the Order Details report for A/B Test, Experience Targeting and Multivariate Test activities, it contains the experience `localId`, which is the value output from the `$campaign.recipe.id` in offer tokens. Automated Personalization activities do not have an Experience column, and the Algorithm Name column was replaced with the "Control" versus "Targeted" terminology. Recommendations activities were not affected.
* **ProductPurchasedId** *(product-specific)*: an mbox parameter. Values passed through it are listed in the Order Details report.

**Guardrails:**

* The total length of the product IDs, concatenated with commas, must not exceed 255 characters. Otherwise, the IDs do not display properly in the report. For example, if an order has products with the IDs "aa, bb", the total length is "aa,bb" = 5.
* Order report data includes four weeks of data for the default environment (host group) and two weeks for all non-default environments.
* Revenue metrics that are set to Increment count and keep the user in the activity log order details only for the first order made by the same visitor. All subsequent orders increase the conversion count, but they do not add revenue to RPV, AOV, or Sales, and they are not included in the Order Details report.
* Experiences with no associated data are not recorded in the downloaded report.
* Audiences applied in the Target reporting UI do not carry over to the downloaded report.
* Reports generated for download as .csv files are inconsistent if the activity uses more than one metric. The downloadable report is generated based on the report settings only and considers the same value for any other metrics used. The source of truth is always the report displayed in the Target UI.
* The CSV report includes only raw data. It does not include calculated metrics such as revenue per visitor, lift, or the confidence used for A/B tests.
* The data of the Export Report to CSV report is saved until the end of the activity.

**Applicability:**

* Applies: you can download both reports for A/B Test, Automated Personalization, Experience Targeting, and Multivariate activities.
* Does not apply: you cannot download the Success Metrics report for Recommendations activities.

**Terminology:**

* Canonical names: Export Report to CSV (the Success Metrics report); Export Order Details to CSV (the Order Details report).
* Acronyms: Experience Targeting (XT); Multivariate Test (MVT); Automated Personalization (AP).

**FAQ:**

* **Where do I download a report in CSV format?** Click Activities, click the desired activity from the list, click the Reports tab, then click the Download icon and select the report type: Export Report to CSV or Export Order Details to CSV.
* **Which activities allow the download of both reports?** A/B Test, Automated Personalization, Experience Targeting, and Multivariate activities. You cannot download the Success Metrics report for Recommendations activities.
* **Does the CSV report include revenue per visitor, lift, or confidence?** No. The CSV report includes only raw data and does not include calculated metrics such as revenue per visitor, lift, or the confidence used for A/B tests.
* **Why does the downloaded report differ from the report in the Target UI when the activity uses more than one metric?** Reports generated for download as .csv files are inconsistent if the activity uses more than one metric. The source of truth is always the report displayed in the Target UI.
* **How much data does the Order Details report include?** Order report data includes four weeks of data for the default environment (host group) and two weeks for all non-default environments.
* **Do the audiences applied in the Target reporting UI carry over to the downloaded report?** No.

**Best practices:**

* Pass the `orderTotal` parameter to record an order.
* Include an `orderID` and an `orderTotal`, so that duplicate orders are ignored automatically.

**Related pages:**

* To filter a long list of activities: Display a report (c-reports/reports.md)
* For the rules that determine when an order is flagged as extreme: Exclude extreme values (c-reports/c-report-settings/excluding-extreme-orders.md)
* To calculate metrics such as revenue per visitor, lift, or confidence: Statistical calculations in A/Bn tests (c-reports/statistical-methodology/statistical-calculations.md)

**Personas:**

* **marketer:** Can download report data in CSV format from the Reports tab of an activity, using the Download icon. Can choose between Export Report to CSV (the Success Metrics report) and Export Order Details to CSV (the Order Details report). Can download both reports for A/B Test, Automated Personalization, Experience Targeting, and Multivariate activities, but not the Success Metrics report for Recommendations activities. The Success Metrics export adds mean time to conversion in hours and the sum of revenues, squared, which are not available in the Target UI. The Order Details report contains order date and time, order amount, order flag, product ID, and experience. The page states that the CSV report includes only raw data, not revenue per visitor, lift, or confidence, and that the report displayed in the Target UI is always the source of truth. Where: "Download a report".

**Onboarding:**

* **Level:** Intermediate
* **First minimal step:** Select Activities, select the desired activity from the list, then select the Reports tab.
* **Success check:** The Download icon on the Reports tab lets you select Export Report to CSV or Export Order Details to CSV for analysis in Excel and other tools.
* **Next:** To calculate metrics that the CSV report does not include: Statistical calculations in A/Bn tests (c-reports/statistical-methodology/statistical-calculations.md); For the rules that determine when an order is flagged as extreme in the Order Details report: Exclude extreme values (c-reports/c-report-settings/excluding-extreme-orders.md)

+++

<!-- ai-section-version: 1 | source-hash: 028be45c -->
