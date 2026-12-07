---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** Exclusions in Adobe Target Recommendations define a subset of products or content that should not be recommended to visitors, and the page explains how to create and manage them.

**Intents:**
* Understand what an exclusion is and when it is typically used.
* Create an exclusion with the rule builder.
* Preview the contents of an exclusion in a chosen environment.
* Edit, copy or delete an existing exclusion.
* Understand how exclusions differ from collections in scope.

**Glossary:**
* **Exclusion** *(product-specific)*: a subset of products or content that should not be recommended to visitors. Exclusions are available across the entire account.
* **Collection** *(product-specific)*: a selection made for each experience when a Recommendations activity is created.
* **Number of Items** *(product-specific)*: the figure reported for each exclusion in the Exclusions list view. It is the number of products matching the rules for that exclusion within the configured default Recommendations host group (environment).
* **Rules** *(product-specific)*: the Rules list, used in the rule builder, where you select a parameter, then an operator, then enter one or more values to identify the products. Multiple values are separated with commas.

**Guardrails:**
* Exclusions apply to all activities across the account, and no exclusion group can be assigned during activity creation.
* Exclusion rules are applied globally to all environments.

**Terminology:**
* Canonical name: Exclusions (Recommendations > Exclusions)
* Do not confuse: "Exclusion" ≠ "Collection" (a collection is selected for each experience when a Recommendations activity is created; an exclusion applies to all activities across the account).

**FAQ:**
* **What is an exclusion?** It is a subset of products or content that should not be recommended to visitors.
* **Can I assign an exclusion group when I create a Recommendations activity?** No. Exclusions apply to all activities across the account, and no exclusion group can be assigned during activity creation.
* **Do exclusion rules apply to every environment?** Yes. Exclusion rules are applied globally to all environments.
* **How do I preview the contents of an exclusion in an environment?** Click the Show Filters icon, then choose the environment from the Environment drop-down list. By default, results from the default host group are displayed.
* **What can I do with an existing exclusion?** Click the More Actions icon next to it, then choose Edit, Copy or Delete.

**Examples:**
* Typical uses of exclusions: products that have been discontinued; items from a catalog that is no longer available; items that might be inappropriate to recommend on most pages or screens (adult products, NC-17 movies, and so forth); products with incomplete metadata fields (missing thumbnail, price, or other important metadata); products that should never be recommended, such as a SKU that exists in the system but is not a purchasable item, or a fake SKU that the QA team uses to simulate a purchase without ordering anything.
* Catalog example: when only the Fall and Winter catalog should be present online, any item from the Summer catalog cannot be purchased.

**Related pages:**
* For environments: environments (administrating-target/environments.md)
* For detailed information, examples, and use-case scenarios about static and dynamic exclusion rules: Use Dynamic and Static Inclusion Rules (c-recommendations/c-algorithms/use-dynamic-and-static-inclusion-rules.md)
* For the configured default Recommendations host group (environment): host group (administrating-target/hosts.md)

**Personas:**

* **marketer:** Can create an exclusion in Recommendations > Exclusions by selecting Create Exclusion, typing a Name, optionally adding a description, and defining it in the rule builder. In the Rules list, select a parameter, select an operator, and enter one or more values separated by commas. Can use the Show Filters icon and the Environment drop-down list to preview the contents of an exclusion in an environment. Can use the More Actions icon to Edit, Copy, or Delete an exclusion. The page states that exclusions apply to all activities across the account, that no exclusion group can be assigned during activity creation, and that exclusion rules are applied globally to all environments. Where: "Create an exclusion".

**Onboarding:**

* **Level:** Intermediate
* **First minimal step:** Select Recommendations > Exclusions, select Create Exclusion, type a Name, and define the exclusion in the rule builder.
* **Next:** For detailed information, examples, and use-case scenarios about static and dynamic exclusion rules: Use Dynamic and Static Inclusion Rules (c-recommendations/c-algorithms/use-dynamic-and-static-inclusion-rules.md)

+++

<!-- ai-section-version: 1 | source-hash: 0165f6cc -->
