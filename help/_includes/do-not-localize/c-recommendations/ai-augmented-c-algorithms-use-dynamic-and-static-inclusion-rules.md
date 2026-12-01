---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** Inclusion rules narrow the items that can appear in Adobe Target Recommendations by adding dynamic or static filtering rules to criteria and promotions.

**Intents:**

* Add a filtering rule to criteria.
* Add a filtering rule to a promotion.
* Choose between dynamic filtering (Entity Attribute Matching, Profile Attribute Matching, Parameter Matching) and filtering by value (Static Filter).
* Choose an operator for a filtering rule.
* Select the action to perform when a value is empty.
* Check whether the attributes on the left-hand side and the right-hand side of a rule are compatible at runtime.

**Glossary:**

* **Inclusion rules**: rules that narrow the items that can appear in recommendations. They are created for criteria and promotions in Adobe Target, with dynamic or static filtering rules. *(product-specific)*
* **Dynamic inclusion rules**: rules that deliver recommendations by matching an attribute in a profile parameter of the user or in an mbox call. *(product-specific)*
* **Static inclusion rules**: rules that limit which items are included in the recommendation, instead of using collections. *(product-specific)*
* **Dynamic Filtering**: the group of filtering options made of Entity Attribute Matching, Profile Attribute Matching, and Parameter Matching. *(product-specific)*
* **Filter by Value**: the group of filtering options that contains Static Filter. *(product-specific)*
* **Entity Attribute Matching**: filters dynamically by comparing a pool of potential recommended items to a specific item that the visitor has interacted with. *(product-specific)*
* **Profile Attribute Matching**: filters dynamically by comparing items (entities) against a value in the profile of the visitor. *(product-specific)*
* **Parameter Matching**: filters dynamically by comparing items (entities) against a value in the request (API or mbox). *(product-specific)*
* **Static Filter**: filters by one or more static values that are entered manually. *(product-specific)*

**Guardrails:**

* Any number of dynamic inclusion rules can be created. The inclusion rules are joined with an AND operator, so all rules must be met for an item to be included in a recommendation.
* The "list" operators require that both the entities and the profile attributes are stored as arrays. A comma-separated list does not work.
* With the operators **list contains an item in** (list on the right side) and **list does not contain an item in** (list on the right side), a list is expected on the right side of the rule.
* With the operators **list contains an item in** (lists on both sides), **list does not contain an item in** (lists on both sides), **list contains all items in**, and **list does not contain all items in**, a list is expected on both sides of the rule.
* Different data type attributes might not be compatible in dynamic criteria or promotions at runtime with the "equals" and "does not equal" operators. When the left-hand side has predefined attributes or custom attributes, choose Value, Margin, Inventory, and Environment values on the right-hand side carefully.

**Applicability:**

* The options available in the **Static Filter** drop-down list vary depending on the selected industry vertical and recommendation key.
* The process, the use cases, and the examples are similar for criteria and promotions.
* Operators **equals any of**, **does not equal any of**, **is greater than or equal to any of**, **is less than or equal to any of**, **contains any of**, **does not contain any of**, **starts with any of**, and **ends with any of** are available with Entity Attribute Matching, Profile Attribute Matching, Parameter Matching, and Static Filter.
* Operator **is between** is available with Entity Attribute Matching, Profile Attribute Matching, and Parameter Matching.
* Operators **list contains an item in** (list on the right side) and **list does not contain an item in** (list on the right side) are available with Profile Attribute Matching and Parameter Matching.
* Operators **list contains an item in** (lists on both sides), **list does not contain an item in** (lists on both sides), **list contains all items in**, and **list does not contain all items in** are available with Entity Attribute Matching, Profile Attribute Matching, and Parameter Matching.

**Terminology:**

* Canonical names: Dynamic Filtering, Filter by Value, Entity Attribute Matching, Profile Attribute Matching, Parameter Matching, Static Filter.
* Do not confuse: "dynamic inclusion rules" ≠ "static inclusion rules". Dynamic inclusion rules adapt to the visitor or to the request, whereas static inclusion rules use fixed values.

**FAQ:**

