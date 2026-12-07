---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** The page lists the steps to implement Analytics for Target (A4T), with Adobe Analytics as the reporting source for Adobe Target, with the Adobe Experience Platform Web SDK or with at.js.

**Intents:**

* Identify the implementation steps for a site that uses the Adobe Experience Platform Web SDK.
* Identify the implementation steps for a site that uses at.js.
* Choose between sending the analytics payload for every request (global setting) and for a single call (on demand) with at.js.
* Validate the implementation by comparing the `mboxMCSDID` and `sdid` parameter values.
* Enable the reporting options in the Target UI.

**Glossary:**

* **Analytics for Target (A4T)** *(product-specific)*: The integration that implements Adobe Analytics as the reporting source for Adobe Target.
* **Adobe Experience Platform Web SDK** (also called Platform Web SDK): One of the two ways to implement A4T. The SDK delivers Target experiences and applies Analytics for tracking and analysis purposes.
* **at.js**: The other way to implement A4T.
* **Experience Cloud Visitor ID service**: The service that identifies users across Adobe Experience Cloud solutions.
* **SDID**: The value passed from the page that, by default, stitches the Target and Analytics requests together automatically in the backend.
* **analyticsLogging**: The setting set to `client_side` to opt out of the default stitching and to return an analytics payload.
* **Select per activity**: A reporting option that allows a choice between Target and Analytics when each activity is created.
* **Adobe Analytics** (reporting option): A reporting option that sets Analytics as the reporting source for all activities that are created.

**Guardrails:**

* VisitorAPI.js must be loaded before at.js. When an existing at.js file is updated, verify the load order.
* The Visitor ID service, AppMeasurement for JavaScript and at.js files must be hosted on a web server that is accessible to all pages of the site.
* Versions of at.js below 2.1 do not support the approaches that opt out of the default stitching.
* The matching of the `mboxMCSDID` and `sdid` parameter values is required for A4T to function correctly.
* For Auto-Allocate and Auto-Target activities, the sessionId must also be forwarded with the analytics payload.

**Prerequisites and permissions:**

* The account must be provisioned for Analytics and Target before A4T is implemented with the Platform Web SDK.
* With at.js, the account must be provisioned after Analytics is implemented as the reporting source for Target.
* The user account requirements must be met before an activity based on Analytics can be created in Target.
* Platform Web SDK: an Edge configuration created in Adobe Experience Platform with the edge configuration tool.
* at.js: the required version of the Experience Cloud Visitor ID, of appMeasurement.js and of at.js, with at.js downloaded and updated using the production account.

**Terminology:**

* Canonical name: Analytics for Target — Acronym: A4T
* Canonical name: Adobe Experience Platform Web SDK — variants: Platform Web SDK
* Canonical name: Adobe Target — Acronym: AT
* Do not confuse: "analyticsLogging = client_side" via `window.targetGlobalSettings` (global setting, payload returned for every request) ≠ `analyticsLogging: "client_side"` passed to `getOffers()` (on demand, payload returned for this call only)

**FAQ:**

* **Which implementation paths does the page cover?** The Adobe Experience Platform Web SDK and at.js.
* **Where do I enable the reporting options?** In the Target UI, select Administration > Reporting, then choose either Select per activity or Adobe Analytics.
* **What is the difference between the global setting and the on-demand approach?** With the global setting, every call made by at.js sends `analyticsLogging: "client_side"` and an analytics payload is returned for every request. With `getOffers()`, the payload is returned for this call only, and the Target backend does not forward it to Analytics.
* **How can the analytics payload be forwarded to Analytics?** Via the Data Insertion API.
* **How do I validate the at.js implementation?** Load the pages and confirm that the `mboxMCSDID` parameter values in Target calls match the `sdid` parameter value in the Analytics page-view call.
* **Can the previous integration code be removed?** Yes, this step is optional. Any code deployed for a previous SC to T&T integration can be removed, including `mboxLoadSCPlugin`.

**Examples:**

* Global setting with at.js: `window.targetGlobalSettings = { analyticsLogging: "client_side" };` returns a payload of the form `"analytics": { "payload": { "pe": "tnt", "tnta": "..." } }` for every request.
* On-demand with at.js: call `adobe.target.getOffers()` with `analyticsLogging: "client_side"` (passed as `logging: "client_side"` under `experienceCloud.analytics` in the request) to return the analytics payload for this call only.

**Best practices:**

* Adobe recommends removing the previous integration to simplify the implementation and to eliminate the need to sort out discrepancies between the systems.
* Confirming that the `mboxMCSDID` and `sdid` values match is especially important in Single Page Applications (SPAs), where the order of calls is not always predictable.

**Related pages:**

* Setting up the user permissions before an activity based on Analytics can be created: User permission requirements (c-integrating-target-with-mac/a4t/account-reqs.md)
* Required library versions for an at.js implementation: Implementation requirements (c-integrating-target-with-mac/a4t/before-implement.md)

**Personas:**

* **admin:** Can request provisioning for Analytics and Target, set up the user permissions, and enable the reporting options in the Target UI by selecting Administration > Reporting, then choosing either Select per activity or Adobe Analytics. Select per activity allows a choice between Target and Analytics when each activity is created, and Adobe Analytics sets Analytics as the reporting source for all activities that are created. The page states that the user account requirements must be met before an activity based on Analytics can be created in Target. Where: "Implementation steps for the Adobe Experience Platform Web SDK".
* **developer:** Can implement A4T with the Platform Web SDK or with at.js. With at.js, can implement the Experience Cloud Visitor ID service, update AppMeasurement for JavaScript, and host and reference at.js below VisitorAPI.js. Can send the analytics payload with analyticsLogging set to client_side, either globally through `window.targetGlobalSettings` or for a single call with getOffers(). Can forward the payload to Analytics via the Data Insertion API and confirm that the mboxMCSDID values match the sdid parameter value. The page states that versions of at.js below 2.1 do not support the approaches that opt out of the default stitching. Where: "Implementation steps for at.js".

**Onboarding:**

* **Level:** Intermediate, Experienced
* **First minimal step:** Request provisioning for Analytics and Target by using the form linked on the page.
* **Success check:** After the JavaScript libraries are updated, load the pages and confirm that the mboxMCSDID parameter values in Target calls match the sdid parameter value in the Analytics page-view call.
* **Previous:** Before an activity based on Analytics can be created in Target, the user account requirements must be met: User permission requirements (c-integrating-target-with-mac/a4t/account-reqs.md); To find the required library versions for an at.js implementation: Implementation requirements (c-integrating-target-with-mac/a4t/before-implement.md)

+++

<!-- ai-section-version: 1 | source-hash: 0c8320c2 -->
