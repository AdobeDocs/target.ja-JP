---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** Entity attributes pass product or content information to Adobe Target Recommendations, and the page lists the available variables and how to define each one.

**Intents:**

* Pass product or content information to Recommendations with entity attributes.
* Find which entity variables are available, whether each accepts a single value or multiple values, and an example of each.
* Define `entity.id`, `entity.categoryId`, and `entity.inventory` correctly.
* Define custom entity attributes.
* Prevent an mbox call from incrementing behavioral data counters for an algorithm with `entity.event.detailsOnly`.

**Glossary:**

* **Entity**: an item you want to recommend, such as a product, content (articles, slide shows, images, movies, and television shows), a job listing, or a restaurant.
* **`entity.id`**: the name in the code of the `productId` or `productPurchasedId` that Recommendations sends and that is used in the algorithms.
* **Custom entity attribute** *(product-specific)*: an `entity.`*custom* variable that provides additional information about the item.
* **`entity.event.detailsOnly`**: a parameter that prevents an mbox call from incrementing behavioral data counters for an algorithm.

**Guardrails:**

* `entity.id` must match the `productPurchasedId` sent to the order confirmation page and the `productId` used in Adobe Analytics product reports.
* Entity attribute values that you pass to Recommendations expire after 61 days.
* All entity parameter attributes are case-sensitive.
* Most predefined parameters accept a single value only, with new values overwriting old values. The `categoryId` parameter is the exception.
* `entity.id` is required and accepts a single value only. Its values must not contain spaces, slashes, ampersands, question marks, percentage symbols, commas, or other punctuation characters that require URL encoding when passed in a REST API call. Hyphens and underscores are allowed. Including invalid punctuation in an `entity.id` value causes some Recommendations functionality to fail.
* `entity.categoryId` accepts a comma-delimited list of categories. New `categoryId` values do not overwrite existing values but are appended during entity update. The `categoryId` value is limited to 250 characters.
* To show a recommendation based on a category in a Category page, only one `categoryId` can be passed into the mbox used to display that particular recommendation, and its value must match exactly the value of `entity.categoryId` passed on the Product Detail page.
* `entity.inventory` requires an integer or long value.
* `entity.value`: only the decimal format is supported (for example, 15.99). The comma format (15,99) is not supported.
* You can define up to 100 custom variables. You cannot use predefined entity attribute names for custom entity attributes.
* The attribute `entity.environment` is reserved by the system and cannot be used for custom entity attributes. Attempts to pass `entity.environment` using `targetPageParams`, feed, or API are ignored.
* Multi-value custom entity attributes (JSON array) require valid JSON arrays.

**Applicability:**

* at.js 1.*x* with `mboxCreate`: the display information mbox looks like the example on the page.
* at.js 2.*x*: `mboxCreate` is no longer supported. To pass product or content information to Recommendations, use `targetPageParams`.

**Terminology:**

* Canonical name: entity attributes (variant: entity parameter attributes)
* Canonical name: Adobe Target Recommendations (variant: Recommendations)
* Synonyms: "`productId` or `productPurchasedId`" = "`entity.id`" (the page says the former is referred to as `entity.id` in the code)

**FAQ:**

* **How long do entity attribute values last?** Entity attribute values that you pass to Recommendations expire after 61 days.
* **Which entity variable is required?** `entity.id` is required and accepts a single value only.
* **How many custom variables can I define?** You can define up to 100 custom variables, and you can specify any unused attribute name for each custom attribute.
* **Can I use `entity.environment` as a custom entity attribute?** No. `entity.environment` is reserved by the system, and attempts to pass it using `targetPageParams`, feed, or API are ignored.
* **What does `entity.event.detailsOnly` do?** It prevents an mbox call from incrementing behavioral data counters for an algorithm.
* **What happens to products with `entity.inventory` not set in delivery?** If an inclusion rule, collection rule, or criteria setting uses `entity.inventory` > 0 or `entity.inventory` = 0, Target evaluates the value to TRUE and includes the products where the inventory is not set.

**Troubleshooting:**

* Known issue: Product Search is inconsistent with delivery for inventory value attributes that are not set. For example, for a rule with `entity.inventory` = 0, Product Search does not display products where the inventory value is not set.

**Examples:**

* Example of an mbox that passes entity attributes: an `mboxCreate('productPage', ...)` call with `entity.id`, `entity.name`, `entity.categoryId`, `entity.pageUrl`, `entity.venue`, `entity.secondary`, `entity.thumbnailUrl`, `entity.message`, `entity.value`, and `entity.inventory` (for at.js 1.*x*).
* Category values for `entity.categoryId`: a Product Detail page passes `womens`, `womens:sweaters`, `womens:sweaters:cardigans`; a Category page for Sweaters passes `womens:sweaters`; a Category page for Cardigans passes `womens:sweaters:cardigans`.
* Subcategories in `entity.categoryId`: a colon (:) can separate subcategories within the category value, as in `Womens, Womens:Outerwear, Womens:Outerwear:Jackets, Womens:Outerwear:Jackets:Parka, Womens:Outerwear:Jackets:Caban`.
* Custom entity attributes: `entity.genre` can define a book or movie. A ticket vendor can create attributes for an event venue and for a secondary performer, such as a visiting team in a sporting event or an opening act in a concert (for example, `'entity.secondary=Rockies'`). A multi-value example is `'entity.secondary=["band1",&nbsp;"band2"]'`.
* `entity.event.detailsOnly`: with `mboxCreate('myMbox', ..., 'entity.id = 123', 'entity.inventory = 4')`, the mbox call updates the catalog and behavioral data. With `'entity.event.detailsOnly=true'` added, the mbox call updates only the catalog.
* Product page mbox: if the mbox is on a product page, you can include both the product ID and category ID. The selected algorithm determines which displays: the product ID is used for affinity algorithms and the category ID is used for category algorithms.

**Best practices:**

* Adobe recommends that you pass the latest value of each entity attribute to Recommendations at least once per month for each item in your catalog.
* Relative URLs are preferred for `pageUrl` and `thumbnailUrl` rather than absolute URLs because recommendations receive data being sent from all environments on your site. Using relative URLs avoids hardcoded links to a staging or development server.

**Related pages:**

* For character and value limits of custom entity attributes: Custom entity attributes (c-recommendations/c-products/custom-entity-attributes.md)
* For correct syntax of multi-value custom entity attributes (valid JSON arrays): Custom entity attributes (c-recommendations/c-products/custom-entity-attributes.md)

**Personas:**

* **developer:** Can pass product or content information to Recommendations with entity attributes such as `entity.id`, `entity.categoryId`, `entity.inventory` and `entity.value`. Can define up to 100 custom variables. The page states that entity attribute values that you pass to Recommendations expire after 61 days. Where: "Guardrails".

**Onboarding:**

* **Level:** Intermediate, Experienced
* **First minimal step:** If you use at.js 2.x, pass product or content information to Recommendations with targetPageParams.
* **Next:** For character and value limits of custom entity attributes: Custom entity attributes (c-recommendations/c-products/custom-entity-attributes.md)

+++

<!-- ai-section-version: 1 | source-hash: b8db3187 -->
