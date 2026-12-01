---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** A design defines how recommendations appear on a page, and this page explains how to create, edit, copy, and delete designs in Adobe Target Recommendations and how to return recommendations as JSON.

**Intents:**

* Create a design from the design library, either from scratch or by copying a default design or an existing design.
* Edit, copy, or delete a custom design.
* Create a non-HTML design for non-Web environments.
* Return recommendations as JSON by using a design in a form-based Recommendations activity.
* Send additional information, such as activity details, Target Profile details, and entity attributes, in the JSON response.

**Glossary:**

* **Design:** defines how recommendations appear on a page. A design can be based on a default design or created as a custom design.
* **Default design:** a design card that the Recommendations > Designs screen displays alongside the designs created in the account.
* **Custom design:** a design created in the account. The edited copy of a default design or of an existing design becomes a new custom design.
* **HTML design:** a design that is wrapped by default with a `<div>` tag to allow for click-tracking in a Web environment.
* **Non-HTML design:** a design for non-Web environments where click-tracking is not possible.
* **Velocity:** the open-source design language used by recommendation designs *(product-specific)*.

**Guardrails:**

* A default design cannot be edited or deleted.
* The maximum number of entities that can be referenced in a design, either hard-coded or through loops, is 99 (hard limit).
* A design that is created inside the Visual Experience Composer (VEC) workflow can only be an HTML design.
* Deleted designs cannot be recovered.
* The usage across accounts must be considered before a design is deleted.

**Terminology:**

* Canonical name: Design. Variants: Designs library, Design library, design library.
* Acronym: VEC (Visual Experience Composer)

**FAQ:**

* **Can a default design be edited or deleted?** No. A default design cannot be edited or deleted. To create a design based on a default design, first copy the design, then edit the copy.
* **What can be done with a custom design?** A custom design can be edited, copied, or deleted.
* **Where can a design be created?** A design can be created during the activity-creation process from within the Visual Experience Composer (VEC), or from the design library outside of activity creation.
* **How is a non-HTML design created?** In the design, slide the HTML Design toggle to the "off" position to use non-HTML code.
* **What is the maximum number of entities that can be referenced in a design?** The maximum is 99, either hard-coded or through loops.
* **What scope do designs have?** Designs are available across the entire account. The usage across accounts must be considered before a design is deleted.

**Examples:**

* Sample design code that returns a list of entity IDs: its purpose is "Return a simple list of recommended entity ids". Its use case is to use this approach if you prefer to do a real-time lookup of entity attribute details (such as inventory, price, rating) from another system (such as a CMS, PIM or ecommerce platform). In the JSON example, the HTML Design option is turned off and a form-based Recommendations activity uses the design.
* A simple comma-delimited list of items can also be sent back by setting up a design with the syntax `$entity1.id, $entity2.id, $entity3.id, $entity4.id, $entity5.id,`.
* Sample design code that returns activity, profile, and entity details: its purpose is "Return a list of entity ids with their associated entity.attributes". Its use case is to use this approach to avoid looking up attribute details after receiving a response from Target. It also returns activity details, Target Profile details (as applicable), and other `entity.attributes` associated with the items returned.

**Related pages:**

* Information about Velocity, the design language used by recommendation designs, when editing the design Code: Customize a design using Velocity (c-recommendations/c-design-overview/customizing-a-template.md)
* Configuring an activity from which JSON responses can be returned: form-based editor (c-experiences/form-experience-composer.md)

**Personas:**

* **marketer:** Can open the Designs library with Recommendations > Designs, copy a default design or an existing design with the More Actions icon and Copy, or select Create Design to start from scratch. Can type a Name, select an optional preview image, and slide the HTML Design toggle to the off position to use non-HTML code. The page states that deleted designs cannot be recovered. Where: "Create a design from the library".
* **developer:** Can paste code such as the sample design code into a design with the HTML Design option turned off, which returns a list of recommended entity IDs as JSON for a form-based Recommendations activity. Can build a sample request with the parameters YOUR_CLIENT_CODE, YOUR_MBOX_NAME, ENTITY_ID, and the optional AT_PROPERTY_TOKEN. The page states that a design created inside the Visual Experience Composer (VEC) workflow can only be an HTML design. Where: "JSON example".

**Onboarding:**

* **Level:** Intermediate
* **First minimal step:** Select Recommendations > Designs to display the Designs library.
* **Next:** Editing the design Code with the Velocity design language: Customize a design using Velocity (c-recommendations/c-design-overview/customizing-a-template.md); Configuring an activity from which JSON responses can be returned: form-based editor (c-experiences/form-experience-composer.md)

+++

<!-- ai-section-version: 1 | source-hash: ba8db9ac -->
