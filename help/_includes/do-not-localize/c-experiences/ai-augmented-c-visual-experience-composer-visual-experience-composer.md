---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** The Visual Experience Composer (VEC) in Adobe Target is a WYSIWYG editor for creating and testing personalized experiences directly on websites and mobile web pages, without editing code, and this page explains how to open it, edit experiences, and manage page loading.

**Intents:**

* Set the page that opens by default in the VEC.
* View and name experiences in the Experiences rail.
* Select and modify elements on a page.
* Use Browse and Design to reach and edit a page or an element that appears on hover.
* Edit a page while it is loading or after it fails to load.
* Cancel the loading of a page within the VEC and reload it.

**Glossary:**

* **Visual Experience Composer (VEC)** *(product-specific)*: a WYSIWYG editor in Adobe Target for creating and testing personalized experiences directly on websites and mobile web pages, without editing code.
* **Enhanced Experience Composer (EEC)** *(product-specific)*: a composer named on the page next to the VEC; the page also mentions a global Enhanced Experience Composer (EEC) toggle.
* **Experiences rail**: the area whose tabs show how the page appears to different audiences or with different experiences.
* **Browse**: the mode used to navigate to a page accessible from the current page, such as a shipping page or shopping cart, and to access elements that appear on hover, such as flyout menus and mini-carts.
* **Design**: the option selected once the page or element to edit is reached, to edit the experience.
* **Cancel Loading**: the option that stops page loading while the page is loading.
* **Reload**: the option that displays the page in the VEC again after page loading is canceled, and that resumes managing experiences in the current activity or adding new modifications.

**Guardrails:**

* Safari is supported for the Adobe Target interface. Form-based activities can be created in Safari with all functionality, except the VEC and the Enhanced Experience Composer (EEC). If the VEC is opened in Safari, an overlay prompts the user to switch to Google Chrome to edit experiences.
* Content inside an iframe embedded in the page cannot be edited. To edit that content, ensure that the iframe document is Target-enabled, then load the iframe URL directly in the VEC.
* If a hover state depends on JavaScript, ensure that Disable JavaScript is not selected. JavaScript must be enabled to edit elements that depend on it.
* If custom code is edited or other modifications are made after page loading is canceled, perform quality assurance (QA) testing to verify that the changes are delivered as expected.
* After Cancel Loading is selected, the page remains unloaded for this activity during the current editing session, unless it is reloaded.

**Terminology:**

* Canonical name: Visual Experience Composer — Acronym: VEC
* Canonical name: Enhanced Experience Composer — Acronym: EEC

**FAQ:**

* **How do I set the page that opens by default in the VEC?** Enter a default Visual Experience Composer URL on the Target Administration > Visual Experience Composer tab. If no default URL is set, the VEC opens with a blank page where a URL can be specified.
* **Can I edit content inside an iframe?** Content inside an iframe embedded in the page cannot be edited. To edit it, ensure that the iframe document is Target-enabled, then load the iframe URL directly in the VEC.
* **How do I reach a page such as a shipping page or shopping cart, or an element that appears on hover?** Click Browse. When the page or element to edit is reached, click Design to edit the experience.
* **Which editing options remain available while a page loads or after it fails to load?** The Experiences rail, Components rail, and Configure options remain accessible.
* **How do I stop a page from loading in the VEC?** Click Cancel Loading while the page is loading, then click Reload to resume managing experiences in the current activity or add new modifications.
* **Can I switch between experiences after page loading is canceled?** Yes, it is possible to switch between experiences in the activity without waiting for the page to load.

**Troubleshooting:**

* A page does not display in the VEC in a browser such as Firefox: browsers such as Firefox might block pages that contain mixed content, such as a non-secure page within a secure site. The page says to click the icon next to the URL in the browser address bar, then click Disable protection on this page. This issue does not affect how pages display to site visitors.
* Issues when editing experiences after the page structure changed: changes to the page structure outside the VEC can affect the locations used by an activity. If those locations change, Target might not be able to find the elements that were modified.

**Examples:**

* Naming an experience: when testing the position of the Home link in a navigation bar, the experience in which it appears first can be named "Home link first."

**Related pages:**

* For details about the available editing options: Visual Experience Composer options (c-experiences/c-visual-experience-composer/viztarget-options.md)

**Personas:**

* **marketer:** Can open the Visual Experience Composer (VEC) and set the page that opens by default by entering a default Visual Experience Composer URL on the Administration > Visual Experience Composer tab. Can view and name experiences in the Experiences rail, select and modify elements, select Browse to reach a page or an element that appears on hover, and select Design to edit the experience. Can select Cancel Loading and then Reload to manage experiences without waiting for a page to load. The page states that content inside an iframe cannot be edited, and that Safari prompts the user to switch to Google Chrome to edit experiences in the VEC. Where: "Edit experiences".

**Onboarding:**

* **Level:** Beginner
* **First minimal step:** Enter a default Visual Experience Composer URL on the Administration > Visual Experience Composer tab to set the page that opens by default in the VEC.
* **Next:** For details about the available editing options: Visual Experience Composer options (c-experiences/c-visual-experience-composer/viztarget-options.md)

+++

<!-- ai-section-version: 1 | source-hash: fb9ea630 -->
