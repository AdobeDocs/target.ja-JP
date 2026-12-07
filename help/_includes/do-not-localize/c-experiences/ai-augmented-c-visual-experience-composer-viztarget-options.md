---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** This page describes the interface and options of the updated Adobe Target Visual Experience Composer (VEC): the rails, the Design canvas, the editing options for images, text and HTML, and the DOM path.

**Intents:**

* Manage the experiences of an activity (view, add, rename, duplicate, delete or redirect them) from the Experiences rail.
* Open the activity settings to assign properties, deliver the same experience on similar pages, add pages, or assign a single audience or multiple audiences.
* Switch between Browse mode and Design mode, and use Undo and Redo.
* Insert components into a web page from the Components rail, and review or add modifications in the Modifications rail.
* Edit images, text and HTML, and set viewports and zoom in the Design canvas.
* Navigate the page structure with the DOM path.

**Glossary:**

* **Visual Experience Composer (VEC)** *(product-specific)*: The Adobe Target tool that opens when an activity is created or edited. The updated version was introduced in the Adobe Target Standard/Premium 25.2.1 release.
* **Experiences rail** *(product-specific)*: The rail on the left side of the VEC that views, creates, renames and removes the experiences of the activity.
* **Design canvas** *(product-specific)*: The area of the VEC where the page is displayed and edited. It allows selecting viewports, including fit-to-screen, Desktop, Tablet, Mobile Landscape and Mobile Portrait.
* **Design mode and Browse mode** *(product-specific)*: Browse mode navigates the site, to pick the view or page to update. Design mode adds or edits the changes.
* **Components rail** *(product-specific)*: The rail that inserts components into the web page. The components are grouped into the logic containers Basic (Divider, HTML, Image), Text (Heading, Paragraph, Link) and Dynamic (Recommendation, Experience Fragment, HTML Offer).
* **Modifications rail** *(product-specific)*: The rail that shows all the changes made to the page in the VEC and allows additional changes, such as CSS Selector, Mbox and Custom Code.
* **Properties rail** *(product-specific)*: The rail that edits the properties of the selected element, whether it is an HTML element or an object specific to Target, such as a recommendation or an offer.
* **DOM path** *(product-specific)*: The path shown at the bottom of the page when an element is clicked. It shows the type, ID and class of the selected element.

**Guardrails:**

* The available options vary with the activity type, and depend on the element that is created or edited. The page describes the options for an A/B Test activity.
* A/B and Experience Targeting activities offer rich text formatting for text and HTML. When HTML is modified, the code view and the rich-editing view are both available.
* The following HTML5 tags can be nested: `<a>` allows `<h1-h6>`, `<p>`, `<ul>`, `<ol>`, `<menu>`, `<div>`, `<figure>` and `<figcaption>`; `<ins>` allows `<h1-h6>`, `<p>`, `<ul>`, `<ol>` and `<menu>`; `<del>` allows `<ul>`, `<ol>`, `<menu>`, `<h1-h6>` and `<p>`; `<label>` allows `<p>`.

**Prerequisites and permissions:**

* The updated Visual Experience Composer requires the Adobe Experience Cloud Visual Editing Helper extension, which is available on the Chrome Web Store.
* Properties (in the activity settings) is a Target Premium feature.

**Terminology:**

* Canonical name: Visual Experience Composer — Acronym: VEC — variants: updated VEC
* Do not confuse: "updated VEC" ≠ "legacy VEC" (the page links to Visual Experience Composer changes for the differences)
* Do not confuse: "Properties" in the activity settings (assigns properties to the activity or removes them) ≠ "Properties rail" (edits the properties of the selected element)

**FAQ:**

* **Which extension does the updated VEC require?** The Adobe Experience Cloud Visual Editing Helper extension, which is available on the Chrome Web Store.
* **When was the updated VEC introduced?** In the Adobe Target Standard/Premium 25.2.1 release.
* **How do I switch between navigating the site and editing changes?** Use the Design/Browse toggles at the top of the Design canvas. Browse mode navigates the site, and Design mode adds or edits the changes.
* **How do I show the Modifications rail instead of the Components rail?** Click the Show Modifications icon in the Components rail. The Show Components icon and the Show Modifications icon act as toggles.
* **What can I do when the DOM path does not display?** Click the Show DOM icon.
* **How do I enlarge the Design canvas?** Collapse the Properties rail with the Show/Hide Properties icon, or collapse the Components rail or the Modifications rail by clicking its Show icon while the rail is open.

**Related pages:**

* To learn how the updated VEC differs from the legacy VEC: Visual Experience Composer changes (c-experiences/c-visual-experience-composer/vec-changes.md)
* For the extension that the updated VEC requires: Visual Editing Helper extension (c-experiences/c-visual-experience-composer/r-troubleshoot-composer/visual-editing-helper-extension.md)
* For the Properties option, which is a Target Premium feature: Target Premium (c-intro/intro.md)
* For more information about the Properties option: Enterprise user permissions (administrating-target/c-user-management/property-channel/property-channel.md)
* To deliver the same experience on similar pages with Page Delivery: Include the same experience on similar pages (c-experiences/c-visual-experience-composer/temtest.md)
* To configure how Target generates CSS selectors (Site Preferences) and the viewports defined in Administration: Configure the Visual Experience Composer (administrating-target/visual-experience-composer-set-up.md)
* To add pages to the activity with Add Additional Pages: Multipage activity (c-experiences/c-visual-experience-composer/multipage-activity.md)
* For the Recommendation component: Recommendation (c-recommendations/recommendations-as-an-offer.md)
* For the Experience Fragment component: Experience Fragment (c-integrating-target-with-mac/aem/experience-fragments-aem.md)
* For the HTML Offer component: HTML Offer (c-experiences/c-manage-content/manage-content.md)
* When setting up click tracking, where the DOM path feature is also available: click tracking (c-activities/r-success-metrics/click-tracking.md)
* For a summary of the key UI changes for Activities, Recommendations and the VEC: Target Standard/Premium 25.2.1 (February 17, 2025) release notes (r-release-notes/release-notes-for-previous-releases.md)
* For a summary of the key UI changes for the Offers Library: Target Standard/Premium 25.1.1 (January 9, 2025) release notes (r-release-notes/release-notes-for-previous-releases.md)
* For a brief overview to get familiar with Target: Understand the Target UI (c-intro/understand-the-target-ui.md)
* For answers to common questions about the new Target UI and the VEC: Target UI update FAQs (c-intro/updated-ui-faq.md)

**Personas:**

* **marketer:** Can manage the experiences of an activity in the Experiences rail (view, add, rename, duplicate, delete or redirect to URL). Can insert components such as Image, HTML, Heading, Paragraph, Link, Recommendation, Experience Fragment or HTML Offer. Can edit images, text and HTML in the Design canvas. Can switch between Browse and Design modes, select viewports, and use the DOM path to select parent, sibling or child elements. The page states that the available options vary with the activity type and that Properties is a Target Premium feature. Where: "VEC UI overview".

**Onboarding:**

* **Level:** Intermediate
* **First minimal step:** Click the component to add, to highlight it. Drag it over an existing page element in the Design canvas, and choose to replace the selected element or to insert the component before or after it.
* **Success check:** The changes appear in the Modifications rail, which shows all the changes made to the page in the VEC.
* **Previous:** The updated VEC requires this extension, which is available on the Chrome Web Store: Visual Editing Helper extension (c-experiences/c-visual-experience-composer/r-troubleshoot-composer/visual-editing-helper-extension.md)

+++

<!-- ai-section-version: 1 | source-hash: e14bcc5c -->