* **How do I add a filtering rule to criteria?** While creating criteria, click Add Filtering Rule under Inclusion Rules, then in the "What other rules should the recommendation obey" box, click the Static Filter drop-down list and select the desired option.
* **How do I add a filtering rule to a promotion?** Select Promote by Attribute while creating the promotion, then click Add Filtering Rule.
* **What happens when several dynamic inclusion rules are created?** The inclusion rules are joined with an AND operator, so all rules must be met for an item to be included in a recommendation.
* **What can be done when a value is empty with Entity Attribute Matching, Profile Attribute Matching, and Parameter Matching?** The "If x is Empty" drop-down list specifies the action to perform when the criteria has empty values: hover over the gear icon, then choose Ignore this filtering rule, Do not show any results for this criteria (criteria only), Do not promote any items (promotions only), or Use a static value. Ignore this filtering rule is available for Profile Attribute Matching and Parameter Matching, and it is the default for both. Do not show any results for this criteria and Do not promote any items are the default for Entity Attribute Matching and are how Target handled empty values before this option was added. Previously, no results were returned if a value was empty.
* **Which operators need arrays?** The "list" operators require that both the entities and the profile attributes are stored as arrays. A comma-separated list does not work.

**Examples:**

* Dynamic filtering for a "Most Popular Criteria" recommendation: from the set of returned recommendations, any recommendation can be filtered out (in real time) against an attribute that is passed when the user accesses a page where the recommendations are displayed.
* Operator **list contains an item in** (list on the right side), used to recommend items that are available only in the geographic area of the visitor: `availableGeographies list contains an item in user.currentGeography`
* Operator **list does not contain an item in** (list on the right side), used so that items that the visitor has recently viewed and has shown no interest in are not promoted: `id is not contained in list user.lastViewedItems`
* Operator **list contains an item in** (lists on both sides), used to recommend games that are associated with one of the favorite teams of the visitor: `teamsPlaying list contains an item in user.favoriteTeams`
* Operator **list does not contain an item in** (lists on both sides), used to exclude items that are available only to adult visitors, such as tobacco and alcohol: `itemType is not contained in list mbox.prohibitedTypes`
* Operator **list contains all items in**, used so that the visitor profile must contain all the required skills before a job is recommended to the visitor: `profile.jobSeekerSkills contains all items in entity.requiredSkills`
* Operator **list contains all items in**, used so that the visitor profile must contain all the required ingredients before a recipe is recommended to the visitor: `profile.ingredientsInPantry contains all items in recipe.ingredientsRequired`
* Operator **list does not contain all items in**, used so that a game is not recommended if the teams that the visitor does not want to view are playing: `profile.leastfavoriteTeams does not contain all items in entity.teamsPlaying`
* Rules that are compatible at runtime: `value - is between - 90% and 110% of current item's - value` and `inventory - equals - current item's - inventory`.
* Rules that might not be compatible at runtime: `salesValue - is between - 90% and 110% of current item's - value` and `storeInventory - equals - current item's - inventory`.

**Related pages:**

* To create criteria before adding a filtering rule: creating criteria (c-recommendations/c-algorithms/create-new-algorithm.md)
* To create a promotion before adding a filtering rule: creating the promotion (c-recommendations/t-create-recs-activity/adding-promotions.md)
* To filter dynamically by comparing a pool of potential recommended items to a specific item that the visitor has interacted with: Entity Attribute Matching (c-recommendations/c-algorithms/entity-attribute-matching.md)
* To filter dynamically by comparing items (entities) against a value in the profile of the visitor: Profile Attribute Matching (c-recommendations/c-algorithms/profile-attribute-matching.md)
* To filter dynamically by comparing items (entities) against a value in the request (API or mbox): Parameter Matching (c-recommendations/c-algorithms/parameter-matching.md)
* To filter by one or more static values that are entered manually: Static Filter (c-recommendations/c-algorithms/static-value.md)

**Personas:**

* **marketer:** Can add a filtering rule while creating criteria, by selecting Add Filtering Rule under Inclusion Rules, then selecting the desired option in the Static Filter drop-down list. Can add a filtering rule to a promotion by selecting Promote by Attribute while creating the promotion, then selecting Add Filtering Rule. The page states that the available options vary depending on the selected industry vertical and recommendation key. Where: "Add filtering rules".

**Onboarding:**

* **Level:** Intermediate
* **First minimal step:** While creating criteria, select Add Filtering Rule under Inclusion Rules.
* **Next:** Filter by comparing items to a specific item the visitor interacted with: Entity Attribute Matching (c-recommendations/c-algorithms/entity-attribute-matching.md); Filter by comparing items to a value in the visitor profile: Profile Attribute Matching (c-recommendations/c-algorithms/profile-attribute-matching.md)

+++

<!-- ai-section-version: 1 | source-hash: 145ae7a7 -->
