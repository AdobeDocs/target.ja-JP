---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** This page describes the algorithm types, algorithms, and recommendation keys available for basing recommendations in Adobe Target Recommendations activities.

**Intents:**

* Choose an algorithm type (Cart-Based, Popularity-Based, Item-Based, User-Based, or Custom Criteria) and an algorithm that suits a type of page.
* Choose a recommendation key from the Recommendation Key drop-down list.
* Base a recommendation on a custom profile attribute.
* Base Most Viewed by Profile Attribute or Top Sellers by Profile Attribute recommendations on a profile script.
* Understand how Most Viewed Across the Site is scored.
* Understand how Recently Viewed Items, Custom Criteria, and Site Affinity behave.

**Glossary:**

* **Algorithm type** *(product-specific)*: a group of algorithms. Each algorithm type offers its own set of algorithms.
* **Cart-Based** *(product-specific)*: the algorithm type that recommends items based on the contents of the visitor's current cart.
* **Popularity-Based** *(product-specific)*: the algorithm type that recommends items based on their overall popularity across the site, or on their popularity within the favorite or most-viewed category, brand, genre, and so forth of the user.
* **Item-Based** *(product-specific)*: the algorithm type that recommends items that are similar to an item that the user is currently viewing or has recently viewed.
* **User-Based** *(product-specific)*: the algorithm type that recommends items based on the user's behavior.
* **Custom Criteria** *(product-specific)*: the algorithm type that recommends items based on an uploaded custom file.
* **Single Session** *(product-specific)*: for Cart-Based, recommendations based on what other visitors did within a single session.
* **Across Sessions** *(product-specific)*: for Cart-Based, recommendations based on what other visitors did across multiple sessions.
* **Group By Unique Value Of** *(product-specific)*: an option that displays after the Recommendation Logic is selected, when the custom profile attribute does not directly match a single entity ID; it is used to select the entity attribute that matches the chosen key.
* **Site Affinity** *(product-specific)*: recommends items based on the certainty of a relationship between items.

**Guardrails:**

* Cart-Based: the recommendation keys are supplied as comma-separated values in the mbox parameter `cartIds`, and only the first 10 values are considered.
* Recently Viewed Items: the criteria cannot be used for backup recommendations.
* Recently Viewed Items: items excluded by a global exclusion, or not contained in the selected collection, are not displayed.
* Recommendation key Current Item: do not use on null search results pages.
* Recommendation key Current Category: do not use on null search results pages.
* Recommendation key Favorite Category: do not use on null search results pages.
* Recommendation key Last Purchased Item: do not use on product pages or pages relevant to purchases.
* Recommendation key Last Viewed Item: do not use on product pages or pages relevant to purchases.

**Prerequisites and permissions:**

* Recommendation key Current Item: the `entity.id` value must be passed as a parameter in the display mbox.
* Recommendation keys Current Category and Favorite Category: the `entity.categoryId` value must be passed as a parameter to the display mbox.
* Custom Criteria, when the recommendation is determined by an item stored in a visitor's profile (user.x or profile.x attributes): the `entity.id` value must be present in the profile attribute.
* Custom Criteria, when recommendations are based on custom attributes: the custom attribute must be selected first, and then the recommendation type.
* Most Viewed by Profile Attribute and Top Sellers by Profile Attribute: these depend on a profile script to populate the attribute. The script name must begin with the `recsAttribute` prefix so Target stores it as `user.recsAttribute<Name>`.

**Terminology:**

* Canonical name: Recommendation Key (drop-down list from which the recommendation keys and custom profile attributes are selected)
* Do not confuse: "Most Viewed by Profile Attribute" and "Top Sellers by Profile Attribute" group by a visitor profile attribute rather than by item information, as "Most Viewed by Category", "Most Viewed by Item Attribute", "Top Sellers by Category", and "Top Sellers by Item Attribute" do.

**FAQ:**

