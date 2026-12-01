---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** Explains how to minimize the effects of inflated Visit and Visitor counts when using Adobe Analytics as the reporting source for Adobe Target (Analytics for Target, A4T), including what partial data is, what contributes to it, and how to reduce it.

**Intents:**

* Understand what changed in how Adobe Analytics processes data for A4T on November 14, 2016, and why.
* Identify the causes of partial data.
* Reduce partial data collection.
* Get a Partial Data report to see how much partial data you have.
* View historical trends without partial data by using a virtual report suite.

**Glossary:**

* **Partial data** (also called "unstitched hits"): data that Analytics records when the Target tag fires but the Analytics tag does not. *(product-specific)*
* **Partial-data hits:** hits with no Analytics page view, which result when users do not remain on a page long enough to send an Analytics call but Target has a proper MCID. *(product-specific)*
* **Orphaned hits:** hits that Adobe defines as "orphaned", where users do not remain on the page long enough for an Analytics call and Target did not get a proper MCID. *(product-specific)*

**Terminology:**

* Canonical name: Analytics for Target
* Acronym: A4T (Analytics for Target)
* Acronym: MCID (Experience Cloud ID)
* Synonyms: "partial data" = "unstitched hits"

**FAQ:**

* **What changed on November 14, 2016?** Adobe Analytics changed the way some data is processed for customers using A4T. Previously, Adobe included the additional data collected by Analytics whenever a Target activity was active. Going forward, Adobe includes this additional data only when both the Target and Analytics tags have fired.
* **Why did Adobe make this change?** To ensure data consistency in Analytics, Adobe excludes all partial data, because including it creates inconsistency with historical data from periods when no Target activities were running, which can cause problems when analyzing trends over time.
* **Is the change retroactive?** No. This processing change affects data only after the release date (November 14, 2016). If your historical reports show inflated counts and you want to exclude them, you can create a virtual report suite.
* **What contributes to partial data?** The identified causes are misaligned report suite IDs (implementation), slow pages (especially on mobile web sites), page errors, redirect offers in a Target activity, and old versions of the libraries.
* **How can I see how much partial data I have?** This information is not available directly in Analytics. You can contact Adobe Customer Care to retrieve a Partial Data report, which is intended to aid in debugging.
* **What does this mean for my Target reporting?** You might see a decrease in new visitors and visits to live tests because Adobe does not process incoming partial data. Conversions and hits to other Analytics metrics will not change.

**Examples:**

* Segment definition to specify when creating the virtual report suite that excludes partial-data hits (configuration labeled Show Hit on the page): Analytics for Target: Exists, And Page Views: Does not exist, And Custom Link Instances: Does not exist, And Download Link Instances: Does not exist, And Exit Link Instances: Does not exist.

**Best practices:**

* Ensure that the report suite selected in Target is the same as the one on the pages where the activity is presented.
* Ensure that the visitorAPI.js, appMeasurement.js, and at.js libraries are on A4T-compatible versions. Adobe recommends upgrading to these versions (or newer): visitorAPI.js version 2.3.0 or later, appMeasurement.js version 2.1, and at.js version 0.9.6 or later (except version 1.1.0 if using redirect offers with A4T).
* Ensure that the SDID is getting set on all Target and Analytics calls leaving the page and that they match. Use a network analyzer or debugging tool to ensure that the `mboxMCSDID` parameter on Target calls matches the SDID parameter in the Analytics call.
* Confirm that the implementation libraries load in the correct order on your sites.
* To adjust historical metrics, Adobe recommends that you create a segment to exclude partial data.

**Related pages:**

* Redirect offers in activities using A4T (minimum implementation requirements and important information): Redirect Offers - A4T FAQ (c-integrating-target-with-mac/a4t/r-a4t-faq/a4t-faq-redirect-offers.md)
* Implementation requirements for the libraries: Before You Implement (c-integrating-target-with-mac/a4t/before-implement.md)
* Loading order of the implementation libraries: Analytics for Target Implementation (c-integrating-target-with-mac/a4t/a4timplementation.md)

**Personas:**

* **admin:** Can ensure that the report suite selected in Target is the same as the one on the pages where the activity is presented. Can also confirm that the implementation libraries load in the correct order on the sites, to reduce partial data collection. Where: "What are the best practices to reduce partial data?".
* **developer:** Can ensure that the SDID is getting set on all Target and Analytics calls leaving the page and that they match. Can use a network analyzer or debugging tool to ensure that the `mboxMCSDID` parameter on Target calls matches the SDID parameter in the Analytics call. Can also ensure that the visitorAPI.js, appMeasurement.js, and at.js libraries are on A4T-compatible versions. Where: "What are the best practices to reduce partial data?".

**Onboarding:**

* **Level:** Intermediate, Experienced
* **First minimal step:** Ensure that the report suite selected in Target is the same as the one on the pages where the activity is presented.
* **Next:** To learn about implementation requirements for the libraries: Before You Implement (c-integrating-target-with-mac/a4t/before-implement.md); To confirm the implementation libraries load in the correct order: Analytics for Target Implementation (c-integrating-target-with-mac/a4t/a4timplementation.md)

+++

<!-- ai-section-version: 1 | source-hash: 70458e4a -->
