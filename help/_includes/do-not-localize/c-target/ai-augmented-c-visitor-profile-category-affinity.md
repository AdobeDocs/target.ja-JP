---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** Category affinity in Adobe Target automatically captures the categories of a site that a visitor views and calculates the visitor's affinity for each category, so that the affinity can be targeted and segmented on.

**Intents:**

* Understand how category affinity captures the categories that a visitor views.
* Pass category information to Target with the `user.categoryId` parameter.
* Understand how the affinity score is calculated by the category affinity algorithm.
* Create an audience that targets visitors based on the categories they view most often.
* Use a category affinity audience in an activity.
* Return the affinities that a visitor has populated with `user.categoryAffinities[]` in a profile script.

**Glossary:**

* **Category affinity** *(product-specific)*: The affinity of a visitor for each category of a site that the visitor views. Target calculates it automatically so that it can be targeted and segmented on.
* **Favorite category**: The category calculated for a visitor from the categories viewed during a session, based on a recency and frequency model.
* **`user.categoryId`** *(product-specific)*: A parameter used to record the categories of products that a user views. It can be passed as an mbox parameter, a URL parameter, or in Target page parameters with a global mbox.
* **`user.categoryAffinities[]`** *(product-specific)*: Used in a profile script to return an array of the affinities that a visitor has populated.
* **`entity.categoryId`** *(product-specific)*: The attribute used for the product and content recommendations of Adobe Target Recommendations.
* **Category affinity audience**: An audience built with the Visitor Profile rule Category Affinity, used to target visitors based on the categories they view most often.

**Guardrails:**

* If a sixth new category is clicked, the lowest scored category of the first five categories is dropped from the calculation.
* When several categories are passed within a single mbox call, the order of categories in `categoryAffinities` is not guaranteed. An arbitrary category is recorded first and receives a score of 10.

**Prerequisites and permissions:**

* `user.categoryId` is required to track the favorite category of a user. `entity.categoryId` is required to base recommendations on the category of the current page or current item. Pass both values to Target to use both capabilities.

**Terminology:**

* Canonical name: Category affinity — related product: Adobe Target (acronym: AT).
* Synonyms: "Favorite Category" = "First Category" (the page states that the two options are equivalent).
* Do not confuse: `user.categoryId` ≠ `entity.categoryId`.
* Evaluators named on the page: Contains (case insensitive), Does Not Contain (case insensitive), Equals.

**FAQ:**

* **How does category affinity capture categories?** Each category page that a visitor views during a session is captured, and the favorite category of the visitor is calculated based on a recency and frequency model.
* **How is the category affinity score calculated?** The algorithm gives ten points for the first category viewed and five points for each category clicked after the first. When a new category is clicked, 1 is subtracted from all previously clicked categories. At the end of the session, all values are divided by 2.
* **Does clicking a category that was already clicked subtract points from other categories?** No. If a category was already clicked (seen), clicking it again does not subtract 1 from all other categories.
* **How do I pass category information to Target?** Pass `user.categoryId` as an mbox parameter in any mbox (including a nested mbox), as a URL parameter, or in Target page parameters with a global mbox.
* **Which categories can I select in a category affinity audience?** Favorite Category, First Category, Second Category, Third Category, Fourth Category or Fifth Category. The "Favorite Category" and "First Category" options are equivalent.
* **Where can a category affinity audience be used?** In any activity. On the Target step of the three-step guided workflow, choose the desired audience.

**Examples:**

* An online seller of musical instruments wants to target sales promotions on bass guitars to visitors who have already expressed interest in guitars in the past. With category affinity, offers can be created that display only to visitors with this category affinity.
* To include an item in multiple categories, separate the categories with a comma: `user.categoryId=clothing,shoes,nike,running,nike clothing,nike shoes,nike running shoes`.
* In a first session, a user views `mens-clothing`, then `accessories`, then `jewelry`, then `accessories` again. The scores at the end of the session are 9 for `accessories`, 8 for `mens-clothing` and 5 for `jewelry`, and after halving they are 4.5, 4 and 2.5.

**Related pages:**

* For more information about `user.categoryAffinities[]`: user.categoryAffinities under Objects and methods in Profile attributes (c-target/c-visitor-profile/profile-parameters.md)

**Personas:**

* **marketer:** Can create a category affinity audience by adding a Visitor Profile rule with Category Affinity and selecting Favorite Category, First Category, Second Category, Third Category, Fourth Category or Fifth Category. Can choose the evaluator Contains (case insensitive), Does Not Contain (case insensitive) or Equals. Can use the audience in any activity, on the Target step of the three-step guided workflow. The page states that Favorite Category and First Category are equivalent. Where: "Create an audience to use category affinity".
* **developer:** Can pass category information to Target with `user.categoryId` as an mbox parameter in any mbox (including a nested mbox), as a URL parameter, or in Target page parameters with a global mbox. Can separate categories with a comma to include an item in multiple categories. Can use `user.categoryAffinities[]` in a profile script to return an array of the affinities that a visitor has populated. The page states that `user.categoryId` is distinct from `entity.categoryId`, so pass both values to use both capabilities. Where: "Glossary".

**Onboarding:**

* **Level:** Intermediate
* **First minimal step:** Pass `user.categoryId` to Target as an mbox parameter, as a URL parameter, or in Target page parameters with a global mbox.
* **Success check:** The page says the categories of products that a user views can be recorded, and that the category affinity (if any) of the user is recorded based on the frequency and recency of visits to the product categories.
* **Next:** To return the affinities that a visitor has populated with user.categoryAffinities[] in a profile script: user.categoryAffinities under Objects and methods in Profile attributes (c-target/c-visitor-profile/profile-parameters.md)

+++

<!-- ai-section-version: 1 | source-hash: 08d79875 -->
