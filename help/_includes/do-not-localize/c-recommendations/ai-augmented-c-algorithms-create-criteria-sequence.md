---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** Create a sequence of up to five criteria, and optionally limit the number of items returned, to control the items that appear in Adobe Target Recommendations activities.

**Intents:**

* Create a criteria sequence in Adobe Target Recommendations.
* Order the criteria of a sequence, which typically proceeds from more specific targeting to more general targeting, to define the order in which a design is filled.
* Limit the number of items returned by a criteria in a sequence.
* Reach the Create Criteria Sequence screen from the Criteria library, from the Select Criteria screen when creating a Recommendations activity, or when editing a Recommendations activity.

**Glossary:**

* **Criteria sequence** *(product-specific)*: a sequence of criteria that gives greater control of the items that appear in Adobe Target Recommendations activities. When a criteria does not return enough results to fill the design, the sequence provides additional targeted recommendations instead of more generic backup recommendations.
* **Sequence order** *(product-specific)*: defines the order in which a design is filled. If Criteria 1 does not have enough recommendations to fill the design, the remaining slots are filled with Criteria 2, and so on.
* **Limit the number of items returned** *(product-specific)*: an option of the Criteria Sequence section that limits the number of items returned.

**Guardrails:**

* A criteria sequence contains up to five criteria.
* The number of items specified with Limit the number of items returned is between 1 and 50.
* Criteria sequences cannot be used with Recommendations activities created before the October 2016 Release of Target Premium.

**Prerequisites and permissions:**

* To create a criteria sequence, first create the criteria to include in the sequence.

**Terminology:**

* Canonical name: Criteria sequence
* Synonyms: "Limit the number of items returned" = "slot level control" (the page says the option is sometimes called "slot level control")

**FAQ:**

* **How many criteria can a criteria sequence contain?** Up to five criteria can be added to a sequence.
* **What happens when a criteria does not return enough results to fill the design?** The remaining slots are filled with the next criteria of the sequence, so the sequence provides additional targeted recommendations instead of more generic backup recommendations.
* **How many items can be specified with Limit the number of items returned?** Between 1 and 50 items.
* **Is Limit the number of items returned required?** No. Enabling Limit the number of items returned is an optional step.
* **Can criteria sequences be used with any Recommendations activity?** No. Criteria sequences cannot be used with Recommendations activities created before the October 2016 Release of Target Premium.

**Examples:**

* Possible sequence order for a product page: Based on current item, from the same brand; Based on current item, from all brands; Based on content similarity; Based on top sellers; Based on most-viewed items across the site.
* Possible sequence order for a home page: Based on visitor's last purchase; Based on visitor's favorite item; Based on visitor's favorite category; Based on top sellers; Based on most-viewed across site.
* Use Case 1 for Limit the number of items returned, a mix of different kinds of items in a single recommendations tray, for example a mix of outerwear (jackets) and tops (shirts, T-shirts): use a collection for the activity that includes all the product types that can appear in any slot of the design, set up the first criteria with a static filter that includes only outerwear and the second criteria with a static filter that includes only tops, add both criteria to a criteria sequence, and limit the first criteria to 2 slots.
* Use Case 2 for Limit the number of items returned, a mix of both alternative items and complementary items: set up one criteria to use a viewed/viewed algorithm and a dynamic filter that limits the recommended items to the category of the current item, set up the second criteria to use a viewed/bought algorithm and a dynamic filter that includes only recommended items that do not match the category of the current item, add both criteria to a sequence, and limit the first criteria to 2 slots.

**Related pages:**

* To create the criteria to include in the sequence: Create criteria (c-recommendations/c-algorithms/create-new-algorithm.md)
* To fill in the basic information when creating a criteria sequence: Basic Information (c-recommendations/c-algorithms/create-new-algorithm.md)
* To enable the backup content options when creating a criteria sequence: Backup Content options (c-recommendations/c-algorithms/create-new-algorithm.md)
* For more information about recommendation logic options: Get started with Criteria (c-recommendations/c-algorithms/algorithms.md)

**Personas:**

* **marketer:** Can create a criteria sequence by adding up to five criteria, selecting each one on the Select Criteria screen, and using the Search box and filter option to find it. Can optionally enable Limit the number of items returned and specify between 1 and 50 items. Can enable Backup Content options and then select Create. Where: "Create a criteria sequence".

**Onboarding:**

* **Level:** Intermediate
* **First minimal step:** Select Recommendations > Criteria, then select Create Criteria > Create Criteria Sequence.
* **Success check:** The criteria sequence displays in the Criteria list.
* **Previous:** Create the criteria to include in the sequence first: Create criteria (c-recommendations/c-algorithms/create-new-algorithm.md)
* **Next:** For more information about recommendation logic options: Get started with Criteria (c-recommendations/c-algorithms/algorithms.md)

+++

<!-- ai-section-version: 1 | source-hash: 843cedad -->
