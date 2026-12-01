---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** This page explains the expected data variances between Target and Analytics when using and not using Analytics as the Reporting Source (A4T), and what can cause them.

**Intents:**

* Understand why an uneven traffic split can appear in a redirect test when using A4T.
* Find the variance range that is normal when not using A4T.
* Identify technical and business causes of data variances between Target and Analytics.
* Decide when inconsistent differences and trends call for contacting your account representative.

**Glossary:**

* A4T: Analytics as the Reporting Source. With A4T, both Analytics and Target reporting of activities use Analytics data exclusively.
* Target hit: the hit at the top of the page. *(product-specific)*
* Analytics hit: the hit at the bottom of the page. *(product-specific)*
* Conversion mbox: the mbox selected when defining the activity, on which Target reports show performance. *(product-specific)*

**Terminology:**

* Canonical name: Expected data variance
* Acronym: A4T (Analytics as the Reporting Source)
* Do not confuse: "Analytics visit" ≠ "Target visit": Analytics counts a visit whenever a visitor opens a page, but Target does not count the visit until the conditions set in the activity are met.
* Do not confuse: "Analytics visits and transactions" ≠ "Target visitor-based metrics": Analytics uses a system based on visits and transactions, but Target uses visitor-based metrics.

**FAQ:**

* **Why is there little variance between Analytics and Target in Target activity reports when using A4T?** With A4T, both Analytics and Target reporting of activities use Analytics data exclusively.
* **Why can a redirect test split traffic unevenly when using A4T?** A Target hit (top of page) can occur without an Analytics hit (bottom of page), for example when a visitor closes the browser before the Analytics call triggered. In these cases, A4T excludes the Target hit from the data, so if one group of users failed to execute an Analytics call on the landing page more than the other groups did, the split is uneven.
* **Why does A4T exclude a Target hit when no Analytics hit occurs?** Allowing Target hits to count as Analytics hits in the absence of an actual Analytics call creates inconsistencies with the data set in Analytics (visitor inflation, and so forth).
* **What variance is normal when not using A4T?** Variances of 15-20% are normal, even with similar data sets. Systems that count differently can result in much higher data variances, as much as 35-50%. Sometimes, variances can be even higher.
* **Is the data still useful when the variance is high?** Although actual data can vary significantly, trends are usually consistent. As long as the differences and trends remain consistent, the data remains valuable and useful.
* **Is the conversion mbox data sent to Analytics?** No. Target reports show performance based on the conversion mbox selected when defining the activity, but this conversion mbox data is not sent to Analytics, which has its own conversion variables as defined by your Analytics tagging implementation.

**Troubleshooting:**

* The differences and trends are inconsistent (when not using A4T): it could mean that something is set up incorrectly. Contact your account representative for assistance.

**Examples:**

* A redirect test set up in Target to split traffic 50/50 (or 25/25/25/25, and so forth), where user behavior might not be divided evenly when using A4T.
* A retailer's order confirm page that contains both a conversion mbox and an Analytics purchase event: where you expect identical data, data can differ due to the placement of these tags.
* Technical variances (when not using A4T), which are based on technical differences:
  * Target visitors must allow cookies and JavaScript.
  * 1st- and 3rd-party cookies are processed differently; as a result, data from these cookie types do not match.
  * Relative location of tags on pages and "leakage" caused by visitors who exit the page before it fully loads.
  * Time zone considerations.
  * Differences in which devices can be counted.
* Business variances (when not using A4T), which are based on business differences:
  * Differences between visitor and visit metrics.
  * Targeting on activities excludes some visitors.
  * A single mbox on multiple pages, counting visitors on each of those pages.
  * Activity priorities can include some visitors and exclude others on a page.
  * Visitors who have converted once can be counted again when they reenter the activity.
  * Analytics counts all conversions for all visits and visitors, but Target counts conversions only for those visits and visitors that are included in the activity.

**Personas:**

* **marketer:** Can see that variances of 15-20% are normal between Target and Analytics when not using A4T, even with similar data sets. Systems that count differently can result in much higher data variances, as much as 35-50%, and sometimes variances can be even higher. As long as the differences and trends remain consistent, the data remains valuable and useful. The page states that, when not using A4T, conversion mbox data is not sent to Analytics. Where: "FAQ".

**Onboarding:**

* **Level:** Intermediate

+++

<!-- ai-section-version: 1 | source-hash: 8064d923 -->
