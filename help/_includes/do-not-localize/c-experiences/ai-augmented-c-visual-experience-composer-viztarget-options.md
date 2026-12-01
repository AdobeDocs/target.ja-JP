---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** Describes the interface and the options of the updated Adobe Target Visual Experience Composer (VEC), introduced in the Adobe Target Standard/Premium 25.2.1 release: the rails, the Design canvas, the editing options for images, text and HTML, and the DOM path.

**Intents:**

* Identify the rails of the updated VEC (Experiences, Components, Modifications and Properties) and what each one does.
* Switch between Design mode and Browse mode.
* Add a component to an experience.
* Edit images, text and HTML in an A/B Test activity.
* Navigate the page structure with the DOM path.
* Open the activity properties menu to assign properties, deliver the same experience on similar pages, add pages or assign audiences.

**Glossary:**

* **Experiences rail** *(product-specific)*: The rail on the left side of the VEC that manages the experiences of the activity: it views, creates, renames and removes them.
* **Components rail** *(product-specific)*: The rail that inserts components into the web page. The inserted components can be edited as needed.
* **Modifications rail** *(product-specific)*: The rail that shows all the changes made to the page in the VEC and allows additional changes, such as CSS Selector, Mbox and Custom Code.
* **Properties rail** *(product-specific)*: The rail that edits the properties of the selected element, whether it is an HTML element or an object specific to Target, such as a recommendation or an offer.
* **Design canvas** *(product-specific)*: The canvas that allows selecting viewports (fit-to-screen, Desktop, Tablet, Mobile Landscape and Mobile Portrait); clicking a page element in it opens a menu with the options available for that element type.
* **Design mode** *(product-specific)*: Adds or edits the changes.
* **Browse mode** *(product-specific)*: Navigates the site, to pick the view or page to update.
* **Page Delivery** *(product-specific)*: Option that delivers the same experience on similar pages of the site.
* **DOM path** *(product-specific)*: Path shown at the bottom of the page that displays the type, ID and class of the selected element.

**Guardrails:**

* The following HTML5 tags can be nested, each with the listed nested tags only:
  * `<a>`: `<h1-h6>`, `<p>`, `<ul>`, `<ol>`, `<menu>`, `<div>`, `<figure>`, `<figcaption>`
  * `<ins>`: `<h1-h6>`, `<p>`, `<ul>`, `<ol>`, `<menu>`
  * `<del>`: `<ul>`, `<ol>`, `<menu>`, `<h1-h6>`, `<p>`
  * `<label>`: `<p>`

**Prerequisites and permissions:**

* The updated Visual Experience Composer requires the Adobe Experience Cloud Visual Editing Helper extension, which is available on the Chrome Web Store.
* The Properties option of the activity properties menu is a Target Premium feature.

**Applicability:**

* The options on this page are described for an A/B Test activity. The available options vary with the activity type.
* The available options also depend on the element that is created or edited.
* A/B and Experience Targeting activities offer rich text formatting for text and HTML.

**Terminology:**

* Canonical name: Visual Experience Composer
* Acronym: VEC (Visual Experience Composer)

**FAQ:**

* **Which release introduced the updated Visual Experience Composer?** The updated Visual Experience Composer (VEC) was introduced in the Adobe Target Standard/Premium 25.2.1 release.
* **What does the Experiences rail do?** The Experiences rail manages the experiences of the activity: it views, creates, renames and removes them.
* **What does Browse mode do compared with Design mode?** Browse mode navigates the site, to pick the view or page to update. Design mode adds or edits the changes.
* **What does the Components rail do?** The Components rail inserts components into the web page. The inserted components can be edited as needed.
* **What does the HTML editor handle?** The HTML editor handles both HTML code and custom JavaScript, which can be edited and injected.
* **What does the DOM path show?** The DOM path shows the type, ID and class of the selected element. Moving up or down the path selects the parent, sibling or child element that is needed.

**Troubleshooting:**

* The DOM path does not display: click the Show DOM icon.
* The Modifications rail displays in the area instead of the Components rail: click the Show Components icon.

**Related pages:**

* To learn how the updated VEC differs from the legacy VEC: Visual Experience Composer changes (c-experiences/c-visual-experience-composer/vec-changes.md)
* The updated Visual Experience Composer requires this extension: Visual Editing Helper extension (c-experiences/c-visual-experience-composer/r-troubleshoot-composer/visual-editing-helper-extension.md)
* For more information about Properties: Enterprise user permissions (administrating-target/c-user-management/property-channel/property-channel.md)
* For more information about Page Delivery: Include the same experience on similar pages (c-experiences/c-visual-experience-composer/temtest.md)
* For more information about Site Preferences and CSS selectors: Configure the Visual Experience Composer (administrating-target/visual-experience-composer-set-up.md)
* For more information about Add Additional Pages: Multipage activity (c-experiences/c-visual-experience-composer/multipage-activity.md)
* For the Recommendation component: Recommendation (c-recommendations/recommendations-as-an-offer.md)
* For the Experience Fragment component: Experience Fragment (c-integrating-target-with-mac/aem/experience-fragments-aem.md)
* For the HTML Offer component: HTML Offer (c-experiences/c-manage-content/manage-content.md)
* For replacing text content with an Experience Fragment: Experience Fragment (c-experiences/c-manage-content/aem-experience-fragments.md)
* The DOM path feature is also available when setting up click tracking: click tracking (c-activities/r-success-metrics/click-tracking.md)
* For a summary of the key UI changes for Activities, Recommendations and the VEC: Target Standard/Premium 25.2.1 (February 17, 2025) release notes (r-release-notes/release-notes-for-previous-releases.md)
* For a summary of the key UI changes for the Offers Library: Target Standard/Premium 25.1.1 (January 9, 2025) release notes (r-release-notes/release-notes-for-previous-releases.md)
* For a brief overview to get familiar with Target: Understand the Target UI (c-intro/understand-the-target-ui.md)
* For answers to common questions about the new Target UI and the VEC: Target UI update FAQs (c-intro/updated-ui-faq.md)

**Personas:**

* **marketer:** Can switch between Design mode and Browse mode, add a component to an experience, edit images, text and HTML in an A/B Test activity, and use the DOM path. Where: "Intents".

**Onboarding:**

* **Level:** Intermediate
* **First minimal step:** Select the Add icon in the Experiences rail to create an experience, then configure it as needed.
* **Previous:** The updated VEC requires this extension: Visual Editing Helper extension (c-experiences/c-visual-experience-composer/r-troubleshoot-composer/visual-editing-helper-extension.md); To learn how the updated VEC differs from the legacy VEC: Visual Experience Composer changes (c-experiences/c-visual-experience-composer/vec-changes.md)

+++

<!-- ai-section-version: 1 | source-hash: dcba65b5 -->
