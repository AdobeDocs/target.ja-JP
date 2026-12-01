---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** This page explains how the algorithms in Adobe Target Recommendations work, including the logic and mathematical details of model training and model serving.

**Intents:**

* Understand the difference between model training and model serving in Target Recommendations.
* Identify the types of algorithms that Target offers in Recommendations: Item-Based, User-Based, Popularity-Based, Cart-Based and Custom Criteria.
* Understand how item-item collaborative filtering, content similarity and multi-key algorithms compute and serve recommendations.
* Understand how the popularity-based algorithms rank items, including those grouped by profile attribute.
* Understand how the Recently Viewed algorithm and custom criteria differ from the algorithms that use offline model training.
* Understand the role of keys at content delivery time.

**Glossary:**

* **Model training** *(product-specific)*: the process by which the Adobe Target learning algorithms generate recommendations.
* **Model serving** *(product-specific)*: how Target delivers those recommendations to site visitors. It is also known as content delivery.
* **Item-item collaborative filtering**: the term under which the Item-Based algorithms are grouped. These algorithms use the behavioral patterns of many users to recommend items related to a given item, which filters the catalog of possible items. In Target Recommendations, the inputs are the unique views and purchases of items by users.
* **Log likelihood ratio (LLR)**: the similarity that Target uses between items in the item-item collaborative filtering algorithms. This quantity is large when the probability of two items, A and B, co-occurring is very different from the probability of them not co-occurring.
* **Content similarity**: an approach in which two items are related if their names and textual descriptions are semantically similar. It derives the similarity between items from product catalog metadata instead of behavioral data.
* **Cold-start scenarios**: scenarios where no behavioral data has been collected yet, for example at the beginning of a Target activity.
* **Key**: used by Target at content delivery time to retrieve similar items. Customer-specified keys can be the current item the visitor is viewing, the last item viewed or purchased, the top-viewed item, the current category, or the favorite category of the visitor. Implicit keys, used by the cart-based and user-based algorithms among others, cannot be configured by the customer.
* **Multi-key algorithms**: Recommended for You and the Cart-Based algorithms. At serve time, multiple items are used as keys to retrieve item-based recommendations, which are then merged to form the final list.
* **Mean Average Precision**: the information retrieval metric used to evaluate the quality of recommendations in the multi-key algorithms. It takes into account the order of the recommendations and favors relevant items higher in the list.
* **Custom criteria**: custom files uploaded to Target as the source of recommendations. They provide flexibility and allow "bring your own model" capabilities.

**Guardrails:**

* Keys apply only at model serving time (content delivery). They do not affect the offline model training logic.
* In item-item collaborative filtering data cleansing and sampling, the usage data of any visitor who interacted with more than 1,000 items is sampled down to 1,000 items.
* In multi-key data cleansing and sampling, for visitors who interacted with more than 1,000 items, only the most recent 1,000 usages are considered.
* For content similarity, Target can remove stop words for up to 50 languages and perform stemming for 18 languages.
* For content similarity, Target considers up to 2-grams in n-gram creation.
* For content similarity, the tf-idf vector is truncated to its largest 500 entries before cosine similarities between items are computed.
* For Cart-Based recommendations, up to ten items passed in the cart are used as keys for retrieval.
* For Recommended for You, up to the last five unique viewed items and the last five unique purchased items are used as keys.

**Terminology:**

* Canonical name: Model serving — variants: "content delivery".
* Canonical name: Custom Criteria — variants: "custom criteria".
* Acronym: LLR (log likelihood ratio)
* Acronym: CF (item-item collaborative filtering)
* Acronym: ANN (approximate nearest neighbor)
* Do not confuse: the algorithm types (Item-Based, User-Based, Popularity-Based, Cart-Based, Custom Criteria) ≠ the sections of the page, which group the algorithms by the similarity of their model training logic, so the groups differ slightly from the types.

**FAQ:**

* **What is the difference between model training and model serving?** Model training is the process by which the Adobe Target learning algorithms generate recommendations. Model serving, also known as content delivery, is how Target delivers those recommendations to site visitors.
* **Do keys affect model training?** Keys apply only at model serving time (content delivery), and they do not affect the offline model training logic.
* **Which algorithm derives item similarity from catalog metadata instead of behavioral data?** The content similarity algorithm, Items with Similar Attributes, derives the similarity between items from product catalog metadata, unlike most recommendations algorithms, which require behavioral data. Target can therefore make recommendations in cold-start scenarios.
* **Does the Recently Viewed algorithm require offline model training?** No, the Recently Viewed algorithm requires no offline model training. Target uses the Visitor Profile to maintain a running list of the items viewed in a session.
* **How do the popularity-based algorithms rank items?** They rank items by the number of sessions in which the item was viewed or purchased in a given time frame, for the customer-configured lookback window.
* **What do custom criteria replace?** Custom criteria replace the offline training portion of Item-Based recommendations.

**Examples:**

* In the item-item collaborative filtering similarity calculation, co-occurrence between items, a count of the users who purchased both items, is an example of a similarity. It is biased towards recommending popular items: at a grocery retailer where most people purchase bread, bread has a high co-occurrence with all items, but it is not necessarily a good recommendation. Target instead uses the log likelihood ratio.
* For the multi-key algorithms (Recommended for You and Cart-Based), for a visitor who viewed item A and purchased item B, individual recommendations are retrieved with the offline similarity scores, then merged with the weighted similarity scores summed. When the customer has specified that previously viewed and purchased items must be filtered out, the filtering step removes items A and B from the list of recommendations.

**Related pages:**

* For more information about each algorithm type and its algorithms: Base the recommendation on a recommendation key (c-recommendations/c-algorithms/base-the-recommendation-on-a-recommendation-key.md)
* For more information about keys: Recommendation keys (c-recommendations/c-algorithms/base-the-recommendation-on-a-recommendation-key.md)
* For behavioral data collected from Adobe Analytics, used as input data: Adobe Analytics (c-recommendations/c-algorithms/use-adobe-analytics-with-recommendations.md)
* For the network from which model serving delivers recommendations: global "Edge" network (c-intro/how-target-works.md)
* For the design that is rendered after the recommendations are retrieved: design (c-recommendations/c-design-overview/create-design.md)
* For custom entity attributes whose string fields are used in attribute extraction: entity attributes (c-recommendations/c-products/entity-attributes.md)
* For the attribute boosting and burying applied in the tf-idf computation: criteria (c-recommendations/c-algorithms/create-new-algorithm.md)
* For the profile used to maintain the running list of items viewed in a session: Visitor Profile (c-target/c-visitor-profile/visitor-profile.md)
* For uploading your own recommendations to Target as custom criteria: upload their own recommendations to Target (c-recommendations/c-algorithms/recommendations-csv.md)

**Personas:**

* **marketer:** Can use popularity-based algorithms such as Most Viewed Across the Site or Top Sellers by Category, which rank items by the number of sessions in which the item was viewed or purchased in a given time frame. Can group the lists by item category, by item attribute, or by a visitor profile attribute such as country, region, or membership tier, using the customer-configured lookback window. Where: "Popularity-Based".

**Onboarding:**

* **Level:** Experienced
* **First minimal step:** Upload your own recommendations to Target to use them as custom criteria.
* **Next:** To upload your own recommendations as custom criteria: upload their own recommendations to Target (c-recommendations/c-algorithms/recommendations-csv.md); For more information about each algorithm type and its algorithms: Base the recommendation on a recommendation key (c-recommendations/c-algorithms/base-the-recommendation-on-a-recommendation-key.md)

+++

<!-- ai-section-version: 1 | source-hash: 175ec1cd -->
