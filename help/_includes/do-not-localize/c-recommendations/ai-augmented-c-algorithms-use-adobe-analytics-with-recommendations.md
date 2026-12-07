---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** This page explains how to use Adobe Analytics as the behavioral data source in Adobe Target Recommendations activities, including the product variables setup in Analytics and the Analytics Classifications feed in Target.

**Intents:**

* Decide whether Adobe Analytics or a Target mbox is the better behavioral data source.
* Identify the use cases that Analytics data enables without tagging entity pages with all the Target entity parameters.
* Set up product variables in Analytics for Target Recommendations.
* Create an Analytics Classifications feed in Target and map its fields to Recommendations field names.
* Understand the timing of Analytics data and the use of dynamic inclusion rules with the Analytics feed approach.

**Glossary:**

* **Behavioral Data Source** *(product-specific)*: the option selected while creating criteria in Recommendations, with the values Adobe Target or Analytics.
* **Product variables** *(product-specific)*: the Analytics variables that carry the attributes required for Target Recommendations. Regular eVars and Props are not sufficient for Analytics and Target to exchange this data automatically.
* **Analytics Classifications** *(product-specific)*: the feed type selected in Target to bring the Analytics product variables into Recommendations, based on a report suite.
* **Feed**: the Target Recommendations feed whose schedule frequency can be Daily, Weekly, Every 2 weeks, or Never, and whose field column headers are mapped to Recommendations field names.
* **Target mbox**: the alternative behavioral data source, a good fit when a lot of organic data is generated every day by users and little dependency on historical data is required.
* **Dynamic inclusion rules**: rules such as matching an entity parameter to a profile attribute.

**Guardrails:**

* Analytics data is sent through a daily feed. Behavioral results can take up to 24 hours to be reflected in the recommendations results on the site.
* The `entity.id` and `entity.categoryId` values must still be passed in the Target mbox call. The other attributes can be passed through an Analytics feed.
* With dynamic inclusion rules on the Analytics feed approach, the timing must be considered: the entity variables that are supposed to match the profile variables depend on the data layer, which might appear much later on the page.

**Prerequisites and permissions:**

* Product variables implemented in Analytics with the attributes that are required for Target Recommendations. A Target Recommendations sample feed format guides which attributes must be defined. These values must later be mapped in the Target UI to the respective Target entity values.
* For a content site, the content pieces must be treated as products, and the associated attributes of the content must be passed as attributes.

**Terminology:**

* Canonical names: Adobe Analytics, Adobe Target Recommendations, Behavioral Data Source.
* Variants: Target Recommendations, Recommendations, Analytics (the page uses these shorter forms).

**FAQ:**

* **Where is the behavioral data source selected?** With the Behavioral Data Source option while creating criteria in Recommendations: Adobe Target or Analytics.
* **What if the two Behavioral Data Source options do not display in the account?** Contact Customer Care.
* **How long can it take for Analytics behavioral results to appear on the site?** Behavioral results can take up to 24 hours to be reflected in the recommendations results on the site. Analytics data is sent through a daily feed.
* **When is Analytics a good fit as the data source?** When less organic data has been generated recently and the Analytics data is to be used. A Target mbox is a good fit when a lot of organic data is generated every day by users and little dependency on historical data is required.
* **Are regular eVars and Props enough?** No. The availability of product variables is the most important prerequisite, and regular eVars and Props are not sufficient for Analytics and Target to exchange this data automatically.
* **Which values must still be passed in the Target mbox call?** The `entity.id` and `entity.categoryId` values.

**Examples:**

* Retail site: display recommendations to users on a product detail page, based on what other users purchased from the same category in the last month, using Analytics data.
* Media site: display content on the home screen for the most popular content in a particular category that is currently trending, based on Analytics data.

**Best practices:**

* Consulting Adobe before setting up product variables is recommended. Some of the notes in the product variables documentation, for example about Category, require the judgment of the team that deploys it.

**Related pages:**

* Selecting the data source while creating criteria: creating criteria (c-recommendations/c-algorithms/create-new-algorithm.md)
* Creating the feed in Target: Create a feed (c-recommendations/c-products/feeds.md)

**Personas:**

* **marketer:** Can select the Behavioral Data Source option, Adobe Target or Analytics, while creating criteria in Recommendations. Can create a feed in Target by selecting Analytics Classifications, specifying the report suite, choosing a frequency (Daily, Weekly, Every 2 weeks, or Never) and mapping the field column headers to Recommendations field names. The page states that behavioral results can take up to 24 hours to be reflected in the recommendations results on the site. Where: "Glossary".
* **developer:** Can implement product variables in Analytics with the attributes required for Target Recommendations, using a Target Recommendations sample feed format as a guide. Can pass the other attributes through an Analytics feed. The page states that the `entity.id` and `entity.categoryId` values must still be passed in the Target mbox call. Where: "Considerations".

**Onboarding:**

* **Level:** Intermediate, Experienced
* **First minimal step:** In Target, select Recommendations, then select the Feeds tab and select Create Feed.
* **Previous:** Selecting the Behavioral Data Source option while creating criteria in Recommendations: creating criteria (c-recommendations/c-algorithms/create-new-algorithm.md)
* **Next:** Getting more information about creating a feed: Create a feed (c-recommendations/c-products/feeds.md)

+++

<!-- ai-section-version: 1 | source-hash: 6b83d8b3 -->
