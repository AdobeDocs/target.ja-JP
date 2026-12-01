---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** This page explains how Recommendations activities in Adobe Target display products or content that might interest customers, how to plan a Recommendations implementation, and how to build a Recommendations activity from an audience, criteria, and a design.

**Intents:**

* Understand what a Recommendations activity does and what makes recommendations relevant and personalized.
* Define a strategy for a Recommendations implementation: items to recommend, locations for recommendations, and success measurement.
* Identify the three broad steps of a Recommendations implementation: teach Target about your content or products, capture user behavior, and get recommendations with the right context.
* Understand the parts of a Recommendations activity: the audience, the criteria, and the design.
* Understand how a criteria card narrows the catalog to the final recommendations through static filters, an algorithm, and online business rules.

**Glossary:**

* **Recommendations activity** *(product-specific)*: An activity that automatically displays products or content that might interest customers by optimizing real-time suggestions based on previous visits. It combines an audience, criteria, and a design.
* **Criteria card** *(product-specific)*: The concept Target uses that is like a recipe for personalization. It works like a funnel that takes you from your entire catalog to your final set of recommendations.
* **Static filters (collections and exclusions)** *(product-specific)*: Broadly applicable rules related to catalog attributes that you do not expect to change frequently, so you can use them in multiple recommendations.
* **Recommendation key**: What you are "looking up" to choose the recommendation.
* **Online business rules** *(product-specific)*: The last step of the criteria funnel. They enhance your algorithms with domain knowledge and current context, based on what the visitor is doing on your digital property.

**Terminology:**

* Canonical name: Adobe Target — variants: Target

**FAQ:**

* **What does a Recommendations activity combine?** A Recommendations activity combines an audience, criteria, and a design.
* **How many built-in audiences, criteria, and design templates does Target include?** Target includes 14 built-in audiences, 42 built-in criteria, and 10 built-in design templates. You can customize each of these items or add your own.
* **What are the three broad steps of a Recommendations implementation?** After the strategy is defined, the implementation involves three broad steps: teach Target about your content or products, capture user behavior, and get recommendations with the right context.
* **What is the simplest and most frequently used method to pass information about every item to recommend?** The simplest and most frequently used method is to send a CSV file on a daily or weekly basis from a product information management system or from a content management system.
* **What does a strategy for Recommendations define?** The strategy defines the items to recommend, the locations for recommendations, and the success measurement.
* **What does Target need besides user behavior in aggregate to get recommendations with the right context?** Target needs the specific context where recommendations are shown, which includes information about the page and information from the user profile. Target uses this information to filter items and improve the personalization of recommendations.

**Examples:**

* Use cases listed on the page for personalized recommendations with Target: web publishers recommend articles to site visitors; Adobe Creative Cloud recommends video tutorials to Photoshop users in the Photoshop application; gaming companies recommend games and content to users on their consoles; a German travel booker recommends hotels and more to travelers.
* Several options to teach Target about items can be used together, for example, passing most data daily via a CSV file and passing inventory updates more frequently via an API.
* Metadata about each item falls in three categories: data to display to the user receiving the recommendation (for example, the name of the movie and a thumbnail image URL), data useful for applying marketing and merchandising controls (for example, the rating of the movie so that you do not recommend NC-17 movies), and data useful for determining the similarity of items to other items (for example, the genre of the movie or the actors in the movie).
* Success measurement: compare an experience without recommendations to an experience with recommendations, or compare two different types of recommendations. Some metrics, such as the impact on Customer Lifetime Value, are difficult to measure directly, so a more concrete metric is often easier to use, such as revenue per visit, average order value, or number of clicks. In some cases, the goal is to minimize a metric, for example, the number of support calls.

**Personas:**

* **marketer:** Can build a Recommendations activity that combines an audience, criteria, and a design. Target includes 14 built-in audiences, 42 built-in criteria, and 10 built-in design templates. Can customize each of these items or add their own. The page states that a criteria card works like a funnel that takes you from your entire catalog to your final set of recommendations. Where: "Build your first Recommendations activity".

**Onboarding:**

* **Level:** Beginner
* **First minimal step:** Start with a strategy that defines the items to recommend, the locations for recommendations, and how to measure success.

+++

<!-- ai-section-version: 1 | source-hash: 0c173595 -->
