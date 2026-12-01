---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** Use the Visual Experience Composer (VEC) in Adobe Target to create experiences and target them to audiences in an Experience Targeting (XT) activity, put them in order, and rename, edit, duplicate, or delete them.

**Intents:**

* Create targeted experiences in an Experience Targeting activity.
* Assign one or more audiences to an experience.
* Reorder audience and experience pairs in an Experience Targeting activity.
* Rename an experience.
* Edit, duplicate, or delete an experience.

**Glossary:**

* **Visual Experience Composer (VEC)** *(product-specific)*: provides a visual interface for editing the experiences on your page in an Experience Targeting activity.
* **All Visitors** *(product-specific)*: the audience displayed with the default Experience A in step one (Experiences) of the guided workflow.
* **Audience and experience pair**: an audience together with the experience targeted to it, which you can drag and drop to arrange in the desired order.
* **Combined audiences**: audiences that you create on demand by combining multiple audiences, rather than creating a new audience.

**Guardrails:**

* By default, the VEC does not allow changes to elements containing JavaScript, such as rotating banners. You can disable JavaScript to alter those elements using the VEC.
* Images hosted elsewhere (a source other than your main page, such as an image hosted on `akamai.net` and delivered on `adobe.com`) do not display in the thumbnail of the page shown in the flow diagram.
* Visitors are evaluated for experiences in order, from top to bottom. Experience Targeting assumes that order matters. If a visitor falls into the first audience and experience pair, the first experience is delivered.

**Terminology:**

* Canonical name: Experience Targeting activity
* Acronym: XT (Experience Targeting)
* Acronym: VEC (Visual Experience Composer)

**FAQ:**

* How do I target an experience to an audience? Select the audience in the Add Audience dialog box before you add the experience, then click Assign Audience.
* Can I combine multiple audiences? Yes, you can combine multiple audiences to create on demand combined audiences rather than creating a new audience.
* How are audiences imported? Audiences are automatically imported in the background when you open the audience list and the imported audiences are more than ten minutes old.
* In which order are visitors evaluated for experiences? Visitors are evaluated for experiences in order, from top to bottom.
* How do I change the order of experiences? Click the Reorder icon to display the Experiences column on the right side, then rearrange the experiences as desired.
* Can I copy an experience? Yes, Duplicate copies an experience in an Experience Targeting activity so you can make minor changes to it without having to recreate the entire experience.

**Examples:**

* Audiences that are not mutually exclusive in an Experience Targeting activity: with experience A = United States, experience B = San Francisco, and experience C = California, all users from the United States qualify for experience A, even if they are in San Francisco or elsewhere in California. You can reorder the audience and experience pairs from most restrictive to least restrictive (San Francisco > California > United States) without recreating the entire activity.

**Best practices:**

* If you have an All Visitors audience, ensure that it is not the first audience in the diagram.
* An experience targeted to All Visitors can be used as the last experience in the Experience Targeting activity to "catch" any visitors that have not fallen into any other experience.

**Related pages:**

* Creating an Experience Targeting activity (the guided workflow whose step one is Experiences): creating an Experience Targeting activity (c-activities/t-experience-target/t-xt-create/xt-create.md)
* List of actions that can be performed on an element to change the experience: Visual Experience Composer Options (c-experiences/c-visual-experience-composer/viztarget-options.md)
* Creating a new audience instead of selecting one from the audience library: create a new audience (c-target/c-audiences/audiences.md)
* Combining multiple audiences to create on demand combined audiences: Combining Multiple Audiences (c-target/combining-multiple-audiences.md)

**Personas:**

* **marketer:** Can create targeted experiences in an Experience Targeting activity: select elements and make changes in Experience A, select Add to create additional experiences, and select one or more audiences before selecting Assign Audience. Can also combine multiple audiences to create on demand combined audiences. The page states that by default the VEC does not allow changes to elements containing JavaScript, such as rotating banners. Where: "Create targeted experiences".

**Onboarding:**

* **Level:** Intermediate
* **First minimal step:** While creating an Experience Targeting activity, select the elements that you want to change in Experience A and make the desired changes.
* **Success check:** After you select Next when you are finished designing your experiences, the activity diagram displays.
* **Previous:** Creating the Experience Targeting activity that contains these experiences: creating an Experience Targeting activity (c-activities/t-experience-target/t-xt-create/xt-create.md)

+++

<!-- ai-section-version: 1 | source-hash: 3f8955d7 -->
