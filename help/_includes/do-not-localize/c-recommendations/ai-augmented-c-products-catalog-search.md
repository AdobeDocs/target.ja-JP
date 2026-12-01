---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** The Catalog Search page in Adobe Recommendations is used to locate the products or content in the catalog, filter and view items, and remove items from the catalog.

**Intents:**

* Search the catalog for an item by ID, Name, or Message.
* Filter the search results by Environment, Collections, Category, Brand, Inventory, or Value.
* Change the environment of the Catalog Search page.
* Modify the active columns of the table on the Catalog Search page.
* View the details of a catalog item.
* Remove an item from the catalog.

**Glossary:**

* **Catalog:** the entire product set (entities). It can contain many collections. *(product-specific)*
* **Collections:** groups within the catalog that organize the products in logical groups. *(product-specific)*
* **Environments:** organize sites and pre-production environments for management and separated reporting. *(product-specific)*
* **Index of the catalog:** created automatically when the first feed is uploaded, and refreshed according to the specified schedule. *(product-specific)*

**Guardrails:**

* In a catalog search on a custom attribute with a numeric value, the results treat the custom attribute as a string type instead of a numeric value.
* The type of an attribute cannot currently be changed.
* After an item is removed with Remove from Catalog, all information about that item is removed from the catalog index, and the item is included in the catalog again only if it is added again in a data feed.
* A deleted item must also be deleted separately from the feeds.

**Terminology:**

* Canonical name: Catalog Search (page in Adobe Recommendations)

**FAQ:**

* **When is the catalog refreshed?** The catalog is automatically refreshed when updates are received through feed files, the API, or mbox updates. Updates are usually completed within an hour.
* **What does the page display while updates are in progress?** If updates are in progress, the time that the most recent update started displays. If no updates are in progress, the time that the most recent update started and finished displays.
* **How is the index of the catalog created?** The index of the catalog is created automatically when the first feed is uploaded.
* **Which search options can be selected to refine a search?** ID, Name, and Message, from the options menu that opens from the down arrow in the Search In field.
* **Can the type of an attribute be changed?** The type of an attribute cannot currently be changed. To request a change from string to numeric, open a customer issue referencing the attributes whose type must change.
* **What happens when an item is removed from the catalog?** All information about that item is removed from the catalog index.

**Related pages:**

* Index schedule: specified schedule (c-recommendations/c-products/feeds.md)
* Changing the environment of the Catalog Search page: Environments (administrating-target/environments.md)

**Personas:**

* **marketer:** Can search the catalog by typing a term in the Search In field and refining the search by ID, Name or Message. Can filter the results by Environment, Collections, Category, Brand, Inventory or Value. Can change the active columns with the Customize Table icon. Can select an item to view its details, including its ID, name, message and category. Can remove an item with Remove from Catalog, which removes all information about that item from the catalog index. The page states that the item is included in the catalog again only if it is added again in a data feed. Where: "Search the catalog".

**Onboarding:**

* **Level:** Intermediate
* **First minimal step:** Select Recommendations > Catalog Search, then type a search term in the Search In field.
* **Success check:** Scroll through the items in the search results to view thumbnails and other product information.

+++

<!-- ai-section-version: 1 | source-hash: 79186b45 -->
