---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** Using Adobe Analytics as the behavioral data source allows Adobe Target Recommendations activities to use the view-based and purchase-based behavioral data from Analytics, through product variables in Analytics that are mapped in a Target feed.

**Intents:**

* Understand when to use Adobe Analytics as the behavioral data source in Adobe Target Recommendations activities.
* Choose between a Target mbox and Analytics as the data source.
* Identify the product variables to set up in Analytics for Target Recommendations.
* Create a feed with Analytics Classifications in Target.
* Understand which values must still be passed in the Target mbox call.

**Glossary:**

* **Behavioral Data Source** *(product-specific)*: the option selected while creating criteria in Recommendations, with the values Adobe Target or Analytics.
* **Product variables** *(product-specific)*: variables implemented in Analytics with the attributes that are required for Target Recommendations.

**Guardrails:**

* Regular eVars and Props are not sufficient for Analytics and Target to exchange this data automatically.
* Analytics data is sent through a daily feed. Behavioral results can take up to 24 hours to be reflected in the recommendations results on the site.
* The `entity.id` and `entity.categoryId` values must still be passed in the Target mbox call. The other attributes can be passed through an Analytics feed.
* With dynamic inclusion rules used with the Analytics feed approach, the timing must be considered: the entity variables that are supposed to match the profile variables depend on the data layer, which might appear much later on the page.

**Prerequisites and permissions:**

* Product variables implemented in Analytics with the attributes that are required for Target Recommendations. A Target Recommendations sample feed format guides which attributes must be defined in the product variables.
* The product variable values must later be "mapped" in the Target UI to the respective Target entity values.
* For a content site, the respective content pieces must be treated as "products", and the associated attributes of that content must be passed as attributes.

**Terminology:**

* Canonical name: Adobe Analytics. Variant: Analytics.
* Canonical name: Adobe Target Recommendations. Variants: Target Recommendations, Recommendations.
* Canonical name: Product variables. Variant: "Product Variables".

**FAQ:**

* **Which options does the Behavioral Data Source option offer?** Adobe Target or Analytics, selected while creating criteria in Recommendations.
* **How long can it take for behavioral results to be reflected in the recommendations results?** Behavioral results can take up to 24 hours to be reflected in the recommendations results on the site, because Analytics data is sent through a daily feed.
* **Are regular eVars and Props sufficient to use Analytics data in Target?** No, regular eVars and Props are not sufficient for Analytics and Target to exchange this data automatically. Product variables are needed.
* **Must entity.id and entity.categoryId still be passed in the Target mbox call when Analytics is the behavioral data source?** Yes, the `entity.id` and `entity.categoryId` values must still be passed in the Target mbox call.
* **Which frequencies can be selected for a feed?** Daily, Weekly, Every 2 weeks, or Never.

**Troubleshooting:**

* Symptom: the two options Adobe Target and Analytics do not display in the account. Fix: contact Customer Care.

**Examples:**

* Analytics can be used as the behavioral data source to display recommendations on a retail site to users on a product detail page, based on what other users purchased from the same category in the last month, using Analytics data.
* Analytics can be used as the behavioral data source to display content on the home screen of a media site for the most popular content in a particular category that is currently trending, based on Analytics data.

**Best practices:**

* Test the behavioral data source, as with all Recommendations criteria settings.
* A Target mbox is a good fit when a lot of organic data is generated every day by users and little dependency on historical data is required.
* Analytics is a good fit when less organic data has been generated recently and the Analytics data is to be used.
* Consulting Adobe before setting up product variables is recommended, because some of the notes in the products documentation, for example about Category, require the judgment of the team that deploys it.
* The business should decide the granularity of the category level, or the category types, based on the requirements of the use case.

**Related pages:**

* Creating criteria in Recommendations, where the Behavioral Data Source option is selected: creating criteria (c-recommendations/c-algorithms/create-new-algorithm.md)
* Creating a feed in Target to map product variables: Create a feed (c-recommendations/c-products/feeds.md)

**Personas:**

* **marketer:** Can select the Behavioral Data Source option, Adobe Target or Analytics, while creating criteria in Recommendations, and select a feed frequency of Daily, Weekly, Every 2 weeks, or Never. The page states that behavioral results can take up to 24 hours to be reflected in the recommendations results on the site. Where: "FAQ".
* **developer:** Can pass the other attributes through an Analytics feed. The page states that the entity.id and entity.categoryId values must still be passed in the Target mbox call. The page also states that regular eVars and Props are not sufficient for Analytics and Target to exchange this data automatically. Where: "Guardrails".

**Onboarding:**

* **Level:** Intermediate, Experienced
* **First minimal step:** In Target, select Recommendations, then the Feeds tab, then Create Feed, select Analytics Classifications, and specify the report suite.
* **Previous:** Select the Behavioral Data Source option while creating criteria: creating criteria (c-recommendations/c-algorithms/create-new-algorithm.md)
* **Next:** Get more information about creating a feed: Create a feed (c-recommendations/c-products/feeds.md)

+++

<!-- ai-section-version: 1 | source-hash: fa53161a -->
