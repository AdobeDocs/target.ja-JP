---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** Promotions place specific items in a Recommendations design, in addition to the items recommended by the criteria, and the promotion type determines the sort order of the promoted items.

**Intents:**

* Add promoted items to a Recommendations design with the Front Promotion or Back Promotion toggle.
* Set the Number of design slots used for promoted items.
* Set a Start date and an End date for the promoted items.
* Select a Promotion Type: List of items, Promote by attribute, or Promote a collection.
* Find the default sort and the backup sort of the promoted items for each promotion type.
* Randomize which promoted items display in the design with Randomize Item Order.

**Glossary:**

* **Promotion** *(product-specific)*: places specific items in a Recommendations design, in addition to the items recommended by the criteria. Promotions use available slots in the design and take precedence over criteria results and backup recommendations.
* **Front Promotion / Back Promotion** *(product-specific)*: toggles on the Options page used to add a promotion. Promotions can be inserted both before and after the criteria results.
* **Number of design slots**: the number of slots in the design that are used for promoted items. Each slot that is used becomes unavailable for the recommendations returned based on the criteria.
* **List of items**: a Promotion Type where the `entity.id` values of the items to promote are entered, separated by commas.
* **Promote by attribute**: a Promotion Type where rules define the attributes of the items to promote. It allows dynamic matches through static and dynamic inclusion rules.
* **Promote a collection**: a Promotion Type where a collection of items to promote is chosen. New collections can be created for promotions.
* **Randomize Item Order**: a check box available for the List of items promotion type.
* **`entity.value`**: the attribute on which the default order of Promote by attribute and Promote a collection is based, in descending numeric order.

**Guardrails:**

* Up to 20 design slots can be used for promoted items, depending on the Recommendations design.
* The `entity.value` attribute is of type double and does not accept strings.
* Using promotions changes the CSV structure and output. These changes can affect any external process that involves CSV, such as email.

**FAQ:**

* **What happens when no Start date or End date is set for a promotion?** If no start date is set, the promotion begins immediately. If no end date is set, the promotion runs indefinitely.
* **What are the default sort and the backup sort of the promoted items?** For List of items, the default sort is the order entered in the Target UI or API, and the backup sort is Random (when selected through the UI or API). For Promote by attribute and Promote a collection, the default sort is `entity.value` (descending order) with no randomization.
* **What does Randomize Item Order do?** When the list includes more items than the number of slots set for promotions, this option randomizes which promoted items display in the design. On each hit, Target randomly selects the items enabled for promotions in the template from the entire promotion set. Randomizing the order is not applicable to Promote by attribute and Promote a collection.
* **Which promotion types have a Dynamic filtering option?** Promote by attribute has a Dynamic filtering option. List of items and Promote a collection do not.
* **Can a given item appear twice in a single recommendations tray?** No. Promotions are de-duplicated against the items recommended by the criteria for the activity, so a given item does not appear twice in a single recommendations tray.
* **Which experiences does a promotion apply to?** Promotions are applied to all experiences in the activity.

**Examples:**

* Slots: if a design has six slots and two of them are used for promotions, four slots remain for items recommended based on criteria.
* Ordering promoted items when the entities do not have an `entity.value` attribute (for example, the business does not sell products): a numeric value such as the publishing date can be passed into the `entity.value` attribute, so the promoted items are ordered by the most recent publishing date, in descending order.

**Related pages:**

* For detailed information, examples, and use-case scenarios of Promote by attribute: Use dynamic and static inclusion rules (c-recommendations/c-algorithms/use-dynamic-and-static-inclusion-rules.md)
* To create a new collection to use with Promote a collection: Create a collection (c-recommendations/c-products/collections.md)

**Personas:**

* **marketer:** Can add a promotion with the Front Promotion or Back Promotion toggle and set the Number of design slots. Can also set a Start date and an End date and select a Promotion Type: List of items, Promote by attribute, or Promote a collection. The page states that up to 20 slots can be used, depending on the Recommendations design. Where: "Add a promotion".

**Onboarding:**

* **Level:** Intermediate
* **First minimal step:** On the Options page, select the Front Promotion or Back Promotion toggle.
* **Next:** Selecting the Promote by attribute promotion type: Use dynamic and static inclusion rules (c-recommendations/c-algorithms/use-dynamic-and-static-inclusion-rules.md); Selecting the Promote a collection promotion type: Create a collection (c-recommendations/c-products/collections.md)

+++

<!-- ai-section-version: 1 | source-hash: 700fb674 -->
