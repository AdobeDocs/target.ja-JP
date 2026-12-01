---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** Explains how to send multi-value data to Adobe Target Recommendations and how to use it in inclusion rules with the multi-value operators.

**Intents:**

* Understand what a multi-value field is and when to use one.
* Send multi-value data to Target Recommendations as a JSON array, including in a CSV file.
* Use the operators is contained in list and is not contained in list in inclusion rules.
* Exclude recently watched items from recommendations with a profile script.
* Recommend items from the favorites of a user.
* Create criteria that use multi-value filtering rules through the Adobe Target APIs.

**Glossary:**

* **Multi-value field**: a field that holds several values for the same item or visitor.
* **is contained in list** *(product-specific)*: an operator available for multi-value entity, profile, and mbox attributes.
* **is not contained in list** *(product-specific)*: an operator available for multi-value entity, profile, and mbox attributes.

**Guardrails:**

* Support for dynamic matching to multi-value attributes is currently available only in criteria that use a profile attribute matching or parameter (mbox) attribute matching rule that compares a single value on the left side to a multi-value on the right side.
* Multi-value attributes are not currently supported in promotions, entity attribute matching, or for lists on the left side of inclusion rules.

**Terminology:**

* Canonical name: multi-value attributes (variants: multi-value field, multi-value data)
* Product name: Adobe Target Recommendations (variants: Target Recommendations, Recommendations)

**FAQ:**

* How does Recommendations identify multi-value data? It should be sent as a JSON array, and when an entity attribute, profile attribute, or mbox parameter is provided as multi-value in this format, Recommendations automatically infers that the field is multi-value.
* How is a multi-value entity attribute sent in a CSV file? As a JSON array in the cell of the attribute.
* Which operators can be used with multi-value entity, profile, and mbox attributes? is contained in list and is not contained in list.
* Can multi-value attributes be used in promotions? No, multi-value attributes are not currently supported in promotions.
* Can criteria that use multi-value filtering rules be created through the APIs? Yes, they can be created through the Adobe Target APIs, like all criteria.

**Examples:**

* Exclude recently watched items: to prevent any movies in the last ten watched movies of the user from being recommended, write a profile script called `user.lastWatchedMovies` that tracks the last ten viewed movies as a JSON array, then use the inclusion rule Profile Attribute Matching `id - is not contained in list - user.lastWatchedMovies`. Its JSON API representation uses the operation `isNotContainedInList` with a source of type `PROFILE`.
* Recommend items from the favorites of the user: to recommend concert tickets only when the band playing is one of the favorite bands of the user, two items are required, a profile variable called `profile.favoriteBands` and an attribute `entity.artistPerforming` in the catalog. The inclusion rule is Profile Attribute Matching `artistPerforming - is contained in list - profile.favoriteBands`. Its JSON API representation uses the operation `isContainedInList` with a source of type `PROFILE`.
* API creation of criteria recommending items from the favorites of a user: an API call to `https://<serverhost>/api/recs/<client>/criteria/item` creates a criteria where the entity attribute `id` is contained in the mbox parameter list `favorites` (operation `isContainedInList`, source of type `MBOX`). This call is paired with JavaScript on the page that passes in the content of the favorites with `mboxCreate`, as a JSON array.
* Scenarios for a multi-value field: movies offered to users (a given movie has multiple actors), tickets sold for concerts (a given user has multiple favorite bands), clothing sold (a shirt is available in multiple sizes).

**Related pages:**

* For a multi-value parameter in JavaScript (`targetPageParams`): Implementing multi-value attributes (c-recommendations/c-products/custom-entity-attributes.md)

**Personas:**

* **marketer:** Can use the operators is contained in list and is not contained in list with multi-value entity, profile, and mbox attributes in inclusion rules. The page states that support for dynamic matching to multi-value attributes is currently available only in criteria that use a profile attribute matching or parameter (mbox) attribute matching rule that compares a single value on the left side to a multi-value on the right side. Where: "Use multi-value attributes in inclusion rules".
* **developer:** Can send multi-value data to Recommendations as a JSON array, send a multi-value entity attribute in a CSV file as a JSON array in the cell of the attribute, and create criteria that use multi-value filtering rules through the Adobe Target APIs. The page states that Recommendations automatically infers that the field is multi-value when an entity attribute, profile attribute, or mbox parameter is provided in this format. Where: "FAQ".

**Onboarding:**

* **Level:** Intermediate, Experienced
* **First minimal step:** Send multi-value data to Recommendations as a JSON array.

+++

<!-- ai-section-version: 1 | source-hash: 4f353693 -->
