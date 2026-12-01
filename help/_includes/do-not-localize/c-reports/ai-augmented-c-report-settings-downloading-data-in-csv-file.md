---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** This page explains how to download data from an activity in a .csv format, as the Success Metrics report or the Order Details report, for quick import into Excel, Access, or other data analysis programs.

**Intents:**

* Download data from an activity in a CSV file for analysis in Excel and other tools.
* Choose between the Success Metrics report and the Order Details report.
* Find the metrics in the Success Metrics report that are not available in the Target UI.
* Identify the information the Order Details report contains.
* Identify which activities support the Download option.

**Glossary:**

* **Success Metrics report** *(product-specific)*: the downloaded report that shows information about your success metrics, and metrics that are not available in the Target UI.
* **Mean time to conversion in hours** *(product-specific)*: a metric in the Success Metrics report that shows how long it takes the average visitor to reach the conversion point.
* **Sum of revenues, squared** *(product-specific)*: a metric in the Success Metrics report for offline statistical confidence calculations.
* **Order Details report** *(product-specific)*: the downloaded report that shows information about your orders, including order date and time, order amount (if you inserted a Place Order mbox), order flag (duplicate or extreme orders), product ID, and experience.
* **Extreme order** *(product-specific)*: an order flagged as extreme because it is more than +/- 3 standard deviations from the average order value. The calculation uses the last month of data (up to the point in time in which the calculation was made). An activity will have its extreme orders excluded once the activity has run for an hour or until after 15 orders, whichever comes first.

**Guardrails:**

* Success Metrics report: data is saved until the end of the activity.
* The CSV report includes only raw data and does not include calculated metrics such as revenue per visitor, lift, or confidence used for A/B tests.
* The Order Details report works only if you have orders.
* The total length of product IDs, concatenated with commas, should not exceed 255 characters or the IDs do not display properly in the report.
* Order report data includes four weeks of data for the default environment (host group) and two weeks for all non-default environments.
* For revenue metrics that are set to "Increment count and keep the user in the activity", order details are logged only for the first order made by the same visitor. All subsequent orders increase conversion count, but do not add revenue to RPV/AOV/Sales, and are not included in the Order Details report.
* Experiences with no associated data are not recorded in the downloaded report.
* Audiences applied in the Target reporting UI do not carry over to the download report.
* Reports generated for download as .csv files are inconsistent if the activity uses more than one metric. The downloadable report is generated based on the report settings only and considers the same value for any other metrics used. The source of truth is always the displayed report in the Target UI.

**Applicability:**

* Download option: you can download both reports for A/B Test, Automated Personalization, Experience Targeting, and Multivariate activities.
* Success Metrics report: you cannot download it for Recommendations activities.
* Download option: not available for A/B Test and Experience Targeting activities created before Target version 15.7.1 (July 2015).
* Order Details report, Experience column: for A/B Test, Experience Targeting (XT), and Multivariate Test (MVT) activities, it contains the experience `localId`, which is the value output from the `$campaign.recipe.id` in offer tokens. There is not an Experience column for Automated Personalization (AP) activities. There was no impact on Recommendations activities.

**Terminology:**

* Acronym: XT (Experience Targeting)
* Acronym: MVT (Multivariate Test)
* Acronym: AP (Automated Personalization)
* Canonical name: default environment — variant: host group

**FAQ:**

* **Which reports can I download in a CSV file?** You can download the Success Metrics report and the Order Details report.
* **Can I download the Success Metrics report for Recommendations activities?** No, you cannot download the Success Metrics report for Recommendations activities.
* **Does the CSV report include calculated metrics such as revenue per visitor, lift, or confidence?** No, the CSV report includes only raw data and does not include calculated metrics such as revenue per visitor, lift, or confidence used for A/B tests.
* **How much order data does the Order Details report include?** Order report data includes four weeks of data for the default environment (host group) and two weeks for all non-default environments.
* **Which report is the source of truth when the activity uses more than one metric?** The source of truth is always the displayed report in the Target UI.

**Examples:**

* Product ID length in the Order Details report: if your order had products with IDs "aa, bb" then the total length is "aa,bb" = 5.

**Best practices:**

* To record an order record, the `orderTotal` parameter must be passed.
* Values passed via the `ProductPurchasedId` mbox parameter are listed in the Order Details report.
* Best practice is to include an `orderID` and an `orderTotal`. This allows duplicate orders to automatically be ignored.

**Related pages:**

* To learn more about extreme orders: Excluding Extreme Orders (c-reports/c-report-settings/excluding-extreme-orders.md)
* To calculate calculated metrics such as revenue per visitor, lift, or confidence for A/B tests: Statistical calculations in A/Bn tests (c-reports/statistical-methodology/statistical-calculations.md)

**Personas:**

* **marketer:** Can download the Success Metrics report and the Order Details report in a CSV file. The page states that the CSV report includes only raw data and does not include calculated metrics such as revenue per visitor, lift, or confidence used for A/B tests. The page states that you cannot download the Success Metrics report for Recommendations activities. Where: "FAQ".

**Onboarding:**

* **Level:** Intermediate
* **First minimal step:** Select Activities, then select the desired activity from the list.
* **Next:** To learn more about extreme orders: Excluding Extreme Orders (c-reports/c-report-settings/excluding-extreme-orders.md); To calculate revenue per visitor, lift, or confidence for A/B tests: Statistical calculations in A/Bn tests (c-reports/statistical-methodology/statistical-calculations.md)

+++

<!-- ai-section-version: 1 | source-hash: 2b9f07ae -->