* **How many cart values does the Cart-Based algorithm type consider?** Only the first 10 values of the mbox parameter `cartIds` are considered.
* **What must be passed for the Current Item recommendation key?** The `entity.id` value must be passed as a parameter in the display mbox.
* **What must be passed for the Current Category and Favorite Category recommendation keys?** The `entity.categoryId` value must be passed as a parameter to the display mbox.
* **Does the recommendation key Last Purchased Item or Last Viewed Item need a parameter?** No. Nothing needs to be passed, because this is captured automatically.
* **Can Recently Viewed Items be used for backup recommendations?** No. The Recently Viewed Items criteria cannot be used for backup recommendations.
* **How are Recently Viewed Items results determined across sites?** The Recently Viewed Items algorithm returns results specific to a given environment: if two sites belong to different environments, each site shows only recently viewed items from the appropriate site; if two sites are in the same environment, the visitor sees the same recently viewed items for both sites.

**Examples:**

* Profile script `recsAttributeRegion`: bases recommendations on the region of the visitor (it uses the mbox parameter `userRegion`).
* Profile script `recsAttributeLoyaltyTier`: bases recommendations on the loyalty tier of the visitor (it uses the mbox parameter `visitorLoyaltyTier`).
* Custom recommendation key: recommended movies are displayed based on the movie that a visitor most recently added to the queue, by selecting the custom profile attribute (for example, "Last Show Added to Watchlist") from the Recommendation Key drop-down list.
* Custom recommendation key with Top Sellers: to display the top-selling items of the favorite brand of a visitor, select the custom profile attribute "Favorite Brand", select Top Sellers as the Recommendation Logic, and select the entity attribute that matches the key in the Group By Unique Value Of option ("Favorite Brand" matches `entity.brand`).
* Most Viewed Across the Site scoring: 10 points for first product view, 5 points for every subsequent view, and all values are divided by 2 at the end of a session. Viewing surfboard A then surfboard B in one session results in A: 10, B: 5; when the session ends, A: 5, B: 2.5; if the same items are viewed in the next session, A: 15, B: 7.5.
* Recently Viewed Items: a multinational company with multiple businesses, where a visitor might view items across multiple digital properties, can limit recently viewed items to the property where they were viewed.
* Custom Criteria use cases: recommend movies from a custom-curated list, but only if the visitor has not already watched them; run an offline algorithm and use the results to power the recommendations, while ensuring that out-of-stock items are never recommended; include only items that are from this visitor's favorite category.
* Site Affinity: with a very strong affinity set and a design that includes five items, three of which meet the strength of connection threshold, the two items that do not meet the minimum strength requirements are not displayed and are replaced by the defined backup items.

**Best practices:**

* Recently Viewed Items: when using a Recently Viewed Items criteria, the "All Collections" setting should generally be used.
* Site Affinity: a weak site affinity might give the best results for customers with diverse product collections and diverse site behaviors.

**Related pages:**

* For a summary of the algorithm types and their algorithms: Get started with Criteria (c-recommendations/c-algorithms/algorithms.md)
* For more information about creating criteria and defining its algorithm types and algorithms: Create criteria (c-recommendations/c-algorithms/create-new-algorithm.md)
* For setting content similarity rules when Items with Similar Attributes or Media with Similar Attributes is selected: Content Similarity (c-recommendations/c-algorithms/create-new-algorithm.md)
* For the environment that Recently Viewed Items results are specific to: environment (administrating-target/hosts.md)
* For using collections with Recently Viewed Items and Custom Criteria criteria: Collections (c-recommendations/c-products/collections.md)
* For using exclusions with Recently Viewed Items and Custom Criteria criteria: exclusions (c-recommendations/c-products/exclusions.md)
* For using inclusions (including the special rules for Price and Inventory) with Recently Viewed Items and Custom Criteria criteria: inclusions (c-recommendations/c-algorithms/use-dynamic-and-static-inclusion-rules.md)

**Personas:**

* **marketer:** Can base recommendations on the value of a custom profile attribute by selecting it from the Recommendation Key drop-down list and then selecting the Recommendation Logic, for example People Who Viewed This, Viewed That. Can specify how Recommendations matches an entity when the custom profile attribute does not directly match a single entity ID. For example, with Favorite Brand as the custom attribute and Top Sellers as the Recommendation Logic, the Group By Unique Value Of option displays and the entity attribute that matches the chosen key is selected (Favorite Brand matches `entity.brand`). Where: "Custom recommendation key".

**Onboarding:**

* **Level:** Intermediate
* **First minimal step:** Select the custom profile attribute from the Recommendation Key drop-down list, then select the Recommendation Logic.

+++

<!-- ai-section-version: 1 | source-hash: 727977bb -->
