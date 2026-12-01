---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** The Form-Based Experience Composer is a non-visual interface for creating the experiences and offers of an Adobe Target activity, to use when the Visual Experience Composer (VEC) is not available or not practical.

**Intents:**

* Open the Form-Based Experience Composer from the Create Activity dialog box.
* Name an activity, select or enter a location, and add audiences.
* Deliver existing content, or create an HTML offer or a JSON offer, in a location.
* Add a recommendation or an offer decision to an activity.
* Add more locations and continue the activity workflow.

**Glossary:**

* **Form-Based Experience Composer** *(product-specific)*: a non-visual interface for creating the experiences and offers of an activity.
* **Refinements** *(product-specific)*: in the Form-Based Experience Composer, full audience functionality has replaced refinements. Refinements of existing activities were migrated to activity-only audiences.
* **Manually entered location** *(product-specific)*: a location that is not listed and is entered by name, for example when the mbox has not yet been created or viewed on a page. It is saved to the list of locations of that activity, so it can be selected again from the Select Location drop-down list. It is saved only in the context of the activity and is created when a content delivery call is made. After that, it becomes available in other activities, in audiences and in other drop-down lists of locations.

**Guardrails:**

* Add Offer Decision is available on the Targeting page of the three-step guided workflow, for manual A/B Test and Experience Targeting (XT) activities only.
* Enter a manually entered location name carefully: if the spelling or capitalization differs from the mbox call, the activity does not deliver.

**Applicability:**

* Applies: A/B Test, Experience Targeting, Automated Personalization and Recommendations activities.
* Applies: the Add Location option, as an optional step, for A/B Test, Automated Personalization and Experience Targeting activities.
* Applies: Add Recommendation, for Recommendations activities.
* A Recommendations activity does not contain experiences: select the criteria and the design. When several criteria or designs are selected, Target generates the experiences automatically. The composer screen differs for this activity type.
* The content options available depend on the activity type.
* Choose Workspace is a Target Premium feature and might not display with a Target Standard license.

**Terminology:**

* Canonical name: Form-Based Experience Composer — variants: Form-based Composer.
* Acronym: VEC (Visual Experience Composer)
* Acronym: XT (Experience Targeting)

**FAQ:**

* When should I use the Form-Based Experience Composer? Use it for A/B Test, Experience Targeting, Automated Personalization and Recommendations activities when the Visual Experience Composer (VEC) is not available or not practical.
* Does a Recommendations activity contain experiences? No, a Recommendations activity does not contain experiences; select the criteria and the design instead.
* What happens when a manually entered location is spelled differently from the mbox call? If the spelling or capitalization differs from the mbox call, the activity does not deliver.
* Where is a manually entered location available? It is saved to the list of locations of that activity, so it can be selected again from the Select Location drop-down list, and it becomes available in other activities, in audiences and in other drop-down lists of locations after a content delivery call is made.
* What replaced refinements in the Form-Based Experience Composer? Full audience functionality has replaced refinements, and refinements of existing activities were migrated to activity-only audiences.
* Which activities can use Add Offer Decision? Add Offer Decision is available for manual A/B Test and Experience Targeting (XT) activities only.

**Examples:**

* Deliver experiences and offers in emails, kiosks and voice assistants.

**Related pages:**

* Selecting a workspace for Target Premium customers: workspace (administrating-target/c-user-management/property-channel/property-channel.md)
* Choose Workspace as a Target Premium feature: Target Premium (c-intro/intro.md)
* Selecting audiences for the activity: audiences (c-target/target.md)
* Refinements of existing activities migrated: activity-only audiences (c-target/creating-activity-only-audience.md)
* Delivering an Experience Fragment with Change Experience Fragment: Experience Fragments (c-experiences/c-manage-content/aem-experience-fragments.md)
* Delivering a Content Fragment with Change Content Fragment: Content Fragments (c-integrating-target-with-mac/aem/content-fragments-aem.md)
* Delivering a redirect offer with Change Redirect Offer: Create redirect offers (c-experiences/c-manage-content/offer-redirect.md)
* Delivering a remote offer with Change Remote Offer: Create remote offers (c-experiences/c-manage-content/about-remote-offers.md)
* Adding a recommendation with Add Recommendation, or completing a Recommendations activity: Create a Recommendations activity (c-recommendations/t-create-recs-activity/create-recs-activity.md)
* Adding an offer created in Adobe Journey Optimizer with Add Offer Decision: Use offer decisions (c-integrating-target-with-mac/ajo/offer-decision.md)
* Completing the remaining steps of an A/B Test activity: Create an A/B Test (c-activities/t-test-ab/t-test-create-ab/test-create-ab.md)
* Completing the remaining steps of an Experience Targeting activity: Create an Experience Targeting activity (c-activities/t-experience-target/t-xt-create/xt-create.md)

**Personas:**

* **marketer:** Can create a new HTML offer or JSON offer for a location. From the advanced menu of the Content section, select Create HTML Offer or Create JSON Offer, enter an offer name, enter or paste the code in the Code box, then select Save. The page states that the available options depend on the activity type. Where: "Add content to a location".

**Onboarding:**

* **Level:** Intermediate
* **First minimal step:** Select Create Activity, select an activity type, select Form, then (for Target Premium customers) select a workspace from Choose Workspace. Select a property, then select Create.
* **Success check:** The composer opens.

+++

<!-- ai-section-version: 1 | source-hash: f7cda29c -->
