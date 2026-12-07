---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** This page explains the data variances that are expected between Adobe Target and Adobe Analytics, both when Analytics is used as the reporting source (A4T) and when it is not.

**Intents:**
* Understand why Target data and Analytics data can differ when Analytics is not used as the reporting source.
* Understand why A4T significantly reduces data variance, and the circumstances in which variance can still occur with A4T.
* Recognize the variance ranges that are normal and the ones that are possible when the two systems count differently.
* Identify the technical and business differences that can cause variances.
* Decide whether consistent or inconsistent differences and trends call for contacting the account representative.

**Glossary:**
* **A4T (Analytics for Target)** *(product-specific)*: Integration in which Analytics is used as the reporting source, so both Analytics and Target reporting of activities use Analytics data exclusively.
* **Reporting source**: The system whose data is used to report on Target activities. When Analytics is the reporting source, this is A4T.
* **Target hit (top of page)**: The Target hit that occurs at the top of the page.
* **Analytics hit (bottom of page)**: The Analytics hit that occurs at the bottom of the page. A4T excludes a Target hit from the data when no Analytics hit occurs, for example when a visitor closes the browser before the Analytics call is triggered.
* **Visits and transactions**: The basis of the Analytics system. Whenever a visitor opens a page, it counts as a visit in Analytics.
* **Visitor-based metrics**: The basis of Target counting. Target does not count the visit until the conditions set in the activity are met.
* **Conversion mbox** *(product-specific)*: The mbox selected when the activity is defined, on which Target reports show performance. Its data is not sent to Analytics.
* **Technical variances**: Variances based on technical differences: visitors must allow cookies and JavaScript for Target; 1st- and 3rd-party cookies are processed differently, so data from these cookie types does not match; relative location of tags on pages and "leakage" caused by visitors who exit the page before it fully loads; time zone considerations; differences in which devices can be counted.
* **Business variances**: Variances based on business differences: differences between visitor and visit metrics; targeting on activities excludes some visitors; a single mbox on multiple pages counts visitors on each of those pages; activity priorities can include some visitors and exclude others on a page; visitors who have converted once can be counted again when they reenter the activity; Analytics counts all conversions for all visits and visitors, but Target counts conversions only for those visits and visitors that are included in the activity.

**Terminology:**
* Canonical name: Analytics for Target — Acronym: A4T — variants: "Analytics as the reporting source".
* Canonical name: Adobe Target — Acronym: AT — variants: Target.
* Canonical name: Adobe Analytics — variants: Analytics.
* Variants for data variance on the page: "data variances", "variance", "differences".
* Do not confuse: "Target hit (top of page)" ≠ "Analytics hit (bottom of page)".
* Do not confuse: "visits and transactions" (Analytics) ≠ "visitor-based metrics" (Target).
* Do not confuse: "technical variances" ≠ "business variances".

**FAQ:**
* **Are data variances between Target and Analytics expected?** Yes, when Analytics is not used as the reporting source. A4T significantly reduces data variance.
* **Why is there little variance with A4T?** With A4T, both Analytics and Target reporting of activities use Analytics data exclusively, so there is little variance between the solutions in Target activity reports.
* **Can variance still occur with A4T?** In some circumstances, customers compare Target data to Analytics data outside the scope of the A4T integration and experience the variance issues described on the page.
* **What happens when a Target hit occurs but no Analytics hit occurs?** A4T excludes the Target hit from the data.
* **What variance is normal when Analytics is not used as the reporting source?** 15-20% is normal, even with similar data sets.
* **Does Target send conversion mbox data to Analytics?** No. Conversion mbox data is not sent to Analytics, which has its own conversion variables as defined by the Analytics tagging implementation.
* **Do the trends in Target and Analytics reports match?** Although actual data can vary significantly, trends are usually consistent. In general, trends in the reports of the two products are similar.

**Troubleshooting:**
* Differences and trends between Target and Analytics are inconsistent: this could mean that something is set up incorrectly. Contact the account representative for assistance.
* A redirect test split 50/50 (or 25/25/25/25, and so forth) in Target does not divide user behavior evenly (with A4T): one group of users failed to execute an Analytics call on the landing page more often than the other groups did. This caused the Target hit for that user to be excluded.

**Examples:**
* Variance ranges when Analytics is not used as the reporting source: 15-20% is normal, even with similar data sets; 35-50% is possible with systems that count differently; sometimes, variances can be even higher.
* Visitor who closes the browser before the Analytics call is triggered: a Target hit (top of page) occurs but no Analytics hit (bottom of page) occurs, so A4T excludes the Target hit from the data.
* Order confirmation page of a retailer that contains both a conversion mbox and an Analytics purchase event: identical data is expected, but data can differ due to the placement of these tags.

**Best practices:**
* As long as the differences and trends remain consistent, the data remains valuable and useful.

**Personas:**

* **marketer:** Can compare Target data with Analytics data using the variance ranges the page gives when Analytics is not the reporting source. 15-20% is normal, 35-50% is possible with systems that count differently, and sometimes variances are higher. Can check whether differences and trends stay consistent, and can contact the account representative when they are inconsistent. Can review the technical and business variances listed, such as cookies, tag placement, time zones, targeting and activity priorities. The page states that with A4T, both Analytics and Target reporting use Analytics data exclusively, so there is little variance in Target activity reports. Where: "Expected data variance when not using A4T".

**Onboarding:**

* **Level:** Intermediate
* **First minimal step:** Compare the differences and trends between your Target and Analytics data against the variance ranges on the page: 15-20% is normal, and 35-50% is possible with systems that count differently.
* **Success check:** The differences and trends between Target and Analytics remain consistent, so the data remains valuable and useful.

+++

<!-- ai-section-version: 1 | source-hash: ed096800 -->
