---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** This page covers common issues encountered when using Adobe Analytics as the reporting source for Adobe Target (A4T), with the documented causes and what to check.

**Intents:**

* Understand why activities are listed as "unspecified" in Analytics.
* Understand why an "Unspecified" events row appears in A4T activity reports.
* Check that the Analytics tracking server, permissions and report suites are set up so that activities and segments appear.
* Check that supplemental data IDs match in the Target and Analytics calls when reports show less data than expected.
* Know which reporting metrics are not available in Analytics or are shown with a known issue.

**Glossary:**

* **"Unspecified" row:** a row in A4T Activity reports.
* **Supplemental data ID:** in at.js 1.x, `mboxMCSDID` in the Target call and `sdid` in the Analytics call; in at.js 2.x, `experienceCloud.analytics.supplementalDataId` in the HTTP header of the Target call and `sdid` in the Analytics call. *(product-specific)*

**Prerequisites and permissions:**

* Make sure you have the right permissions before you start creating A4T activities:
  * Belong to the Web Services Access group in Adobe Analytics to be able to use Analytics as the reporting source for Target.
  * Be a member of one or more Experience Cloud groups that have access to Analytics and Target.
  * Verify that Analytics and Target appear in the Marketing Apps section of the left navigation.

**Terminology:**

* Canonical name: Analytics for Target — Acronym: A4T (Adobe Analytics as the reporting source for Adobe Target)

**FAQ:**

* **Why are my activities listed as "unspecified" in Analytics?** Classification in Target has not fully processed (generally 24 through 72 hours after the first save), the report suite does not contain any data but Target has tried to classify hits (Target cannot classify data until the first hit occurs), or the classification call from Target to Analytics failed.
* **Is data lost when it is listed as "unspecified"?** No data is lost when listed as "unspecified." The data is properly assigned to the appropriate activity or experience after the classification runs.
* **Do I need to specify a tracking server when creating an activity?** Not if you are using at.js version 0.9.1 (or later), because the at.js library automatically sends tracking server values to Target. You can leave the Tracking Server field empty on the Goals & Settings page.
* **Where can I see lift and confidence?** Lift and confidence details are not available in Analytics. They are available in the Target reports.
* **How can I examine the supplemental ID?** The easiest way is by using the Adobe Experience Platform Debugger.

**Troubleshooting:**

* **Activities do not show data in Analytics, but are instead listed as "unspecified."**
  * Classification in Target has not fully processed: classification generally takes from 24 through 72 hours to classify reports after the first save.
  * The report suite does not contain any data, but Target has tried to classify hits: Target cannot classify data until the first hit occurs. Ensure that the report suite has had at least one hit.
  * The classification call from Target to Analytics failed: contact Customer Care for assistance.
  * Data can display correctly in reports and then revert to "unspecified" because a new activity was added that has not completed classification.
  * Check: when you break down the "unspecified" row by the "Analytics for Target" dimension and it contains no activity ids, everything is classified properly. If activity ids are listed there, it serves as an indication for a classification issue.
* **A4T Activity reports include a row with many "unspecified" events.** An "Unspecified" events row can be shown depending on the metric used. It displays if you choose a common metric that is not Target-specific, and it has no Target-associated information (for example, no visitors, visits, or impressions). If you choose a Target-specific metric, the "Unspecified" row does not display. The only way to avoid having it in the report altogether is to set a Target call on every request sent from that page, which is not common or necessary.
* **Estimated lift in revenue metric does not show correct data.** Lift and confidence details are not available in Analytics. They are available in the Target reports.
* **Activities do not appear in Analytics reports.** A4T activities require an analytics tracking server to be specified. Make sure that your Analytics Tracking Server is set up correctly. A tracking server does not need to be specified during activity creation if you are using at.js version 0.9.1 (or later).
* **My Analytics segments do not appear in Target.** Make sure you have the right permissions before you start creating A4T activities (see Prerequisites and permissions).
* **Bounce rates, bounces, and exits metrics appear as positives in reports.** This is a known issue. Although these metrics are negative, the lift is shown as if they were positive in the Target reports: the higher bounce rate is shown as the winner with highest lift. Be aware of these and similar metrics, and whether you would prefer to decrease or increase the numbers, when making decisions based on your reports.
* **The report suite I need does not display.** The list of report suites in Target Standard/Premium is the list of report suites that have been configured for Analytics as the reporting source for Target (A4T), so you might not see every report suite that you have. If you are using multiple reporting sources, the report suites must be present in the default reporting source set in Target as well, otherwise they do not display. If you still do not see the report suite, contact Client Care to get it enabled.
* **I am not seeing as much data in reports as expected.** Review your implementation, especially on pages where your visitors qualify for experiences, and ensure that the supplemental data IDs match in the Target and Analytics calls. If there is no supplemental data ID in the Target call, confirm that the VisitorAPI.js file is loaded before at.js. If there is no supplemental data ID in the Analytics call, confirm that the Target call fires before the Analytics call.

**Related pages:**

* To set up the Analytics tracking server for A4T activities: Using an Analytics Tracking Server (c-integrating-target-with-mac/a4t/analytics-tracking-server.md)
* To review the implementation when reports show less data than expected: Analytics for Target Implementation (c-integrating-target-with-mac/a4t/a4timplementation.md)

**Personas:**

* **admin:** Can make sure that the Analytics Tracking Server is set up correctly. The page states that A4T activities require an analytics tracking server to be specified, and that you do not need to specify one during activity creation if you are using at.js version 0.9.1 (or later). Where: "Activities do not appear in Analytics reports.".
* **developer:** Can check that the supplemental data IDs match in the Target and Analytics calls. If there is no supplemental data ID in the Target call, can confirm that VisitorAPI.js is loaded before at.js. Where: "Troubleshooting".

**Onboarding:**

* **Level:** Intermediate, Experienced
* **First minimal step:** If you are not seeing as much data in reports as expected, review your implementation, especially on pages where your visitors qualify for experiences, and ensure that the supplemental data IDs match in the Target and Analytics calls.

+++

<!-- ai-section-version: 1 | source-hash: 2ba64785 -->
