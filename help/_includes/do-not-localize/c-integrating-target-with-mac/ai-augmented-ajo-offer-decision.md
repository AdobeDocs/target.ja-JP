---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** This page explains how to add an offer decision created in Adobe Journey Optimizer to an experience of a Target activity, with the requirements, sample use cases, and limitations.

**Intents:**

* Add an offer decision created in Adobe Journey Optimizer to a manual A/B Test or Experience Targeting activity, using the Visual Experience Composer (VEC) or the Form-Based Composer.
* Identify the requirements for using offer decisions in Target.
* Understand sample use cases for delivering offer decisions in Target activities (sports merchandising, game streaming platforms).
* Select the sandbox, offer placement, and offer decision in the Add Offer Decision rail.
* Identify the notes and limitations that apply when offer decisions are used in an activity.

**Glossary:**

* **Offer decision** *(product-specific)*: an item created in Adobe Journey Optimizer that can be added to a Target activity to test and deliver personalized offers to visitors on the inbound channels powered by Target.
* **Offer Decision (VEC option)** *(product-specific)*: the option reached by clicking Replace Content, then Offer Decision, in the options menu of a page element.
* **Add Offer Decision rail** *(product-specific)*: the rail on the right side of the VEC where the sandbox is selected and Select Offer decision is clicked.
* **Offer Preview** *(product-specific)*: the area at the bottom of the Offer Decision rail where an offer can be clicked to examine the offer decision.
* **Sandbox**: in Adobe Experience Platform, a partition of an instance into virtual environments (for example, a production environment and a staging environment).
* **Placement** *(product-specific)*: in Adobe Journey Optimizer, a component that helps ensure that the right offer content displays in the right location.
* **Fallback offer** *(product-specific)*: in the game streaming example, a default homepage hero offer created in addition to the personalized offers for each geography.
* **Experience Targeting (XT)** *(product-specific)*: an activity type supported by the integration, alongside manual A/B Test.
* **deliveryURL**: a content delivery method that is supported through the Form-Based Experience Composer only, where the client is responsible for explicitly fetching and composing the content.

**Guardrails:**

* Analytics as the reporting source (A4T) cannot be used when offer decisions are used in an activity; choose Target as the reporting source on the Goals and Settings page during activity setup.
* Offers with the text/html content type do not support deliveryURL content delivery.
* Target reporting does not provide offer-decision level reporting.
* Visualizing QA links for Target experiences that contain offer decisions affects frequency capping set in Adobe Journey Optimizer for those offer decisions.
* To ensure that the Target activity is personalized, make sure that the start and end dates of the current activity are in sync with the start and end dates of the offer decision in Adobe Journey Optimizer. If the Target start and end dates are outside the date range of the offer decision, the default Target content displays to visitors.

**Prerequisites and permissions:**

* Implementation: Adobe Target Standard or Adobe Target Premium implemented using the Adobe Experience Platform Web SDK.
* Adobe Journey Optimizer: Adobe Journey Optimizer Ultimate (AJO + Offer Decisioning), or Adobe Experience Platform and the Offer Decisioning application service add-on.

**Applicability:**

* Applies: manual A/B Test and Experience Targeting (XT) activities. The Target/Adobe Journey Optimizer integration supports these activity types only.
* Does not apply: other activity types. The feature, and the Offer Decision option in the VEC, are not available for them.
* Does not apply: Target implemented with at.js or other Target SDKs.
* Applies: both the Visual Experience Composer (VEC) and the Form-Based Experience Composer can be used to create an experience that uses Offer Decisions.

**Terminology:**

* Canonical name: Adobe Journey Optimizer — Acronym: AJO
* Canonical name: Experience Targeting — Acronym: XT
* Variants: "Offer Decision" (the VEC option) and "Offer Decisions" (as written in the note on the Form-Based Experience Composer) both refer to offer decisions.

**FAQ:**

* Which activity types can use offer decisions? Manual A/B Test and Experience Targeting (XT) activities only.
* Can offer decisions be used when Target is implemented with at.js? No. The feature is not available when Target is implemented with at.js or other Target SDKs; the implementation requires the Adobe Experience Platform Web SDK.
* Can Analytics be the reporting source for an activity that uses offer decisions? No. A4T cannot be used; choose Target as the reporting source on the Goals and Settings page.
* Does Target reporting show results per offer decision? No. Target reporting does not provide offer-decision level reporting.
* What do visitors see if the activity dates are outside the date range of the offer decision? The default Target content displays to visitors.
* Which composers can be used to add an offer decision? The Visual Experience Composer (VEC) or the Form-Based Composer.

**Examples:**

* Sports merchandising: a marketer for a sporting league designs an A/B Test activity (50/50 split) between the default experience and a personalized experience that includes an offer decision with offers for each region and team. The metrics are visits and clicks to the merchandise site, and the activity determines the conversion and the lift for the personalized experience versus the control.
* Game streaming platforms: in Adobe Journey Optimizer, a personalized homepage hero offer is created for each targeted geography (Germany, France, Mexico, Brazil) plus a fallback offer with a default homepage hero. An offer decision that incorporates these offers and their eligibility rules is created, then inserted into the desktop or mobile website through an Experience Targeting (XT) activity in Target.

**Related pages:**

* For the activity type supported by the integration: manual A/B Test (c-activities/t-test-ab/test-ab.md)
* For the activity type supported by the integration: Experience Targeting (c-activities/t-experience-target/experience-target.md)
* For the options menu displayed when a page element is clicked in the VEC: options menu (c-experiences/c-visual-experience-composer/viztarget-options.md)
* For creating an experience that uses Offer Decisions outside the VEC: Form-Based Experience Composer (c-experiences/form-experience-composer.md)
* For the reporting source limitation: Analytics as the reporting source (c-integrating-target-with-mac/a4t/a4t.md)
* For the effect on frequency capping when visualizing QA links: QA links (c-activities/c-activity-qa/activity-qa.md)

**Personas:**

* **marketer:** Can add an offer decision created in Adobe Journey Optimizer to an experience of a manual A/B Test or Experience Targeting activity, using the Visual Experience Composer or the Form-Based Experience Composer. In the Add Offer Decision rail, a marketer can select the sandbox, the offer placement and the offer decision, then examine the offer decision under Offer Preview. A marketer can also run an A/B Test activity with a 50/50 split between the default experience and a personalized experience to determine the conversion and the lift versus the control. The page states that Analytics as the reporting source (A4T) cannot be used, and that Target reporting does not provide offer-decision level reporting. Where: "Create an experience that uses an offer decision".

**Onboarding:**

* **Level:** Intermediate
* **First minimal step:** While editing or creating a manual A/B Test or Experience Targeting activity in the Visual Experience Composer, select a page element to display the options menu, then select Replace Content and Offer Decision.
* **Success check:** The website displays in the VEC, where the newly created offer decision is shown in the Modifications rail. An offer under Offer Preview at the bottom of the Offer Decision rail can be selected to examine the offer decision.

+++

<!-- ai-section-version: 1 | source-hash: ab2e4318 -->
