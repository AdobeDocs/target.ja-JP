---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** The Visual Experience Composer (VEC) in Adobe Target is a WYSIWYG editor for creating and testing personalized experiences directly on websites and mobile web pages without editing code, and this page explains how to open it, edit experiences, and manage page loading.

**Intents:**

* Open the Visual Experience Composer and set the default URL it opens with.
* Edit experiences by viewing, naming, selecting, and modifying page elements.
* Use Browse mode to reach another page or hover-dependent elements, then switch to Design to edit.
* Edit an activity while a page is loading or after the page fails to load.
* Cancel the loading of a page within the VEC and reload it.

**Glossary:**

* Visual Experience Composer (VEC) *(product-specific)*: A WYSIWYG editor in Adobe Target for creating and testing personalized experiences directly on websites and mobile web pages, without editing code.
* Experiences rail *(product-specific)*: The rail whose tabs show how the page appears to different audiences or with different experiences.
* Browse: The mode used to navigate to a page accessible from the current page, such as a shipping page or shopping cart, and to access elements that appear on hover, such as flyout menus and mini-carts.
* Design: The option clicked, once the page or element to edit is reached, to edit the experience.
* Cancel Loading: The option that stops page loading so the activity can be edited without waiting for the page to finish loading.
* Reload: The option that displays the page in the VEC again after page loading is canceled.

**Guardrails:**

* Content inside an iframe embedded in the page cannot be edited. To edit that content, ensure that the iframe document is Target-enabled, then load the iframe URL directly in the VEC.
* JavaScript must be enabled to edit elements that depend on it; if a hover state depends on JavaScript, ensure that Disable JavaScript is not selected.
* After Cancel Loading, the page remains unloaded for the activity during the current editing session, unless it is reloaded.

**Applicability:**

* Safari: applies to the Adobe Target interface; form-based activities can be created in Safari with all functionality, except the VEC and the Enhanced Experience Composer (EEC). If the VEC is opened in Safari, an overlay prompts the user to switch to Google Chrome to edit experiences.

**Terminology:**

* Canonical name: Visual Experience Composer
* Acronym: VEC (Visual Experience Composer)
* Acronym: EEC (Enhanced Experience Composer)

**FAQ:**

* **How does the VEC open by default?** To set the page that opens by default in the VEC, enter a default Visual Experience Composer URL on the Target Administration > Visual Experience Composer tab. If no default URL is set, the VEC opens with a blank page where a URL can be specified.
* **Can content inside an iframe be edited in the VEC?** Content inside an iframe embedded in the page cannot be edited. To edit that content, ensure that the iframe document is Target-enabled, then load the iframe URL directly in the VEC.
* **How do I reach a shipping page or a shopping cart in the VEC?** Click Browse to navigate to a page accessible from the current page, then click Design to edit the experience.
* **Which options remain accessible while a page loads or after it fails to load?** The Experiences rail, Components rail, and Configure options remain accessible.
* **Why cancel the loading of a page within the VEC?** Canceling page loading allows editing the activity without waiting for the page to finish loading, for example to make minor edits to existing modifications, delete one or more existing modifications, insert or edit custom code, or correct an incorrectly entered page URL.
* **How do I display the page in the VEC again after canceling loading?** Click Reload.

**Troubleshooting:**

* A page does not display in the VEC: browsers such as Firefox might block pages that contain mixed content, such as a non-secure page within a secure site, from displaying in the VEC. Click the icon next to the URL in the browser address bar, then click Disable protection on this page. This issue does not affect how pages display to site visitors.
* Issues when editing experiences: changes to the page structure outside the VEC can affect the locations used by an activity. If those locations change, Target might not be able to find the elements that were modified.

**Examples:**

* Naming an experience: when testing the position of the Home link in a navigation bar, the experience in which it appears first can be named "Home link first."
* Modifying an element: selecting an image and clicking Change Image Offer replaces it, and selecting a button allows changing its text color.

**Best practices:**

* If custom code is edited or other modifications are made after page loading is canceled, perform quality assurance (QA) testing to verify that the changes are delivered as expected.

**Related pages:**

* For details about the available editing options: Visual Experience Composer options (c-experiences/c-visual-experience-composer/viztarget-options.md)

**Personas:**

* **marketer:** Can cancel the loading of a page within the VEC to make minor edits to existing modifications, delete one or more existing modifications, insert or edit custom code, or correct an incorrectly entered page URL. Can select Reload to display the page in the VEC again. The page states that if custom code is edited or other modifications are made after page loading is canceled, perform quality assurance (QA) testing to verify that the changes are delivered as expected. Where: "Cancel loading of a page within the VEC".

**Onboarding:**

* **Level:** Beginner
* **First minimal step:** Enter a default Visual Experience Composer URL on the Target Administration > Visual Experience Composer tab to set the page that opens by default in the VEC.
* **Next:** To see the available editing options: Visual Experience Composer options (c-experiences/c-visual-experience-composer/viztarget-options.md)

+++

<!-- ai-section-version: 1 | source-hash: 410404cd -->
