---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** Explains how to view, edit, delete, and add modifications in the Modifications panel of the Visual Experience Composer (VEC), and how to use custom code.

**Intents:**

* View the actions taken in the Visual Experience Composer (VEC) in the Modifications panel.
* Edit or delete an existing action.
* Add a modification of the type CSS Selector, Mbox, or Custom Code.
* Use custom code to view, edit, and add new actions in the VEC, the Form-based Experience Composer, and the HTML offers editor.
* Troubleshoot custom code.

**Glossary:**

* **Modifications panel** *(product-specific)*: Shows all changes made to the page in the VEC. Each change appears as a separate action or element in the Modifications list.
* **Modification Type** *(product-specific)*: The drop-down list used to choose the type of modification to add: CSS Selector, Mbox, or Custom Code.
* **Custom code** *(product-specific)*: A non-visual interface to view, edit, and add new actions within the VEC, the Form-based Experience Composer, and the HTML offers editor. It supports HTML, scripts, and styles.
* **Experience Templates** *(product-specific)*: Pre-coded samples with configurable inputs, used to execute common marketer use cases. They are provided free to developers and marketers as a starting point, either through the VEC or the Form-based Experience Composer.

**Guardrails:**

* Custom code is currently available for A/B and Experience Targeting (XT) activities only.
* Custom code is disabled for overlay and if a redirect offer is applied.
* Mboxes are no longer supported in the VEC in pages that use at.js 2.*x*.
* When Add Code in the `<HEAD>` Section is selected, add only `<script>` and `<style>` elements. Adding `<div>` tags and other elements might cause remaining `<head>` elements to pop into the `<body>`.
* The execution of multiple custom codes in an activity is not guaranteed to happen in the sequence in which they were created.

**Terminology:**

* Canonical name: Modifications panel. Synonym: "Modifications panel" = "Modifications page".
* Acronym: VEC (Visual Experience Composer)
* Acronym: XT (Experience Targeting)

**FAQ:**

* Which modification types can be added in the Modifications panel? CSS Selector, Mbox, and Custom Code.
* For which activities is custom code available? Custom code is currently available for A/B and Experience Targeting (XT) activities only, and it is disabled for overlay and if a redirect offer is applied.
* How is the Modifications panel opened in the Form-based Experience Composer? Create or edit an HTML offer.
* What can be done instead of an Mbox modification when at.js 2.*x* is used? Add a CSS Selector modification and add the content on the selector that the mbox was using; use form-based activities; or use at.js 1.*x* in the VEC.
* Can more than one custom code be added? Yes. More than one custom code can be added, and each one can optionally be named.

**Troubleshooting:**

* Why is custom code not executed when using `triggerView`? Custom Code offers in the VEC are not re-rendered when `triggerView()` is called with `{page: false}` as the option.
* What does the warning that an action cannot be applied due to structural changes in a page mean? The structure of the page has changed since the activity was last saved. The missing selectors might be reached using Browse mode. Adobe recommends deleting and then re-creating each experience to ensure that the content looks as expected.
* What does the warning "Deleting this action may impact subsequent actions" mean? Each change creates a new element in the Modifications panel. If an element is created and then modified by a second action, deleting the original element leaves the second action with nothing to modify, so the change no longer works and does not affect the page.
* Why does an element created with `document.write` in a script not appear where expected? Scripts are executed asynchronously. This often causes `document.write` actions to appear in the wrong place on the page. Adobe does not recommend using `document.write` in scripts created in the custom code.
* Why does the JavaScript display errors in the custom code? Any inline JavaScript that is not valid JavaScript shows errors in the custom code.
* Why can a change in the custom code not be undone? Undoing an edit or delete action could cause the experience in the VEC to appear inconsistent with the actions visible in the custom code. The actions in the custom code are in the correct state, and there is no impact on delivery. This is a UI issue. To refresh the experience, save it and open it again, or go to the next step and come back.
* Why does custom code not produce the expected results in Internet Explorer 8? Target no longer supports Internet Explorer 8.

**Examples:**

* Custom Code, JavaScript inline or linked to an external JavaScript file: change the color of an element.
* Custom Code, style inline or linked to an external stylesheet: define a class for an overlay element.
* Custom Code, HTML snippet: create an overlay `<div>` that uses the CSS class defined in the style example.
* Custom Code, swap on DOM-ready, using jQuery: assumes that the website of the customer has jQuery available on the page when Target executes the offers.
* Custom Code, swap on DOM-ready, no jQuery: does not support Internet Explorer 8.
* Custom Code, custom redirect: passes existing parameters, the `s_tnt` parameter (for the legacy integration with Analytics), the referrer parameter, and the mbox session.

**Best practices:**

* Always wrap the custom code in one element. If modifications are needed, make the changes inside this container. If the custom code is no longer needed, leave this container empty, but do not remove it, which ensures that other experience modifications are not affected.
* Do not use the element ID "CDQID" for modifications to the page made in the Code Editor. Target applies this ID to any element on the page that is modified by Target, so it should not be used for further modifications or adjustments in the Code Editor.
* Be careful when using the custom code feature for two activities that target the same URL. The JavaScript is injected into the page from both activities and Target automatically determines the order of delivered content. Make sure that the code does not depend on placement. The author of the code is responsible for making sure that there are no conflicts in the code.

**Related pages:**

* Clicking each element on the page to change it in the VEC: selecting an action (c-experiences/c-visual-experience-composer/viztarget-options.md)
* Opening the Modifications panel in the Form-based Experience Composer: Form-Based Experience Composer (c-experiences/form-experience-composer.md)
* Pre-coded samples for use in custom code: Experience Templates (c-experiences/c-visual-experience-composer/c-vec-code-editor/experience-templates.md)

**Personas:**

* **marketer:** Can use the Modifications panel to view an action taken in the visual composer, edit an existing action with Edit from the advanced menu, delete an existing action with Delete modification, and add a new modification with Add a modification. Where: "Modifications overview".
* **developer:** Can add a Custom Code modification with an optional name, select or deselect Add Code in the `<HEAD>` Section, and add more than one custom code. Custom code supports HTML, scripts, and styles. The page states that custom code is currently available for A/B and Experience Targeting (XT) activities only, and that scripts are run asynchronously, so `document.write` and similar script methods cannot be used. Where: "Custom code".

**Onboarding:**

* **Level:** Experienced
* **First minimal step:** Select Show Modifications to display the Modifications panel for the experience that is selected in the VEC.
* **Next:** Use pre-coded samples in custom code: Experience Templates (c-experiences/c-visual-experience-composer/c-vec-code-editor/experience-templates.md); Open the Modifications panel in the Form-based Experience Composer: Form-Based Experience Composer (c-experiences/form-experience-composer.md)

+++

<!-- ai-section-version: 1 | source-hash: 4ff179f7 -->
