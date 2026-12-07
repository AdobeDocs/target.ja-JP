---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** This page explains why Visit and Visitor counts can be inflated when Adobe Analytics is the reporting source for Adobe Target (A4T), what contributes to partial data, and how to minimize its effects.

**Intents:**

* Understand what changed on November 14, 2016 in how Adobe Analytics processes data for A4T customers
* Understand why Adobe excludes partial data
* Identify the causes of partial data
* Reduce partial data collection
* Find out how much partial data you have
* View historical trends without partial data by using a virtual report suite
* Know what the change means for Target reporting

**Glossary:**

* **A4T:** Adobe Analytics used as the reporting source for Adobe Target. *(product-specific)*
* **Partial data:** Data that Analytics records when the Target tag fires but the Analytics tag does not; sometimes called "unstitched hits". Adobe excludes all partial data. *(product-specific)*
* **Partial-data hits:** Hits with no Analytics page view, where the user did not remain on the page long enough to send an Analytics call but Target has a proper MCID.
* **Orphaned hits:** Hits where the user did not remain on the page long enough for an Analytics call and Target did not get a proper MCID. These hits represent customers that rarely return and they inflate visit and visitor counts inappropriately.
* **Stitching:** In most situations, a Target hit is stitched with an Analytics hit on a webpage when there is a consistent SDID in both the Target and Analytics call and an Experience Cloud ID (MCID) in the Analytics call on the same page.
* **Virtual report suite:** The page describes applying a segment to a virtual report suite so that the segment is always applied to your Analytics views; the page uses it to exclude partial-data hits and orphaned hits.
* **Partial Data report:** A report that you can retrieve by contacting Adobe Customer Care, intended to aid in debugging.

**Terminology:**

* Canonical name: Analytics for Target — Acronym: A4T — variants: "Analytics reporting for Target"
* Acronym: MCID = Experience Cloud ID
* Synonyms: "partial data" = "unstitched hits"
* Do not confuse: "partial-data hits" (Target has a proper MCID) ≠ "orphaned" hits (Target did not get a proper MCID)

**FAQ:**

* **What changed?** Adobe now includes the additional data collected by Analytics only when both the Target and Analytics tags have fired, instead of whenever a Target activity was active.
* **Why did Adobe make this change?** To ensure data consistency in Analytics: including partial data creates inconsistency with historical data from periods when there were no Target activities running, which can cause problems when analyzing trends over time.
* **Is the change retroactive?** No. It affects data only after the release date (November 14, 2016). To exclude inflated counts from historical reports, create a virtual report suite.
* **How can I see how much partial data I have?** This information is not available directly in Analytics. Contact Adobe Customer Care to retrieve a Partial Data report.
* **How can I view historical trends without partial data?** Adobe recommends that you create a segment to exclude partial data and apply it to a virtual report suite.
* **Are there valid reasons for keeping partial-data hits?** Yes. If these users come back to your site and view a page containing Analytics code, they are properly counted as returning visitors, and these hits would have been lost if you had only Analytics code on the page.

**Troubleshooting:**

* Inflated Visit and Visitor counts when Target activities are running: orphaned hits inflate visit and visitor counts. To minimize orphaned hits, create a virtual report suite that excludes those hits. To minimize partial-data hits, make your page load faster, update to the latest versions of the libraries, or create a virtual report suite that excludes those hits.
* Partial data from misaligned report suite IDs: the report suite specified during activity setup does not match the report suite on the page where the test is delivered, so the data cannot be reconciled on Analytics servers. Ensure that the report suite selected in Target is the same as the one on the pages where the activity is presented.
* Partial data from slow pages: Target calls are at the top of the page and Analytics calls are typically at the bottom, so a slow page increases the likelihood of a visitor leaving after the Target call fires but before the Analytics call. Slow pages can be especially problematic on mobile web sites.
* Partial data from page errors: JavaScript errors or other scenarios where each of the touch points (Experience Cloud ID service, Target, and Analytics) do not fire.
* Partial data from redirect offers in Target activity: for redirect offers in activities using A4T, the implementation must meet certain minimum requirements.
* Partial data from old versions of the libraries (appMeasurement.js, at.js, visitorAPI.js): ensure that the libraries are on A4T-compatible versions.
* Visits without any page views, with inflated visits and deflated page views per visit and time per visit: these result from partial-data hits.
* Possible decrease in new visitors and visits to live tests: Adobe does not process incoming partial data. Conversions and hits to other Analytics metrics will not change.

**Best practices:**

* Adobe recommends that you upgrade to these library versions (or newer): Experience Cloud Visitor ID Service visitorAPI.js version 2.3.0 or later; Adobe Analytics appMeasurement.js version 2.1; Adobe Target at.js version 0.9.6 or later (except version 1.1.0 if using redirect offers with A4T).
* Adobe recommends that you create a segment to exclude partial data when you want to adjust your historical metrics to match.

**Related pages:**

* Redirect offers in activities using A4T: Redirect Offers - A4T FAQ (c-integrating-target-with-mac/a4t/r-a4t-faq/a4t-faq-redirect-offers.md)
* Implementation requirements for the libraries: Before You Implement (c-integrating-target-with-mac/a4t/before-implement.md)
* Loading order of the implementation libraries: Analytics for Target Implementation (c-integrating-target-with-mac/a4t/a4timplementation.md)

**Personas:**

* **admin:** Can make sure the report suite selected in Target is the same as the one on the pages where the activity is presented. Where: "What are the best practices to reduce partial data?".
* **developer:** Can use a network analyzer or debugging tool to ensure that the `mboxMCSDID` parameter on Target calls matches the SDID parameter in the Analytics call. Can confirm that the libraries load in the correct order. Where: "What are the best practices to reduce partial data?".

**Onboarding:**

* **Level:** Intermediate, Experienced
* **First minimal step:** Ensure that the report suite selected in Target is the same as the one on the pages where the activity is presented.
* **Next:** For the minimum requirements for redirect offers in activities using A4T: Redirect Offers - A4T FAQ (c-integrating-target-with-mac/a4t/r-a4t-faq/a4t-faq-redirect-offers.md); For the implementation requirements for the libraries: Before You Implement (c-integrating-target-with-mac/a4t/before-implement.md)

+++

<!-- ai-section-version: 1 | source-hash: 529d0eab -->
