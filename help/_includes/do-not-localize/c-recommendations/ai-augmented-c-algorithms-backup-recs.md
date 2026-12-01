---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** Backup recommendations fill the remaining slots of a design in Adobe Target Recommendations with top-viewed items of the site when a recommendation does not have enough recommended items, instead of displaying default content.

**Intents:**

* Understand when the backup recommendation feature displays the results of the backup algorithm instead of default content.
* Understand which items are used as backup recommendations and how they are chosen.
* Understand how bucketing orders and randomizes backup recommendations.
* Understand how collections and global exclusion rules affect backup recommendations.
* Know how to change the backup recommendation setting after implementation.

**Glossary:**

* **Backup recommendation** *(product-specific)*: A recommendation from the backup algorithm that fills the remaining slots of a design when a recommendation does not have enough recommended items to fill it, instead of default content.
* **Bucketing** *(product-specific)*: The process that orders the 500 most-viewed results sequentially and splits them into buckets of 20, so that the most-viewed items are recommended first.

**Terminology:**

* Canonical name: backup recommendation
* Variants: "backup recommendation feature", "backup recommendations"

**FAQ:**

* When does the backup recommendation feature display results? When a recommendation does not have enough recommended items to fill the design, the backup recommendation feature displays the results of the backup algorithm instead of default content. Without a backup recommendation, the system displays default content to the user.
* What is displayed when Partial Design Rendering is not enabled and the design cannot be filled? Backup recommendations (when enabled) or default content are displayed instead.
* How do collections and global exclusion rules affect backup recommendations? If items are grouped into collections, the backup recommendations generated for each criteria also use the collection, so only items in the collection are included in the backup recommendation. Any item that is excluded by global exclusion rules is not served as a backup recommendation. Duplicates are removed from batches of recommendations.
* Which items are used to fill the remaining slots of a design? The backup recommendation feature always uses the top-viewed items on the site to fill any remaining slots after the data of the algorithm is used.
* How are backup recommendations chosen and ordered? Backup recommendations are randomly chosen from the top 500 most-viewed products across the entire site, and the data time period for backup recommendations is one week. The 500 most-viewed results are ordered sequentially and then split into buckets of 20. The buckets are served in order, but the results inside each bucket are randomized and returned to the page, so users who refresh the page are presented with new, randomized results. If the result set from the union of the collection and the filtering rules is smaller than 20, items are randomly selected from the collection.
* What is the default setting of backup recommendations, and how is it changed? Backup recommendations are enabled by default. To change the backup recommendation setting after implementation, contact the account manager.

**Examples:**

* A design is configured to show five recommended items, but the algorithm has enough data to fill only two of the five slots. The backup recommendation feature then fills the other three slots with top-viewed items.
* Without bucketing, the 499th most-viewed item could be shown, followed by the 200th most-viewed item, followed by the 380th most-viewed item, and so on. With bucketing, backup recommendations are displayed as the 20 most-viewed items (randomized), then the next 20 most-viewed items (randomized), then the next 20 most-viewed items (randomized), and so forth.

**Related pages:**

* For a matrix that explains the results of using the Partial Design Rendering and Show Backup Content options together or separately: Backup Content section of Create criteria (c-recommendations/c-algorithms/create-new-algorithm.md)

**Personas:**

* **marketer:** Can use backup recommendations to fill the remaining slots of a design with top-viewed items of the site, instead of default content, when a recommendation does not have enough recommended items. Backup recommendations are randomly chosen from the top 500 most-viewed products across the entire site, with a data time period of one week. The 500 results are split into buckets of 20 that are served in order, and the results inside each bucket are randomized. Backup recommendations are enabled by default. The page states that to change the backup recommendation setting after implementation, contact the account manager. Where: "FAQ".

**Onboarding:**

* **Level:** Intermediate
* **First minimal step:** To change the backup recommendation setting after implementation, contact the account manager.

+++

<!-- ai-section-version: 1 | source-hash: 67a823eb -->
