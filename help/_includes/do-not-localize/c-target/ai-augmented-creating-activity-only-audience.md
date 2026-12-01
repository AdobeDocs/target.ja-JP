---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** Create an activity-only audience from within the Adobe Target three-step guided workflow while creating an activity, for an audience that you want to use only once and not store in the Audiences Library.

**Intents:**

* Create an activity-only audience while creating an activity.
* Decide between an activity-only audience and an audience stored in the Audiences Library.
* Work with the Used and Unused statuses of activity-only audiences.
* Use exclude rules when an activity-only audience does not support them.
* Combine multiple audiences to create activity-only audiences.

**Glossary:**

* **Activity-only audience** *(product-specific)*: an ad hoc audience created from within the Adobe Target three-step guided workflow while creating an activity. It can be used in other places within the same activity, but it is not stored in the Audiences Library for use in other activities and it is not visible in the Audiences Library.
* **Used / Unused** *(product-specific)*: the two statuses of an activity-only audience.
* **Audiences Library** *(product-specific)*: where audiences are stored for use in other activities. Activity-only audiences are not stored there.
* **Visual Experience Composer (VEC)** *(product-specific)* and **Form-Based Experience Composer**: the two composers in which you can create activity-only audiences.

**Guardrails:**

* Activity-only audiences do not support exclude rules.
* After saving the audience, you cannot change the audience type.
* Unused activity-only audiences display until the activity is saved. If left unused and you try to save the activity, a warning message displays informing you that unused activity-only audiences will be deleted.
* To use exclude rules, create and use a library audience instead of an activity-only audience, or combine multiple (up to 20) library audiences into an activity-only audience. When combining audiences, include and exclude rules in individual library audiences can be used even when the combined audience is saved as an activity-only audience.

**Terminology:**

* Canonical name: activity-only audience. Variant: ad hoc audience.
* Acronym: VEC (Visual Experience Composer)

**FAQ:**

* **Where can I create an activity-only audience?** From within the Adobe Target three-step guided workflow while creating an activity, in the Visual Experience Composer (VEC) or in the Form-Based Experience Composer.
* **Are activity-only audiences visible in the Audiences Library?** No. Activity-only audiences are not visible in the Audiences Library, so they are shielded from unwanted changes by others in your organization.
* **Can I use exclude rules in an activity-only audience?** No, activity-only audiences do not support exclude rules. You can create and use a library audience instead, or combine multiple (up to 20) library audiences into an activity-only audience.
* **Can I change the audience type after saving the audience?** No, after saving the audience, you cannot change the audience type.
* **What happens if an activity-only audience is left unused when I save the activity?** If left unused and you try to save the activity, a warning message displays informing you that unused activity-only audiences will be deleted.
* **What happens to refinements for existing activities?** Refinements for existing activities are migrated to activity-only audiences.

**Related pages:**

* Creating an activity that uses an activity-only audience: activity (c-activities/activities.md)
* Configuring each type of audience rule: Categories for Audiences (c-target/c-audiences/c-target-rules/target-rules.md)
* Creating activity-only audiences from multiple audiences: combine multiple audiences (c-target/combining-multiple-audiences.md)
* Using exclude rules instead of an activity-only audience: Create and use a library audience (c-target/c-audiences/create-audience.md)
* Using exclude rules by combining library audiences into an activity-only audience: Combine multiple (c-target/combining-multiple-audiences.md)

**Personas:**

* **marketer:** Can create activity-only audiences in the Visual Experience Composer (VEC) or in the Form-Based Experience Composer, and combine multiple audiences to create activity-only audiences. Can view audience definition details on a pop-up card accessed from the audience picker without opening the audience. Activity-only audiences have a status of Used or Unused. The page states that activity-only audiences do not support exclude rules, and that after saving the audience, you cannot change the audience type. Where: "Considerations".

**Onboarding:**

* **Level:** Intermediate
* **First minimal step:** While creating an activity, on the Targeting page, select the three vertical ellipses, then select Replace Audience.
* **Previous:** While creating an activity, before creating the audience: activity (c-activities/activities.md)
* **Next:** To use exclude rules, use a library audience instead: Create and use a library audience (c-target/c-audiences/create-audience.md); To use exclude rules, combine library audiences into an activity-only audience: Combine multiple (c-target/combining-multiple-audiences.md)

+++

<!-- ai-section-version: 1 | source-hash: 56bead9f -->
