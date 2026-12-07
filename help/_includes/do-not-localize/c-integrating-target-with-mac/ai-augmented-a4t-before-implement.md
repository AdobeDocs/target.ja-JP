---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** This page lists the library versions, the provisioning step and the data collection changes to review before implementing Analytics for Target (A4T) with at.js.

**Intents:**

* Find the minimum library versions that A4T requires, with and without redirect offers.
* Request provisioning for the account, including the Shared Audiences option.
* Assess the impact of A4T on visitor identification, Analytics latency and the supplemental ID.
* Decide whether to use the integration and assess its impact on reporting processes.
* Find where to read more about controlling when and how Target analytics data is sent to Analytics.

**Glossary:**

* **Analytics for Target (A4T)** *(product-specific)*: the integration that enables Adobe Analytics as the reporting source for Adobe Target.
* **Visitor ID service** *(product-specific)*: creates a shared Visitor ID across the Adobe Experience Cloud and replaces the way Analytics identifies new visitors.
* **Supplemental data ID (`sdid`)** *(product-specific)*: an ID carried by hits that contain data from both Analytics and Target, visible in the Adobe Experience Cloud Debugger as the `sdid` parameter.
* **Shared Audiences** *(product-specific)*: an option of the provisioning form that enables Target and Adobe Audience Manager (AAM) to share information, in this case audiences.
* **Provisioning**: the step, requested through the Marketing Cloud Integrations Provisioning Form, after which the account is provisioned for the integration.

**Guardrails:**

* The A4T integration requires the following library versions, or newer versions.
  * Experience Cloud Visitor ID Service (visitorAPI.js): 1.8.0 without redirect offers, 2.3.0 with redirect offers.
  * Adobe Target (at.js): 0.9.1 without redirect offers, 1.6.2 with redirect offers. The page states that these are the minimum at.js versions needed to implement A4T.
  * Adobe Analytics (appMeasurement.js): 1.7.0 without redirect offers, 2.1 with redirect offers.
* at.js 1.8.0+ and at.js 2.x+ no longer work with Visitor API versions older than 2.5.0 for passing Adobe Audience Manager (AAM) parameters.
* The Target team maintains only two versions of at.js: the current version and the second-latest version. Upgrade at.js as necessary to run a supported version.
* The Visitor ID service must execute before the Analytics and Target page code. Make sure that `VisitorAPI.js` appears above the tags for all other Experience Cloud solutions.
* For A4T to work properly, every Target call that an A4T activity uses to deliver content or record the goal metric must have a corresponding Analytics hit that shares the supplemental ID.
* After the integration is enabled, Analytics latency increases by an extra 5-10 minutes. The increase is reflected in all Analytics services and tools, including live stream and real-time reporting.
  * For live stream, real-time reports and API requests, and current data for traffic variables, only hits with a supplemental data ID are delayed.
  * For current data on conversion metrics, finalized data and data feeds, all hits are delayed by an extra 5-7 minutes.
  * The latency increase starts after the Experience Cloud Visitor ID service is implemented, even if the integration is not fully implemented.
* The integration between Target and AAM through Shared Audiences comes with extra costs. Each Target call in AAM is billed.

**Prerequisites and permissions:**

* The account must be provisioned for the integration before A4T can be used. To request provisioning, use the Marketing Cloud Integrations Provisioning Form. The provisioning process can take up to five business days.

**Applicability:**

* Applies: at.js implementations only.
* Does not apply: implementations with the Adobe Experience Platform Web SDK. The page points to a separate page about Adobe Analytics for Target (A4T) logging in the Experience Platform Web SDK.
* Applies: new activities, when Analytics is selected as the reporting source. Existing activities are not affected after the implementation changes described on this page are made.

**Terminology:**

* Canonical name: Analytics for Target — Acronym: A4T
* Acronym: AAM = Adobe Audience Manager
* Synonyms: "supplemental ID" = "supplemental data ID"; "Visitor ID service" = "Experience Cloud Visitor ID Service"; "Adobe Experience Platform Web SDK" = "Platform Web SDK"; "mboxPC id" = "mboxPCid"
* Variants: `VisitorAPI.js` and visitorAPI.js (file names of the Visitor ID service library)
* Do not confuse: "Visitor ID service" ≠ "Target mboxPC id" or "Audience Manager UUID" (the Visitor ID service does not replace the Target mboxPC id or the Audience Manager UUID; it replaces the way Analytics identifies new visitors)

**FAQ:**

* **Which library versions does A4T require?** The integration requires the versions listed on the page, or newer versions. The versions depend on whether redirect offers are used with A4T.
* **Does the page apply to the Platform Web SDK?** No. The page applies to at.js implementations only.
* **How long does provisioning take?** The provisioning process can take up to five business days.
* **Are existing activities affected?** The integration is enabled on new activities when Analytics is selected as the reporting source. Existing activities are not affected after the implementation changes described on this page are made.
* **Does the Visitor ID service replace the Target mboxPC id?** No. It does not replace the Target mboxPC id or the Audience Manager UUID, and no Target visitor profile data is lost when upgrading to the Visitor ID service.
* **How much latency does the integration add?** Analytics latency increases by an extra 5-10 minutes after the integration is enabled.

**Examples:**

* Supplemental data ID shown in the Adobe Experience Cloud Debugger: `sdid=2F3C18E511F618CC-45F83E994AEE93A0`.


**Best practices:**

* Reading through the whole process before implementing is advisable (recommended).

**Related pages:**

* Download and deployment instructions for the libraries: Analytics for Target Implementation (c-integrating-target-with-mac/a4t/a4timplementation.md)
* More control over when and how analytics data related to Target is sent to Analytics: Implementation steps for at.js (c-integrating-target-with-mac/a4t/a4timplementation.md)
* Confirming that the supplemental ID is present on Analytics hits: troubleshooting (c-integrating-target-with-mac/a4t/c-a4t-troubleshooting/a4t-troubleshooting.md)

**Personas:**

* **admin:** Can request provisioning of the account for the integration with the Marketing Cloud Integrations Provisioning Form, including the Shared Audiences option, and review the Analytics latency increase of an extra 5-10 minutes. The page states that provisioning can take up to five business days and that each Target call in AAM is billed. Where: "Provisioning".
* **developer:** Can check the minimum library versions for A4T, such as at.js 0.9.1 without redirect offers and 1.6.2 with redirect offers. This persona can also confirm that the supplemental ID is present on Analytics hits as the `sdid` parameter in the Adobe Experience Cloud Debugger. Where: "Implementation requirements".

**Onboarding:**

* **Level:** Intermediate, Experienced
* **First minimal step:** Request provisioning of the account for the integration by using the Marketing Cloud Integrations Provisioning Form.
* **Success check:** The account is provisioned for the integration, and the supplemental ID, shown as the sdid parameter in the Adobe Experience Cloud Debugger, is present on Analytics hits.
* **Next:** You need the download and deployment instructions for the libraries: Analytics for Target Implementation (c-integrating-target-with-mac/a4t/a4timplementation.md)

+++

<!-- ai-section-version: 1 | source-hash: 0e27822a -->
