---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** The Form-Based Experience Composer is a non-visual interface in Adobe Target for creating the experiences and offers of an activity when the Visual Experience Composer (VEC) is not available or not practical.

**Intents:**

* Decide when to use the Form-Based Experience Composer instead of the Visual Experience Composer (VEC).
* Open the Form-Based Experience Composer from the Create Activity dialog box.
* Name the activity, select a location and add audiences.
* Add existing content to a location, or create a new HTML offer or JSON offer.
* Add a recommendation or an offer decision to an activity.
* Add more locations and continue with the activity workflow.

**Glossary:**

* **Form-Based Experience Composer** *(product-specific)*: a non-visual interface for creating the experiences and offers of an activity.
* **Visual Experience Composer (VEC)** *(product-specific)*: the visual composer. The Form-Based Experience Composer is used instead when the VEC is not available or not practical.
* **Location** *(product-specific)*: where content is delivered in an activity. It is selected from the Select Location drop-down list or entered manually.
* **Audience Refinements** *(product-specific)*: the option used to add audiences to the activity. Full audience functionality has replaced refinements, and refinements of existing activities were migrated to activity-only audiences.
* **Activity-only audience** *(product-specific)*: the audience type to which refinements of existing activities were migrated.
* **Offer**: the content delivered in a location, for example an HTML offer, a JSON offer, an image offer, a redirect offer or a remote offer.
* **Experience Fragment** and **Content Fragment**: content that can be selected for a location with Change Experience Fragment and Change Content Fragment.
* **Offer decision**: a Journey Optimizer offer that is added to an activity with Add Offer Decision, to deliver the best dynamic offer and experience with offer decisioning.

**Guardrails:**

* When a location is entered manually, enter the name carefully: if the spelling or capitalization differs from the mbox call, the activity does not deliver.
* A manually entered location is saved only in the context of the activity. It is created when a content delivery call is made. After that, it becomes available in other activities, in audiences and in other drop-down lists of locations.

**Applicability:**

* The Form-Based Experience Composer applies to A/B Test, Experience Targeting, Automated Personalization and Recommendations activities.
* A Recommendations activity does not contain experiences. Instead, select the criteria and the design. When several criteria or designs are selected, Target generates the experiences automatically.
* Add Location applies to A/B Test, Automated Personalization and Experience Targeting activities.
* Add Recommendation applies to Recommendations activities.
* Add Offer Decision applies to manual A/B Test and Experience Targeting (XT) activities only, on the Targeting page of the three-step guided workflow.
* Choose Workspace is a Target Premium feature and might not display with a Target Standard license.

**Terminology:**

* Canonical name: Form-Based Experience Composer — variants: Form-based Composer.
* Canonical name: Visual Experience Composer — Acronym: VEC.
* Canonical name: Experience Targeting — Acronym: XT.
* Canonical name: Adobe Target — variants: Target.

**FAQ:**

* **When do I use the Form-Based Experience Composer?** Use it for A/B Test, Experience Targeting, Automated Personalization and Recommendations activities when the Visual Experience Composer (VEC) is not available or not practical.
* **How do I open the Form-Based Experience Composer?** Click Create Activity, select the activity type, then select Form in the Create Activity dialog box. Select a property, then click Create.
* **Can I use a location that is not in the list?** Yes. Enter the location name carefully, because the activity does not deliver if the spelling or capitalization differs from the mbox call.
* **Does a Recommendations activity contain experiences?** No. Select the criteria and the design instead, and Target generates the experiences automatically when several are selected.
* **How do I add a link to an image offer?** Click Change Image Offer, select the image, click Edit Links, enter the URL or select the page of the site, then click Update.
* **What happened to refinements?** Full audience functionality has replaced them, and refinements of existing activities were migrated to activity-only audiences.

**Examples:**

* Delivering experiences and offers in emails, kiosks and voice assistants with the Form-Based Experience Composer.

**Related pages:**

* Select a workspace (Target Premium customers): workspace (administrating-target/c-user-management/property-channel/property-channel.md)
* Learn about the Target Premium feature: Target Premium (c-intro/intro.md)
* Select audiences to add to the activity: audiences (c-target/target.md)
* Learn about the audiences that replaced refinements: activity-only audiences (c-target/creating-activity-only-audience.md)
* Select an Experience Fragment for a location: Experience Fragments (c-integrating-target-with-mac/aem/aem-experience-and-content-fragments.md)
* Select a Content Fragment for a location: Content Fragments (c-integrating-target-with-mac/aem/content-fragments-aem.md)
* Select an existing redirect offer: Create redirect offers (c-experiences/c-manage-content/offer-redirect.md)
* Select an existing remote offer: Create remote offers (c-experiences/c-manage-content/about-remote-offers.md)
* Add a recommendation and finish a Recommendations activity: Create a Recommendations activity (c-recommendations/t-create-recs-activity/create-recs-activity.md)
* Add an offer created in Journey Optimizer to the activity: Use offer decisions (c-integrating-target-with-mac/ajo/offer-decision.md)
* Complete the remaining steps of an A/B Test: Create an A/B Test (c-activities/t-test-ab/t-test-create-ab/test-create-ab.md)
* Complete the remaining steps of an Experience Targeting activity: Create an Experience Targeting activity (c-activities/t-experience-target/t-xt-create/xt-create.md)

**Personas:**

* **marketer:** Can open the Form-Based Experience Composer by selecting Form in the Create Activity dialog box, then name the activity, select a location from the Select Location drop-down list and add audiences with Add Audience Refinements. Can add existing HTML, JSON, image, redirect or remote offers, Experience Fragments and Content Fragments, or create an HTML offer or a JSON offer in the Code box. Where: "Add content to a location".

**Onboarding:**

* **Level:** Intermediate
* **First minimal step:** Select Create Activity, select the activity type, then select Form in the Create Activity dialog box.
* **Success check:** The composer opens after you select a property and select Create.
* **Next:** After selecting Next, complete the remaining steps of an A/B Test activity: Create an A/B Test (c-activities/t-test-ab/t-test-create-ab/test-create-ab.md); After selecting Next, complete the remaining steps of an Experience Targeting activity: Create an Experience Targeting activity (c-activities/t-experience-target/t-xt-create/xt-create.md)

+++

<!-- ai-section-version: 1 | source-hash: 1a83b5e2 -->
