---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** The page explains what criteria are in Adobe Target Recommendations, how the industry vertical and the algorithm type determine the available options, how to base a recommendation on a custom profile attribute, and how to view criteria information.

**Intents:**

* Understand what criteria are in Adobe Target Recommendations.
* Choose an industry vertical that matches the goal of a recommendations activity.
* Choose an algorithm type and find the algorithms available for it.
* Base a recommendation on the value of a custom profile attribute by using a custom recommendation key.
* View how a criteria is configured and which activities use it.

**Glossary:**

* **Criteria** *(product-specific)*: Rules in Adobe Target Recommendations that determine which products or content to recommend based on a predetermined set of visitor behaviors. Criteria can be based on popular trends, a visitor's current and past behaviors, or similar products and content. Multiple criteria can be added to an activity to test multiple recommendation types against each other.
* **Industry vertical** *(product-specific)*: A selection made when criteria are created, based on the goals of the recommendations activity. Retail/Ecommerce is for conversion resulting in purchase, Lead Generation/B2B/Financial Services is for conversion with no purchase, and Media/Publishing is for engagement. Other criteria options change based on the selected industry vertical.
* **Algorithm type** *(product-specific)*: A selection that determines the available algorithms. The page lists Cart-Based, Popularity-Based, Item-Based, User-Based, and Custom Criteria.
* **Cart-Based:** Makes recommendations based on the user's cart contents.
* **Popularity-Based:** Makes recommendations based on the overall popularity of an item across the site, or on the popularity of items within the favorite or most-viewed category, brand, genre, and so forth of the user.
* **Item-Based:** Makes recommendations based on items that are similar to an item that the user is currently viewing or has recently viewed.
* **User-Based:** Makes recommendations based on the user's behavior.
* **Custom Criteria:** Makes recommendations based on an uploaded custom file. The available algorithm is Custom Algorithm.
* **Recommendation key** *(product-specific)*: The setting selected from the Recommendation Key list. For a custom recommendation key, it is the value of a custom profile attribute.
* **Usage section:** The section of the criteria details that lists the activities that reference the selected criteria.

**Guardrails:**

* The Algorithm Usage feature is currently supported for Recommendations activities only.
* The Algorithm Usage feature is not currently supported for A/B Test, Auto-Allocate, Auto-Target, and Experience Targeting (XT) activities that include recommendations as an offer.

**Terminology:**

* Canonical name: Adobe Target — Acronym: AT
* Canonical name: Experience Targeting — Acronym: XT

**FAQ:**

* **What are criteria in Adobe Target Recommendations?** Rules that determine which products or content to recommend based on a predetermined set of visitor behaviors.
* **Can more than one criteria be used in an activity?** Yes. Multiple criteria can be added to an activity to test multiple recommendation types against each other.
* **What determines the options available when criteria are created?** The industry vertical and the algorithm type that are selected.
* **Where can the default industry vertical be set?** On the Administration > Recommendations page. The industry vertical can also be specified for each criteria.
* **How can a recommendation be based on a custom profile attribute?** Select the custom profile attribute from the Recommendation Key list when creating criteria. Custom profile parameters can be passed to Target through JavaScript, API, or integrations.
* **Where can the activities that use a criteria be seen?** In the Usage section of the criteria details.

**Examples:**

* Custom recommendation key: recommended movies can be displayed based on the movie that a user most recently added to the queue. The page selects Item Based as the algorithm type, People Who Viewed This, Viewed That as the algorithm, and a custom profile attribute such as Last Show Added to Watchlist as the recommendation key.

**Related pages:**

* For more information about each algorithm: Base the recommendation on a recommendation key (c-recommendations/c-algorithms/base-the-recommendation-on-a-recommendation-key.md)
* To fill in the basic information when creating criteria: Basic Information section (c-recommendations/c-algorithms/create-new-algorithm.md)
* To set the algorithm type, algorithm, and recommendation key when creating criteria: Recommended Algorithm (c-recommendations/c-algorithms/create-new-algorithm.md)
* For more information about custom profile attributes: Visitor profiles (c-target/c-visitor-profile/visitor-profile.md)
* For activities that include recommendations as an offer: recommendations as an offer (c-recommendations/recommendations-as-an-offer.md)

**Personas:**

* **marketer:** Can select an industry vertical (Retail/Ecommerce, Lead Generation/B2B/Financial Services, or Media/Publishing) and an algorithm type when creating criteria. Can base a recommendation on a custom profile attribute by selecting it from the Recommendation Key list. Can open the criteria details to view fields such as Algorithm ID and the activities listed in the Usage section. The page states that the Algorithm Usage feature is currently supported for Recommendations activities only. Where: "Use a custom recommendation key".

**Onboarding:**

* **Level:** Beginner, Intermediate
* **First minimal step:** Select Recommendations > Criteria, then select Create Criteria > Create Criteria and fill in the Basic Information section.
* **Success check:** The criteria details show how the criteria is configured, and the Usage section lists the activities that reference it.
* **Next:** For more information about each algorithm: Base the recommendation on a recommendation key (c-recommendations/c-algorithms/base-the-recommendation-on-a-recommendation-key.md); For more information about custom profile attributes: Visitor profiles (c-target/c-visitor-profile/visitor-profile.md)

+++

<!-- ai-section-version: 1 | source-hash: 34dc2b0d -->
