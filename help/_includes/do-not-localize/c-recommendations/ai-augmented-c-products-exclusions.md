---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** Exclusions in Adobe Target Recommendations are subsets of products or content that should not be recommended to visitors, defined once and applied to every Recommendations activity in the account.

**Intents:**

* Create an exclusion in Recommendations.
* Preview the contents of an exclusion in a chosen environment.
* Edit, copy, or delete an exclusion from the Exclusions list.
* Identify which products or content to exclude from recommendations.

**Glossary:**

* **Exclusion** *(product-specific)*: a subset of products or content that should not be recommended to visitors.
* **Number of Items** *(product-specific)*: the number reported for each exclusion on the Exclusions list view, which is the number of products matching the rules for that exclusion within the configured default Recommendations host group (environment).

**Guardrails:**

* Exclusions are available across the entire account.
* Exclusions apply to all activities across the account, and no exclusion group can be assigned during activity creation.
* Exclusion rules are applied globally to all environments.

**Terminology:**

* Canonical name: Exclusion (Recommendations).
* Do not confuse: "Exclusions" ≠ "Collections". Collections are selected for each experience when a Recommendations activity is created, whereas exclusions apply to all activities across the account.

**FAQ:**

* **What is an exclusion in Recommendations?** An exclusion is a subset of products or content that should not be recommended to visitors.
* **Can I assign an exclusion group when I create an activity?** No, no exclusion group can be assigned during activity creation. Exclusions apply to all activities across the account.
* **Do exclusion rules apply to every environment?** Yes, exclusion rules are applied globally to all environments.
* **How do I define the products that an exclusion identifies?** Use the rule builder: select a parameter in the Rules list, select an operator, and then enter one or more values, separated by commas.
* **What does the Number of Items on the Exclusions list view show?** It shows the number of products matching the rules for that exclusion within the configured default Recommendations host group (environment).

**Examples:**

Exclusions are typically used for:

* Products that have been discontinued.
* Items from a catalog that is no longer available. For example, when only the Fall and Winter catalog should be present online, any item from the Summer catalog cannot be purchased.
* Items that might be inappropriate to recommend on most pages or screens (adult products, NC-17 movies, and so forth).
* Products with incomplete metadata fields (missing thumbnail, price, or other important metadata).
* Products that should never be recommended, such as a SKU that exists in the system but is not a purchasable item, or a fake SKU that the QA team uses to simulate a purchase without ordering anything.

**Related pages:**

* Details, examples, and use-case scenarios about static and dynamic exclusion rules: Use Dynamic and Static Inclusion Rules (c-recommendations/c-algorithms/use-dynamic-and-static-inclusion-rules.md)
* To understand the environments in which an exclusion is previewed and to which exclusion rules apply globally: environments (administrating-target/environments.md)
* To understand the default Recommendations host group (environment) that the Number of Items on the Exclusions list view refers to: host group (administrating-target/hosts.md)

**Personas:**

* **marketer:** Can define an exclusion once so that it applies to every Recommendations activity in the account. Can select the Show Filters icon and choose an environment from the Environment drop-down list to preview the contents of the exclusion in that environment. Can select Create Exclusion, type a Name, optionally enter a description, and use the rule builder to select a parameter in the Rules list, select an operator, and enter one or more values separated by commas. Can then select Create, and use the More Actions icon to Edit, Copy, or Delete an exclusion. Where: "Create an exclusion".

**Onboarding:**

* **Level:** Intermediate
* **First minimal step:** Select Recommendations > Exclusions to display the list of existing exclusions.
* **Next:** Find details, examples, and use-case scenarios about static and dynamic exclusion rules: Use Dynamic and Static Inclusion Rules (c-recommendations/c-algorithms/use-dynamic-and-static-inclusion-rules.md)

+++

<!-- ai-section-version: 1 | source-hash: f9c649de -->
