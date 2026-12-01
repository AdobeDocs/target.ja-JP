---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** The page explains how the Adobe Target Visual Experience Composer (VEC) for single page applications uses Views to create A/B Test and Experience Targeting activities, and lists the activities, integrations and features that the SPA VEC supports.

**Intents:**

* Understand why the VEC for SPAs exists and how it differs from the traditional multi-page lifecycle.
* Understand what a View is and how Views are used on an SPA.
* Create actions and modifications for A/B or XT activities on the Views that the VEC detects.
* Use the menu of an action (Info, Edit, Apply to more views, Delete modification).
* Check which activity types, integrations and features the SPA VEC supports.

**Glossary:**

* **View** *(product-specific)*: a logical group of visual elements that together make up an SPA experience. A View can represent a whole site or a group of visual elements within a site.
* **VEC for SPAs** *(product-specific)*: the Visual Experience Composer used to create tests and personalize content on SPAs without continuous development dependencies. The page states that it is the same VEC as the one used on regular web pages.
* **Modifications panel** *(product-specific)*: captures the actions created for a View and groups all actions of a View under that View.
* **Apply to more views** *(product-specific)*: an action menu option that applies the action to one or more Views that exist in the Modifications panel, or to one or more Views that were browsed and navigated to in the VEC. The action does not need to exist in the Modifications panel.
* **Action menu**: each action created under a View has a menu, opened with the More (...) button. Info displays the details of the action, Edit edits the properties of the action directly, and Delete modification deletes the action.

**Guardrails:**

* Many actions can be performed before the page loads in the VEC, or even when the page fails to load. Actions that cannot be edited before the site loads are disabled in the interface.
* After Apply to more views, navigate to the View in the VEC with Browse to check whether the action is valid; an error displays when the action cannot be applied to the View.

**Prerequisites and permissions:**

* When `adobe.target.triggerView()` is implemented on the SPA with the View names passed as parameters, the VEC detects these Views and users can create actions and modifications for their A/B or XT activities.

**Applicability:**

* Applies to A/B Test, Auto-Allocate and Experience Targeting activities, and to Recommendations as an offer in A/B Test and Experience Targeting (XT) activities.
* Does not apply to Multivariate Test, Auto-Target, Automated Personalization and Recommendations activities. Auto-Target A/B activities can still be run on a site where at.js 2.x is installed and `triggerView()` is implemented.
* Integrations supported: Analytics for Target (A4T), Experience Cloud Audiences, Customer Attributes and AEM Experience Fragments.
* Features supported: Workspaces and Properties, QA Links, Custom Code, Click-tracking and Multi-Activity Delivery. All VEC options are supported. The Form-based Experience Composer is not supported.

**Terminology:**

* Canonical name: Visual Experience Composer — Acronym: VEC — variants: SPA VEC, VEC for SPAs.
* Canonical name: single page application — Acronym: SPA.
* Canonical name: Experience Targeting — Acronym: XT.
* Canonical name: Analytics for Target — Acronym: A4T.
* Canonical name: Adobe Target — Acronym: AT.
* Canonical name: Adobe Experience Manager — Acronym: AEM.
* Synonyms: "SPA VEC" = "VEC for SPAs".

**FAQ:**

* **What is a View in the SPA VEC?** A logical group of visual elements that together make up an SPA experience. A View can represent a whole site or a group of visual elements within a site.
* **When does the VEC detect Views?** When `adobe.target.triggerView()` is implemented on the SPA with the View names passed as parameters.
* **Which activities can be created with the VEC for SPAs?** The page states that the VEC for SPAs can be used to create A/B Test and Experience Targeting (XT) activities on popular frameworks, such as React and Angular. The Supported activities table also lists Auto-Allocate and Recommendations as an offer in A/B Test and Experience Targeting (XT) activities as supported.
* **Does the SPA VEC support Auto-Target?** No. Auto-Target A/B activities can still be run on a site where at.js 2.x is installed and `triggerView()` is implemented.
* **How do I check an action after Apply to more views?** Navigate to the View in the VEC with Browse. An error displays when the action cannot be applied to the View.

**Examples:**

* Views of a hypothetical e-commerce site implemented in React: the home site is covered by the View `home`, and the products page, or the four products shown on it when they are grouped as a View, by `products`.
* After Load More is clicked, the View `PRODUCTS-PAGE-2` covers only the second row of products, and the URL does not change.
* In the checkout, the View `View Delivery Preferences` covers the delivery options (normal delivery or express delivery). The Views `Normal Delivery` and `Express Delivery` give one View for each delivery preference, to personalize content depending on the selection.
* With these Views, marketers can run an A/B Test to find out whether changing the color of a button from blue to red when Express Delivery is selected increases conversions, compared with keeping the button blue for both delivery options.

**Related pages:**

* Developer setup that installs at.js 2.x and calls `triggerView()` for each View: Implement Views for the SPA VEC (c-experiences/spa-implement-views.md)
* Advanced scenarios such as retrieving Views with up-to-date profile data, using Analytics for Target (A4T) and configuring Page Delivery settings: Advanced topics for the SPA VEC (c-experiences/spa-advanced-topics.md)
* Modifications panel referred to in the description of the two improvements that allow the VEC to work with SPAs: Modifications (c-experiences/c-visual-experience-composer/c-vec-code-editor/vec-code-editor.md)
* Activity type that can be created with the VEC for SPAs: A/B Test (c-activities/t-test-ab/test-ab.md)
* Activity type that can be created with the VEC for SPAs: Experience Targeting (c-activities/t-experience-target/experience-target.md)

**Personas:**

* **marketer:** Can create actions and modifications for A/B Test or Experience Targeting activities on the Views that the VEC detects. Can open the menu of an action with the More (...) button and select Info, Edit, Apply to more views or Delete modification. The page states that after Apply to more views, you navigate to the View with Browse, and an error displays when the action cannot be applied. Where: "Create activities in the VEC".
* **developer:** Can implement `adobe.target.triggerView()` on the SPA with the View names passed as parameters, so the VEC detects these Views. Can install at.js 2.x and call `triggerView()` for each View. The page states that Auto-Target A/B activities can still be run on a site where at.js 2.x is installed and `triggerView()` is implemented. Where: "Set up and use the SPA VEC".

**Onboarding:**

* **Level:** Experienced
* **First minimal step:** Implement `adobe.target.triggerView()` on the SPA with the View names passed as parameters.
* **Success check:** The VEC detects the Views, and users can create actions and modifications for their A/B or XT activities, which the Modifications panel groups under each View.
* **Previous:** The one-time developer setup that installs at.js 2.x and calls `triggerView()` for each View: Implement Views for the SPA VEC (c-experiences/spa-implement-views.md)
* **Next:** Advanced scenarios such as retrieving Views with up-to-date profile data, using Analytics for Target (A4T) and configuring Page Delivery settings: Advanced topics for the SPA VEC (c-experiences/spa-advanced-topics.md)

+++

<!-- ai-section-version: 1 | source-hash: 7c53865d -->
