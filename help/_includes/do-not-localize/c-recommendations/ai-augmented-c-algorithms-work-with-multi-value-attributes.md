---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** The page explains how to send multi-value data to Adobe Target Recommendations as a JSON array and how to use it in inclusion rules with the multi-value operators.

**Intents:**

* Understand what a multi-value field is.
* Send multi-value data to Recommendations as a JSON array, including in a CSV file.
* Know that Recommendations automatically infers that a field is multi-value when an entity attribute, profile attribute, or mbox parameter is provided in the JSON array format.
* Use the operators "is contained in list" and "is not contained in list" in inclusion rules.
* Create criteria that use multi-value filtering rules through the Adobe Target APIs.

**Glossary:**

* **Multi-value field:** A field that holds several values for the same item or visitor.
* **Multi-value operators:** The operators available for multi-value entity, profile, and mbox attributes: "is contained in list" (`isContainedInList` in the JSON API representation) and "is not contained in list" (`isNotContainedInList` in the JSON API representation). *(product-specific)*
* **JSON array:** The format in which multi-value data is sent to Recommendations.

**Guardrails:**

* Support for dynamic matching to multi-value attributes is currently available only in criteria that use a profile attribute matching or parameter (mbox) attribute matching rule that compares a single value on the left side to a multi-value on the right side.
* Multi-value attributes are not currently supported in promotions, in entity attribute matching, or for lists on the left side of inclusion rules.

**Terminology:**

* Canonical name: Adobe Target Recommendations — variants: Target Recommendations, Recommendations

**FAQ:**

* **How is multi-value data sent to Recommendations?** It is sent as a JSON array. In a CSV file, a multi-value entity attribute is sent as a JSON array in the cell of the attribute.
* **How does Recommendations know that a field is multi-value?** When an entity attribute, profile attribute, or mbox parameter is provided as multi-value in the JSON array format, Recommendations automatically infers that the field is multi-value.
* **Which operators work with multi-value attributes?** "is contained in list" and "is not contained in list", for multi-value entity, profile, and mbox attributes.
* **Can multi-value attributes be used in promotions?** Multi-value attributes are not currently supported in promotions.
* **Can criteria with multi-value filtering rules be created through the APIs?** Yes, they can be created through the Adobe Target APIs, like all criteria.

**Examples:**

* Exclude recently watched items: write a profile script called `user.lastWatchedMovies` that tracks the last ten viewed movies as a JSON array, then use the rule `id - is not contained in list - user.lastWatchedMovies` under Profile Attribute Matching.
* Recommend items from the favorites of the user: use a profile variable called `profile.favoriteBands` and an attribute `entity.artistPerforming` in the catalog, with the rule `artistPerforming - is contained in list - profile.favoriteBands` under Profile Attribute Matching.
* API creation of criteria: the sample API call creates a criteria where the entity attribute `id` is contained in the mbox parameter list `favorites`, paired with JavaScript on the page that passes the mbox parameter "favorites" as a JSON array.

**Related pages:**

* Multi-value parameter in JavaScript (`targetPageParams`): Implementing multi-value attributes (c-recommendations/c-products/custom-entity-attributes.md)

**Personas:**

* **marketer:** Can use the operators is contained in list and is not contained in list with multi-value entity, profile, and mbox attributes in inclusion rules. One example excludes the last ten watched movies of a user. The page states that multi-value attributes are not currently supported in promotions, entity attribute matching, or for lists on the left side of inclusion rules. Where: "Use multi-value attributes in inclusion rules".
* **developer:** Can send multi-value data to Recommendations as a JSON array, including in the cell of a multi-value entity attribute in a CSV file. Can create criteria with `isContainedInList` or `isNotContainedInList` inclusion rules through the Adobe Target APIs, with the mbox parameter `favorites` passed as a JSON array. Where: "Send multi-value data".

**Onboarding:**

* **Level:** Intermediate, Experienced
* **First minimal step:** Send the multi-value data to Recommendations as a JSON array, for example in the cell of the entity attribute in a CSV file.
* **Success check:** When an entity attribute, profile attribute, or mbox parameter is provided as a JSON array, Recommendations automatically infers that the field is multi-value.

+++

<!-- ai-section-version: 1 | source-hash: 67744769 -->
