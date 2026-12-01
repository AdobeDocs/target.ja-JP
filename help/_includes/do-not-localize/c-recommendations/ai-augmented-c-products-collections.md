---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** A collection is a set of products or items eligible for a recommendation, defined by conditions that items must meet, and this page explains how to create, manage, and use collections in Adobe Target Recommendations.

**Intents:**

* Create a collection and set the rules used to build it.
* Edit, copy, or delete an existing collection.
* Preview the contents of a collection in an environment.
* Select a collection for an experience of a Recommendations activity.
* Change the collection of an existing Recommendations activity.

**Glossary:**

* **Collection:** a set of products or items that are eligible for a recommendation, defined by the conditions that items must meet to be part of it. *(product-specific)*
* **Number of Items:** the number reported for each collection on the Collections list view; it is the number of products matching the rules for that collection within the configured default Recommendations host group (environment). *(product-specific)*

**Guardrails:**

* Collections are not applied when using the Recently Viewed Items recommendation key.
* Collection rules affect only Entity Recommendations (ERs) in the output, not the key.
* Multiple rules are joined with an AND operator, so all specified rules must be matched for the collection to apply.

**Terminology:**

* Canonical name: Collection
* Acronym: ERs (Entity Recommendations)
* Do not confuse: "Inclusion criteria" ≠ "Collection". Inclusion criteria can produce similar results, but they must be set up every time an activity is created, whereas a collection is created once and can then be reused without being set up again.

**FAQ:**

* **What is a collection?** A collection is a set of products or items that are eligible for a recommendation, defined by the conditions that items must meet to be part of it.
* **Do I have to set up the rules again for each activity?** No. Collections are available across the entire account, so a collection that is created once can be selected in any Recommendations activity, and the rules are defined in the collection.
* **How are multiple rules combined in a collection?** Multiple rules are joined with an AND operator, so all specified rules must be matched for the collection to apply.
* **How do I change the collection of an existing activity?** Click a recommendations location on the Experiences pages, click Change Collection, then select the desired collection.
* **Do backup recommendations use the collection?** Yes. Backup recommendations generated for each criteria also use the collection, so only items in the collection are included in the backup recommendation.
* **When are collections rebuilt or updated?** Collections are rebuilt or updated every time each criteria runs.

**Examples:**

* Regional availability: if some items are available in one region but not another, a collection can exclude the items that are unavailable in the visitor's region.
* Other groupings: collections can organize seasonal items or any other organizational parameters that apply to the business.

**Related pages:**

* Backup recommendations generated for each criteria also use the collection: Backup recommendations (c-recommendations/c-algorithms/backup-recs.md)
* Number of Items counts products within the configured default Recommendations host group (environment): host group (administrating-target/hosts.md)
* Previewing the contents of the collection in an environment with the Environment filter: environment (administrating-target/environments.md)
* Using a collection in a new Recommendations activity: create a new Recommendations activity (c-recommendations/t-create-recs-activity/create-recs-activity.md)

**Personas:**

* **marketer:** Can create a collection with a name, an optional description and rules, preview it with the Environment filter, and edit, copy, or delete it. The page states that multiple rules are joined with an AND operator, so all specified rules must be matched for the collection to apply. Where: "Create a collection".

**Onboarding:**

* **Level:** Intermediate
* **First minimal step:** Select Recommendations > Collections to display the list of existing collections.
* **Next:** Use the collection in a Recommendations activity: create a new Recommendations activity (c-recommendations/t-create-recs-activity/create-recs-activity.md)

+++

<!-- ai-section-version: 1 | source-hash: f79a5916 -->
