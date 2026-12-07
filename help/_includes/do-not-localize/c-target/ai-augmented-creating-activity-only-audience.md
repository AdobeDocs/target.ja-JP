---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** This page explains how to create an activity-only audience, an audience used only in one activity, while creating an activity in Adobe Target, and what to consider when working with activity-only audiences.

**Intents:**

* Create an activity-only audience from the Targeting page while creating an activity.
* Decide when an activity-only audience is a better choice than a library audience.
* Find out where activity-only audiences can be created.
* Understand the Used and Unused statuses of activity-only audiences.
* Combine multiple audiences into an activity-only audience.
* Find alternatives when exclude rules are needed.

**Glossary:**

* **Activity-only audience** *(product-specific)*: An ad hoc audience created in the Adobe Target three-step guided workflow while creating an activity. It can be reused within the same activity and is not stored in the Audiences Library, so other activities cannot use it.
* **Library audience** *(product-specific)*: An audience whose type is library, as opposed to activity-only.
* **This activity only** *(product-specific)*: The option to select after Create Audience to create an activity-only audience.
* **Used / Unused** *(product-specific)*: The two statuses of an activity-only audience.
* **Visual Experience Composer (VEC)** and **Form-Based Experience Composer** *(product-specific)*: The two composers in which activity-only audiences can be created.

**Guardrails:**

* The type of an audience (library or activity-only) cannot be changed after the audience is saved.
* Unused activity-only audiences display until the activity is saved. If an audience is left unused when the activity is saved, a warning message states that unused activity-only audiences will be deleted.
* Activity-only audiences do not support exclude rules.
* When library audiences are combined (up to 20) into an activity-only audience, include and exclude rules in the individual library audiences can be used even when the combined audience is saved as an activity-only audience.

**Terminology:**

* Canonical name: Activity-only audience — variants: "ad hoc audience", the option "This activity only".
* Canonical name: Visual Experience Composer — Acronym: VEC.
* Do not confuse: "activity-only audience" ≠ "library audience". An activity-only audience is not stored in the Audiences Library.

**FAQ:**

* **Why create an activity-only audience?** It is useful when an audience is needed only once, and it keeps the Audiences Library from being cluttered with audiences that are never used again.
* **Can other activities use an activity-only audience?** No. It can be reused within the same activity, but it is not stored in the Audiences Library, so other activities cannot use it.
* **Are activity-only audiences protected from changes by others in the organization?** They are not visible in the Audiences Library, so they are shielded from unwanted changes by others in the organization.
* **Where can activity-only audiences be created?** In the Visual Experience Composer (VEC) or in the Form-Based Experience Composer.
* **What happens to refinements of existing activities?** They are migrated to activity-only audiences.
* **Can an activity-only audience use exclude rules?** No. Create and use a library audience instead, or combine multiple library audiences into an activity-only audience.
* **Can I change an audience from activity-only to library?** No. The type of an audience cannot be changed after the audience is saved.

**Related pages:**

* Creating an activity, where the activity-only audience is created: activity (c-activities/activities.md)
* Audience rules and their parameters, when dragging attributes into the audience builder: Categories for audiences (c-target/c-audiences/c-target-rules/target-rules.md)
* Using exclude rules with a library audience instead of an activity-only audience: Create and use a library audience (c-target/c-audiences/create-audience.md)
* Combining up to 20 library audiences into an activity-only audience, to use exclude rules: Combine multiple (c-target/combining-multiple-audiences.md)

**Personas:**

* **marketer:** Can create an activity-only audience from the Targeting page while creating an activity. Select the audience, select Replace Audience, then Create Audience and This activity only, type a descriptive audience name and drag and drop attributes into the audience builder. Can combine multiple audiences, up to 20 library audiences, into an activity-only audience to use include and exclude rules. The page states that activity-only audiences do not support exclude rules and that the type of an audience (library or activity-only) cannot be changed after the audience is saved. Where: "Considerations".

**Onboarding:**

* **Level:** Intermediate
* **First minimal step:** While creating an activity, on the Targeting page, select your audience and select Replace Audience from the right-pane menu.

+++

<!-- ai-section-version: 1 | source-hash: fe3c70a9 -->
