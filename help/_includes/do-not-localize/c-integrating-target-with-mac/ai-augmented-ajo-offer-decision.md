---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** Adobe Target can use Adobe Journey Optimizer offer decisions to determine and deliver the next best offer for visitors on web and mobile, by adding an offer decision to a manual A/B Test or Experience Targeting (XT) activity in the Visual Experience Composer (VEC) or the Form-Based Composer.

**Intents:**

* Add an offer decision created in Adobe Journey Optimizer to a Target activity.
* Check the requirements for using offer decisions in Target.
* Find which activity types and Target implementations support offer decisions.
* Select a sandbox, an offer placement and an offer decision in the Add Offer Decision rail of the VEC.
* Identify the notes and limitations that apply when an activity uses offer decisions.

**Glossary:**

* **Sandbox** *(product-specific)*: in Adobe Experience Platform, a sandbox lets you partition your instance into virtual environments, for example a production environment and a staging environment.
* **Placement** *(product-specific)*: in Adobe Journey Optimizer, a placement helps ensure that the right offer content displays in the right location.

**Guardrails:**

* To ensure that the Target activity is personalized, make sure the current activity start/end dates are in sync with the offer decision's start/end dates in Adobe Journey Optimizer. If the Target start/end dates are outside the offer decision's start/end date range, the default Target content displays to visitors.
* You cannot use Analytics as the reporting source (A4T) if you are using offer decisions in an activity. Choose Target as the reporting source in the Goals and Settings page during activity setup if you use offer decisions in the activity.
* Offers with the text/html content type do not support deliveryURL content delivery. The deliveryURL is supported through the Form-Based Experience Composer only where the client is responsible for explicitly fetching and composing the content.
* Target reporting does not provide offer-decision level reporting.
* Visualizing QA links for Target experiences that contain offer decisions affects frequency capping set in Adobe Journey Optimizer for those offer decisions.

**Prerequisites and permissions:**

* Adobe Target Standard or Adobe Target Premium implemented using the Adobe Experience Platform Web SDK.
* Adobe Journey Optimizer Ultimate (AJO + Offer Decisioning), or Adobe Experience Platform and the Offer Decisioning application service add-on.

**Applicability:**

* Does not apply: Target implementations that use at.js or other Target SDKs.
* Applies: manual A/B Test and Experience Targeting (XT) activities only.
* Does not apply: other activity types.

**Terminology:**

* Canonical name: offer decision
* Acronym: VEC (Visual Experience Composer)
* Acronym: XT (Experience Targeting)
* Acronym: A4T (Analytics as the reporting source)
* Acronym: AJO (Adobe Journey Optimizer)

**FAQ:**

* **Which Target implementations can use offer decisions?** Target implementations based on the Adobe Experience Platform Web SDK. The feature is not available when implementing Target with at.js or other Target SDKs.
* **Which activity types can use offer decisions?** Manual A/B Test and Experience Targeting (XT) activities only.
* **Which composers can add an offer decision to an activity?** The Visual Experience Composer (VEC) and the Form-Based Composer.
* **Can I use Analytics as the reporting source (A4T) with offer decisions?** No. Choose Target as the reporting source in the Goals and Settings page during activity setup.
* **What happens if the Target start/end dates are outside the offer decision's start/end date range?** The default Target content displays to visitors.

**Examples:**

* Sports merchandising: a marketer for a sporting league designs an A/B Test activity (50/50 split) between the default experience and the personalized experience, which includes an offer decision with offers for each region and team, to determine the conversion and the lift for the personalized experience versus control.
* Game streaming platforms: in Adobe Journey Optimizer, create a personalized homepage hero offer for each targeted geography plus a fallback offer with a default homepage hero, then create an offer decision that incorporates these offers and their eligibility rules. In Target, create an Experience Targeting (XT) activity and insert that offer decision in the desktop or mobile website to deliver the personalized experience to visitors.

**Related pages:**

* Click a page element to display the options menu while editing or creating an activity in the VEC: options menu (c-experiences/c-visual-experience-composer/viztarget-options.md)
* Create an experience that uses Offer Decisions outside the VEC: Form-Based Experience Composer (c-experiences/form-experience-composer.md)
* Activity types that support offer decisions: manual A/B Test (c-activities/t-test-ab/test-ab.md)
* Activity types that support offer decisions: Experience Targeting (c-activities/t-experience-target/experience-target.md)
* Reporting source that cannot be used when an activity uses offer decisions: Analytics as the reporting source (c-integrating-target-with-mac/a4t/a4t.md)
* Visualizing QA links for Target experiences that contain offer decisions: QA links (c-activities/c-activity-qa/activity-qa.md)

**Personas:**

* **marketer:** Can add an offer decision to an experience of a manual A/B Test or Experience Targeting (XT) activity in the Visual Experience Composer. In the Add Offer Decision rail, select a sandbox, an offer placement and an offer decision, then select Add. Can select an offer under Offer Preview in the Offer Decision rail to examine the offer decision. Can also create an experience that uses Offer Decisions in the Form-Based Experience Composer. The page states that, to ensure the Target activity is personalized, make sure the activity start/end dates are in sync with the offer decision's start/end dates in Adobe Journey Optimizer, or the default Target content displays to visitors. Where: "Create an experience that uses an offer decision:".

**Onboarding:**

* **Level:** Intermediate
* **First minimal step:** While editing or creating a manual A/B Test or Experience Targeting (XT) activity in the Visual Experience Composer, select a page element to display the options menu.
* **Success check:** Your web site displays in the Visual Experience Composer, where you can see the newly created offer decision in the Modifications rail.

+++

<!-- ai-section-version: 1 | source-hash: afb1c0b8 -->
