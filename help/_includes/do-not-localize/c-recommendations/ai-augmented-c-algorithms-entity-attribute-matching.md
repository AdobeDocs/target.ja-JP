---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** Entity Attribute Matching filters recommendations dynamically in Adobe Target Recommendations by comparing a pool of potential recommended items to a specific item that the visitor has interacted with, so that only the items that match an attribute of that item are recommended.

**Intents:**
* Understand what Entity Attribute Matching does and which items it can match.
* Recommend items based on brand with a single dynamic inclusion rule.
* Promote more expensive items from the same category and the same brand to up-sell a visitor.
* Promote private-label products by mixing dynamic and static filters.

**Glossary:**
* **Entity Attribute Matching** *(product-specific)*: an inclusion rule that recommends only the items that match an attribute of an item that the visitor has interacted with.

**Prerequisites and permissions:**
* For the recommendations based on brand: the `entity.brand` value must be delivered in the mbox on the pages for this process to work.

**Terminology:**
* Canonical name: Entity Attribute Matching
* Product name used on the page: Adobe Target Recommendations

**FAQ:**
* What items can Entity Attribute Matching recommend? It can recommend only the items that match an attribute from the item that the visitor is currently viewing, the item that the visitor most recently viewed, the item that the visitor most recently purchased, the item that the visitor most frequently viewed, or an item stored in a custom attribute in the profile of the visitor.
* Why use Entity Attribute Matching to recommend items based on brand? Only one recommendation rule has to be specified to return relevant brand results across all brand pages, instead of a collection or a static filter for each brand name.
* What happens to the recommendations when the visitor moves from a Brand A product page to a Brand B product page? The `entity.brand` value is reset to "BrandB", and only Brand B products are recommended.
* Is the process for inclusion rules different for criteria and promotions? The process for creating and using inclusion rules for criteria and promotions is similar, as are the use cases and examples.

**Examples:**
* Recommending items based on brand: when a page that features a Brand A product is displayed, the page sets the value of the `entity.brand` parameter to "BrandA", and the recommendations on the page then contain only Brand A products. On a Brand Landing Page, the mbox returns `entity.brand=brandA`.
* Upselling to a more expensive product: the "equals" and "is between" operators can promote more expensive items from the same category and the same brand, for example more expensive running shoes for a visitor who is looking at running shoes, with this sample (to encourage visitors to consider higher-priced and, therefore, more profitable items):
  * Entity Attribute Matching: category - equals - current item's - category
  * And Entity Attribute Matching: brand - equals - current item's - brand
  * And Entity Attribute Matching: value - is between - 100% and 1000% of - current item's - value
* Promoting private-label products: dynamic and static filters can be mixed, for example to promote toner cartridges of the house brand of an office supply company for a visitor who is looking at toner, and pens of the house brand for a visitor who is looking at pens (to drive a more profitable sale), with this sample:
  * Entity Attribute Matching: category - equals - current item's - category
  * And Static Filter: IsHouseBrand - equals - true

**Related pages:**
* For more information on creating and using inclusion rules for criteria and promotions: Use dynamic and static inclusion rules (c-recommendations/c-algorithms/use-dynamic-and-static-inclusion-rules.md)

**Personas:**

* **marketer:** Can use Entity Attribute Matching to recommend only the items that match an attribute of an item that the visitor has interacted with. Where: "Entity attribute matching".

**Onboarding:**

* **Level:** Intermediate
* **First minimal step:** For the recommendations based on brand, deliver the `entity.brand` value in the mbox on the pages for this process to work.
* **Success check:** As an example, when a page that features a Brand A product is displayed, the page sets the value of the `entity.brand` parameter to "BrandA", and the recommendations on the page then contain only Brand A products.

+++

<!-- ai-section-version: 1 | source-hash: e83b29fc -->
