---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** This page describes the implementation requirements for Analytics for Target (A4T) with at.js and what to consider before implementing it, such as latency, the supplemental ID, and shared audiences.

**Intents:**

* Identify the library versions required for A4T, with or without redirect offers.
* Understand what changes in the data collection process when Adobe Analytics is the reporting source for Adobe Target.
* Understand the extra latency in Analytics after the integration is enabled.
* Understand the supplemental ID and why Target calls need a corresponding Analytics hit.
* Understand what requesting Shared Audiences in the provisioning form enables.

**Glossary:**

* **Analytics for Target (A4T)** *(product-specific)*: the integration that enables Adobe Analytics as the reporting source for Adobe Target.
* **Supplemental data ID** (`sdid` parameter) *(product-specific)*: an ID contained in hits that hold data from Analytics and Target. It can be seen in the Adobe Experience Cloud Debugger.
* **Visitor ID service** *(product-specific)*: creates a shared Visitor ID across the Adobe Experience Cloud. It does not replace the Target mboxPC id or the Audience Manager UUID, but it does replace the way Analytics identifies new visitors.
* **Shared Audiences** *(product-specific)*: an option of the Marketing Cloud Integrations Provisioning Form that enables Target and Adobe Audience Manager (AAM) to share information, in this case audiences.

**Guardrails:**

* The Target team maintains only two versions of at.js: the current version and the second-latest version.
* After the integration is enabled, Analytics has an extra 5-10 minutes of latency. The increase starts after the Experience Cloud visitor ID service is implemented, even if the integration is not fully implemented.
* For live stream, real-time reports and API requests, and current data for traffic variables, only hits with a supplemental data ID are delayed.
* For current data on conversion metrics, finalized data, and data feeds, all hits are delayed an extra 5-7 minutes.
* All Target calls used by an A4T activity to deliver content or record the goal metric must have a corresponding Analytics hit that shares the supplemental ID.
* The provisioning process can take up to five business days.
* The integration between Target and AAM comes with extra costs: you are billed for each Target call in AAM.

**Prerequisites and permissions:**

* Request that your account is provisioned for the integration with the Marketing Cloud Integrations Provisioning Form before you begin using A4T.
* Without redirect offers: Experience Cloud Visitor ID Service visitorAPI.js version 1.8.0, Adobe Target at.js version 0.9.1, Adobe Analytics appMeasurement.js version 1.7.0 (or newer).
* With redirect offers: Experience Cloud Visitor ID Service visitorAPI.js version 2.3.0, Adobe Target at.js version 1.6.2, Adobe Analytics appMeasurement.js version 2.1 (or newer).
* The Visitor ID service must execute before the Analytics and Target page code: make sure that `VisitorAPI.js` appears above the tags for all other Experience Cloud solutions.

**Applicability:**

* Applies: this page covers at.js implementations only.
* Does not apply: this page does not cover implementing A4T with the Adobe Experience Platform Web SDK.

**Terminology:**

* Canonical name: Analytics for Target
* Acronym: A4T (Analytics for Target)
* Acronym: AAM (Adobe Audience Manager)
* Variants: Visitor ID service = Experience Cloud Visitor ID Service; Platform Web SDK = Adobe Experience Platform Web SDK

**FAQ:**

* **Which versions are needed for A4T if I do not use redirect offers?** visitorAPI.js 1.8.0, at.js 0.9.1 and appMeasurement.js 1.7.0 (or newer).
* **Which versions are needed to use redirect offers with A4T?** visitorAPI.js 2.3.0, at.js 1.6.2 and appMeasurement.js 2.1 (or newer).
* **Are my existing activities impacted?** No. The integration is enabled on new activities when you select to use Analytics as the reporting source, and existing activities are not impacted after you make the implementation changes.
* **How much latency does the integration add?** An extra 5-10 minutes in Analytics.
* **Is Target visitor profile data lost when I upgrade to the Visitor ID service?** No, because the Target mboxPCid remains intact, no Target visitor profile data is lost.

**Examples:**

* Supplemental data ID in the Adobe Experience Cloud Debugger: `sdid=2F3C18E511F618CC-45F83E994AEE93A0`.

**Best practices:**

* It is a good idea to read through the whole setup process before implementing.
* Upgrade at.js as necessary to run a supported version.
* When troubleshooting, confirm that the supplemental ID is present on Analytics hits.

**Related pages:**

* For download and deployment instructions of the library versions: Analytics for Target Implementation (c-integrating-target-with-mac/a4t/a4timplementation.md)
* For controlling when and how Target analytics data is sent to Analytics: Step 7: Reference at.js on all site pages (c-integrating-target-with-mac/a4t/a4timplementation.md)
* For troubleshooting A4T: troubleshooting (c-integrating-target-with-mac/a4t/c-a4t-troubleshooting/a4t-troubleshooting.md)

**Personas:**

* **admin:** Can request that the account is provisioned for the integration with the Marketing Cloud Integrations Provisioning Form. The page states that you must request provisioning before you can begin using A4T. Where: "Implementation requirements".
* **developer:** Can implement visitorAPI.js 1.8.0, at.js 0.9.1 and appMeasurement.js 1.7.0 (or newer) without redirect offers, or visitorAPI.js 2.3.0, at.js 1.6.2 and appMeasurement.js 2.1 (or newer) with redirect offers. The page states that at.js 1.8.0+ and at.js 2.x+ no longer work with Visitor API versions older than 2.5.0 for passing AAM parameters. Where: "Implementation requirements".

**Onboarding:**

* **Level:** Intermediate, Experienced
* **First minimal step:** Request that your account is provisioned for the integration with the Marketing Cloud Integrations Provisioning Form.
* **Success check:** Hits that contain data from Analytics and Target contain a supplemental data ID, which you can see in the Adobe Experience Cloud Debugger as the sdid parameter.
* **Next:** You need download and deployment instructions for the library versions: Analytics for Target Implementation (c-integrating-target-with-mac/a4t/a4timplementation.md); You are troubleshooting and need to confirm the supplemental ID is present: troubleshooting (c-integrating-target-with-mac/a4t/c-a4t-troubleshooting/a4t-troubleshooting.md)

+++

<!-- ai-section-version: 1 | source-hash: a7b85466 -->
