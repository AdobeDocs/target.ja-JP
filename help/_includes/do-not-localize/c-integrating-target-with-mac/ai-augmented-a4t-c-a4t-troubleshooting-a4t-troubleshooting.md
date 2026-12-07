---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** This page describes common issues encountered with Analytics for Target (A4T), with the cause or the checks to perform for each one.

**Intents:**

* Find out why activities are listed as "unspecified" in Analytics.
* Understand why an "Unspecified" row with many events appears in A4T activity reports.
* Check the permissions and access needed when Analytics segments do not appear in Target.
* Find out why a required report suite does not display.
* Check the supplemental data IDs when reports show less data than expected.
* Understand why bounce rates, bounces and exits metrics appear as positives in reports.

**Glossary:**

* **A4T:** Analytics for Target, the use of Adobe Analytics as the reporting source for Adobe Target. *(product-specific)*
* **Analytics for Target dimension:** The dimension by which the "unspecified" row can be broken down to check whether activity IDs are listed. *(product-specific)*
* **Supplemental data ID:** The ID that must match in the Target and Analytics calls. In at.js 1.x it is the `mboxMCSDID` parameter in the Target call and the `sdid` parameter in the Analytics call. *(product-specific)*
* **Adobe Experience Platform Debugger:** The tool the page names as the easiest way to examine the supplemental ID. *(product-specific)*

**Guardrails:**

* Lift and confidence details are not available in Analytics. They are available in the Target reports.

**Prerequisites and permissions:**

* Membership in the Web Services Access group in Adobe Analytics, to be able to use Analytics as the reporting source for Target.
* Membership in one or more Experience Cloud groups that have access to Analytics and Target.
* Analytics and Target appear in the Marketing Apps section of the left navigation.

**Terminology:**

* Canonical name: Analytics for Target — Acronym: A4T — variants: Analytics as the reporting source for Target

**FAQ:**

* **Why are activities listed as "unspecified" in Analytics?** Classification in Target has not fully processed, the report suite does not contain any data yet, or the classification call from Target to Analytics failed.
* **Is data lost when it is listed as "unspecified"?** No data is lost. The data is properly assigned to the appropriate activity or experience after the classification runs.
* **Why does an Unspecified row with many events appear in an A4T activity report?** It appears when a common metric that is not Target-specific is chosen, for example Page Views, Visits or Unique Visitors. The row includes all the page views, visits and unique visitors that are not associated with Target activities.
* **Where can lift and confidence be viewed?** They are available in the Target reports, not in Analytics.
* **Why does a required report suite not display?** The list in Target Standard/Premium contains only report suites configured for Analytics as the reporting source for Target (A4T).
* **Why do bounce rates, bounces and exits metrics appear as positives?** This is a known issue. Although these metrics are negative, the lift is shown as if they were positive in the Target reports.

**Troubleshooting:**

* **Activities are listed as "unspecified" in Analytics:** Causes: Classification in Target has not fully processed (classification generally takes from 24 through 72 hours after the first save); the report suite does not contain any data, but Target has tried to classify hits (Target cannot classify data until the first hit occurs, so ensure that the report suite has had at least one hit); or the classification call from Target to Analytics failed (contact Customer Care). If the "unspecified" row is broken down by the Analytics for Target dimension and it lists no activity IDs, everything is classified properly. If activity IDs are listed, a classification issue is indicated. Data sometimes displays correctly in reports, but then reverts to "unspecified" because a new activity was added that has not completed classification.
* **An "Unspecified" row with many events in A4T activity reports:** This is expected with metrics that are not Target-specific. The row has no Target-associated information (for example, no visitors, visits or impressions). When a Target-specific metric is chosen in the report, the Unspecified row does not display. The only way to avoid the row in the report altogether is to set a Target call on every request sent from that page, which is not common or necessary.
* **Activities do not appear in Analytics reports:** Check: A4T activities require an Analytics tracking server to be specified. A tracking server does not need to be specified during activity creation with at.js version 0.9.1 (or later). The at.js library automatically sends tracking server values to Target, so the Tracking Server field on the Goals & Settings page can be left empty during activity creation.
* **Analytics segments do not appear in Target:** Check the permissions and the access to Analytics and Target (see Prerequisites and permissions).
* **The required report suite does not display:** When multiple reporting sources are used, the report suites must also be present in the default reporting source set in Target. If they are not, the report suites do not display. If the report suite is still not listed, contact Client Care to get it enabled.
* **Less data in reports than expected:** Check: the supplemental data IDs must match in the Target and Analytics calls. Review the implementation, especially on pages where visitors qualify for experiences, and ensure that they match. With at.js 2.x, the supplemental ID is returned in the HTTP header as the value for `experienceCloud.analytics.supplementalDataId` in the Target call, and it is contained in the `sdid` parameter in the Analytics call. If there is no supplemental data ID in the Target call, confirm that the VisitorAPI.js file is loaded before at.js. If there is no supplemental data ID in the Analytics call, confirm that the Target call fires before the Analytics call.
* **Bounce rates, bounces and exits metrics appear as positives in reports:** Be aware of these and similar metrics, and of whether an increase or a decrease is preferable, when making decisions based on the reports.

**Examples:**

* Bounce rate: even though a lower bounce rate is the aim, a higher bounce rate is shown as the winner with the highest lift in the Target reports.

**Related pages:**

* Setting up the tracking server correctly when activities do not appear in Analytics reports: Use an Analytics tracking server (c-integrating-target-with-mac/a4t/analytics-tracking-server.md)
* Permissions needed when Analytics segments do not appear in Target: Permissions for A4T (c-integrating-target-with-mac/a4t/account-reqs.md)
* Implementation details when there is less data in reports than expected: Analytics for Target Implementation (c-integrating-target-with-mac/a4t/a4timplementation.md)

**Personas:**

* **admin:** Can check the permissions and access needed when Analytics segments do not appear in Target. These are membership in the Web Services Access group in Adobe Analytics and membership in one or more Experience Cloud groups with access to Analytics and Target. Make sure that Analytics and Target appear in the Marketing Apps section of the left navigation. Can also contact Client Care to get a report suite enabled when it is still not listed. The page states that lift and confidence details are not available in Analytics, only in the Target reports. Where: "Prerequisites and permissions".
* **developer:** Can check that the supplemental data IDs match in the Target and Analytics calls: `mboxMCSDID` and `sdid` with at.js 1.x, or `experienceCloud.analytics.supplementalDataId` in the HTTP header and `sdid` with at.js 2.x. Can confirm that VisitorAPI.js is loaded before at.js and that the Target call fires before the Analytics call. Where: "Troubleshooting".

**Onboarding:**

* **Level:** Intermediate, Experienced
* **First minimal step:** Expand the issue that matches the symptom, for example Activities are listed as "unspecified" in Analytics, and review its cause or the checks to perform.
* **Success check:** If the "unspecified" row is broken down by the Analytics for Target dimension and it lists no activity IDs, everything is classified properly.
* **Next:** When activities do not appear in Analytics reports: Use an Analytics tracking server (c-integrating-target-with-mac/a4t/analytics-tracking-server.md); When Analytics segments do not appear in Target: Permissions for A4T (c-integrating-target-with-mac/a4t/account-reqs.md)

+++

<!-- ai-section-version: 1 | source-hash: 8f296ea1 -->
