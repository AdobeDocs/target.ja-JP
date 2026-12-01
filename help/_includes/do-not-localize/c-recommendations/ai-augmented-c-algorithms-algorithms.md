---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** This page explains how criteria work in Adobe Target Recommendations, which industry vertical, algorithm type, and recommendation key options are available, and how to view the information of a criteria.

**Intents:**

* Understand how criteria work in Adobe Target Recommendations.
* Choose an industry vertical based on the goals of the recommendations activity.
* Choose an algorithm type and an algorithm.
* Base a recommendation on the value of a custom profile attribute by using a custom recommendation key.
* View how a criteria is configured and which activities use it.

**Glossary:**

* **Criteria** *(product-specific)*: rules in Adobe Target Recommendations that determine which products or content to recommend based on a predetermined set of visitor behaviors. Criteria can be based on popular trends, a visitor's current and past behaviors, or similar products and content. Multiple criteria can be added to an activity to test multiple recommendation types against each other.
* **Industry vertical** *(product-specific)*: selected when criteria are created, based on the goals of the recommendations activity. It determines other criteria options.
    * Retail/Ecommerce: conversion resulting in purchase.
    * Lead Generation/B2B/Financial Services: conversion with no purchase.
    * Media/Publishing: engagement.
* **Algorithm type** *(product-specific)*: determines the available algorithms.
    * Cart-Based: make recommendations based on the user's cart contents. Algorithms: People Who Viewed These, Also Viewed; People Who Viewed These, Also Bought; People Who Bought These, Also Bought.
    * Popularity-Based: make recommendations based on the overall popularity of an item across the site, or on the popularity of items within the favorite or most-viewed category, brand, genre, and so forth of the user. Algorithms: Most Viewed Across the Site; Most Viewed by Category; Most Viewed by Item Attribute; Most Viewed by Profile Attribute; Top Sellers Across the Site; Top Sellers by Category; Top Sellers by Item Attribute; Top Sellers by Profile Attribute; Top by Analytics Metric.
    * Item-Based: make recommendations based on items that are similar to an item that the user is currently viewing or has recently viewed. Algorithms: People Who Viewed This, Viewed That; People Who Viewed This, Bought That; People Who Bought This, Bought That; Items with Similar Attributes.
    * User-Based: make recommendations based on the user's behavior. Algorithms: Recently Viewed Items; Recommended for You.
    * Custom Criteria: make recommendations based on an uploaded custom file. Algorithm: Custom Algorithm.
* **Custom recommendation key** *(product-specific)*: lets recommendations be based on the value of a custom profile attribute.

**Guardrails:**

* The Algorithm Usage feature is currently supported for Recommendations activities only.
* The Algorithm Usage feature is not currently supported for A/B Test, Auto-Allocate, Auto-Target, and Experience Targeting (XT) activities that include recommendations as an offer.

**Terminology:**

* Canonical name: Criteria (the page also writes "a criteria" in the singular).
* Acronym: XT (Experience Targeting)

**FAQ:**

* **What are criteria in Adobe Target Recommendations?** Criteria are rules that determine which products or content to recommend based on a predetermined set of visitor behaviors.
* **What determines the options that are available when criteria are created?** The industry vertical and the algorithm type that are selected.
* **Where can the default industry vertical be set?** On the Administration > Recommendations page. The industry vertical can also be specified for each criteria.
* **Can multiple criteria be added to an activity?** Yes. Multiple criteria can be added to an activity to test multiple recommendation types against each other.
* **How can custom profile parameters be passed to Target?** Through JavaScript, API, or integrations.
* **Which activities does the Algorithm Usage feature support?** It is currently supported for Recommendations activities only.

**Examples:**

* Custom recommendation key: recommended movies can be displayed based on the movie that a user most recently added to the queue. The configuration selects Item Based from the Algorithm Type list, People Who Viewed This, Viewed That from the Algorithm list, and the custom profile attribute (for example, Last Show Added to Watchlist) from the Recommendation Key list.

**Related pages:**

* More information about each algorithm, including Cart-Based: Base the recommendation on a recommendation key (c-recommendations/c-algorithms/base-the-recommendation-on-a-recommendation-key.md)
* Filling in the information when creating a criteria with a custom recommendation key: Basic Information section (c-recommendations/c-algorithms/create-new-algorithm.md)
* Selecting the algorithm type, algorithm, and recommendation key when creating a criteria with a custom recommendation key: Recommended Algorithm (c-recommendations/c-algorithms/create-new-algorithm.md)
* More information about custom profile attributes: Visitor profiles (c-target/c-visitor-profile/visitor-profile.md)
* Activities that include recommendations as an offer: recommendations as an offer (c-recommendations/recommendations-as-an-offer.md)

**Personas:**

* **marketer:** Can set the default industry vertical on the Administration > Recommendations page, or specify the industry vertical for each criteria. Can add multiple criteria to an activity to test multiple recommendation types against each other. The page states that the Algorithm Usage feature is currently supported for Recommendations activities only. Where: "FAQ".

**Onboarding:**

* **Level:** Beginner, Intermediate
* **First minimal step:** Select Recommendations > Criteria, then select Create Criteria > Create Criteria to create a criteria with a custom recommendation key.
* **Next:** Learn more about each algorithm: Base the recommendation on a recommendation key (c-recommendations/c-algorithms/base-the-recommendation-on-a-recommendation-key.md); Fill in the basic information when creating a criteria: Basic Information section (c-recommendations/c-algorithms/create-new-algorithm.md)

+++

<!-- ai-section-version: 1 | source-hash: 422375c3 -->
