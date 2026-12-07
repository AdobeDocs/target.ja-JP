---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** The page explains how to use the Visual Experience Composer (VEC) to create experiences and target them to audiences in an Experience Targeting activity, how to put them in order, and how to rename, edit, duplicate, or delete them.

**Intents:**

* Create a targeted experience in an Experience Targeting activity.
* Assign one or more audiences to an experience.
* Change the order of audience and experience pairs.
* Rename an experience.
* Edit an experience.
* Duplicate or delete an experience.

**Glossary:**

* **Visual Experience Composer (VEC)** *(product-specific)*: The Adobe Target visual interface for editing the experiences on your page in an Experience Targeting activity.
* **Experience Targeting (XT) activity** *(product-specific)*: The activity type in which experiences are targeted to audiences.
* **Experience A**: The default experience shown in step one (Experiences) of the three-part guided workflow, with an All Visitors audience.
* **All Visitors**: The audience of the default Experience A. An experience targeted to All Visitors can be used as the last experience in the activity to "catch" any visitors that have not fallen into any other experience.
* **Add Audience dialog box**: The dialog box that displays when you select Add to create an additional experience. Select the audience in it before you add the experience.
* **Audience library**: The place that contains audiences that were previously defined, including some common audiences that are pre-built as a part of Target.
* **Audience and experience pair**: An audience with the experience targeted to it. You can drag and drop pairs to arrange them in order.
* **Experiences column**: The column displayed on the right side when you select the Reorder icon or when you select an experience in the diagram.

**Guardrails:**

* By default, the VEC does not allow changes to elements containing JavaScript, such as rotating banners. You can disable JavaScript to alter those elements using the VEC.
* Visitors are evaluated for experiences in order, from top to bottom. If a visitor falls into the first audience and experience pair, the first experience is delivered. Experience Targeting assumes that order matters.
* If you have an All Visitors audience, ensure that it is not the first audience in the diagram.
* Images hosted elsewhere than your main page (such as an image hosted on `akamai.net` and delivered on `adobe.com`) do not display in the thumbnail of the page shown in the flow diagram. You can still deliver such an image.

**Terminology:**

* Canonical name: Visual Experience Composer — Acronym: VEC
* Canonical name: Experience Targeting — Acronym: XT

**FAQ:**

* **How do I create an additional experience in an Experience Targeting activity?** Select Add, select one or more audiences in the Add Audience dialog box, then select Assign Audience. Then select the elements to change and make the changes for the new experience.
* **Which experience does a visitor receive when several audiences match?** Visitors are evaluated for experiences in order, from top to bottom, and the first matching audience and experience pair delivers its experience.
* **How do I reorder experiences?** Select the Reorder icon to display the Experiences column on the right side, then rearrange the experiences. You can also drag and drop audience and experience pairs.
* **How do I rename, edit, duplicate, or delete an experience?** Select an experience in the diagram to display the Experiences column, then use Rename, Edit, Duplicate, or Delete.
* **Can I combine audiences instead of creating a new one?** Yes. In addition to selecting an existing audience, you can combine multiple audiences to create on demand combined audiences.
* **When are audiences imported?** Audiences are automatically imported in the background when you open the audience list and the imported audiences are more than ten minutes old.

**Examples:**

* Audiences that are not mutually exclusive: with experience A = United States, experience B = San Francisco, and experience C = California, all users from the United States qualify for experience A, even if they are in San Francisco or elsewhere in California. You can reorder the pairs from most restrictive to least restrictive (San Francisco > California > United States) without recreating the entire activity.

**Related pages:**

* When creating an Experience Targeting activity: creating an Experience Targeting activity (c-activities/t-experience-target/t-xt-create/xt-create.md)
* For the list of actions that can be performed on an element to change the experience: Visual Experience Composer Options (c-experiences/c-visual-experience-composer/viztarget-options.md)
* To create a new audience: create a new audience (c-target/c-audiences/create-audience.md)
* To combine multiple audiences into an on demand combined audience: Combining Multiple Audiences (c-target/combining-multiple-audiences.md)

**Personas:**

* **marketer:** Can create targeted experiences in an Experience Targeting activity. Can start from the default Experience A with the All Visitors audience, select Add, choose one or more audiences in the Add Audience dialog box, and select Assign Audience. Can reorder audience and experience pairs with the Reorder icon, and rename, edit, duplicate or delete an experience. The page states that visitors are evaluated for experiences in order, from top to bottom, so All Visitors should not be the first audience in the diagram. Where: "Create targeted experiences".

**Onboarding:**

* **Level:** Intermediate
* **First minimal step:** Select the elements that you want to change in the Visual Experience Composer and make the desired changes, which apply to Experience A.
* **Success check:** After you assign an audience, Experience B displays and is targeted to that audience, and when you select Next the activity diagram displays.
* **Previous:** When creating an Experience Targeting activity: creating an Experience Targeting activity (c-activities/t-experience-target/t-xt-create/xt-create.md)

+++

<!-- ai-section-version: 1 | source-hash: e805178a -->
