---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** Profile Attribute Matching filters recommendations dynamically in Adobe Target Recommendations by comparing items (entities) against a value stored in the profile of the visitor.

**Intents:**

* Show recommendations that match a value stored in the profile of the visitor, such as size or favorite brand.
* Recommend only the items where the brand equals the value or text stored in `profile.favoritebrand`.
* Match jobs to job seekers by recommending only the jobs that are in the same city as the job seeker.
* Filter recommendations based on whether a visitor clicked more small fans or more large fans.

**Glossary:**

* **Profile Attribute Matching** *(product-specific)*: an option that recommends only the items that match an attribute from the profile of the visitor.
* **Profile script** *(product-specific)*: a script that tracks and counts the number of times the value of `entity.size` is set to small versus large.

**Terminology:**

* Synonyms: "items" = "entities".

**FAQ:**

* **What does Profile Attribute Matching do?** It shows recommendations that match a value stored in the profile of the visitor, such as size or favorite brand.
* **Is the process for inclusion rules different for criteria and promotions?** The process for creating and using inclusion rules for criteria and promotions is similar, as are the use cases and examples. For more information, see Use dynamic and static inclusion rules.
* **What does a rule on `profile.favoritebrand` return?** It recommends items only where the brand equals the value or text stored in `profile.favoritebrand`.
* **How are jobs matched to job seekers?** Only the jobs that are in the same city as the job seeker are recommended.
* **How are recommendations filtered by fan size?** Each page sets the value of the `entity.size` parameter based on whether the size of the fan in the image is small or large, and a profile script tracks and counts how many times each value is set. When the visitor returns to the Home Page, filtered recommendations are displayed based on whether more small fans or large fans were clicked.

**Examples:**

* Profile Attribute Matching, eyeglasses: a company that sells eyeglasses stores the favorite frame color of a visitor as "walnut." For that visitor, recommendations are set up to return only eyeglass frames that match "walnut" in color.
* Profile Attribute Matching, clothing size: a profile parameter can be defined for the clothing size (for example, Small, Medium, or Large) of a visitor. A recommendation can be set up to match that profile parameter and return only the products in the preferred clothing size of the visitor.
* Favorite brand: the rule `brand - equals - the value/text stored in - profile.favoritebrand` recommends items only where the brand equals the value stored in `profile.favoritebrand`. If a visitor is looking at running shorts from a particular brand, only the recommendations that match the favorite brand of that visitor are displayed.
* Profile Attribute Matching, jobs: the rule `jobCity - equals - the value/text stored in - profile.usersCity` matches the location of a job seeker from the profile of the visitor to a job listing.
* Profile Attribute Matching, electric fans: each page sets the value of the `entity.size` parameter, a profile script counts small versus large, and filtered recommendations are displayed on the Home Page based on whether more small fans or large fans were clicked.

**Related pages:**

* For more information about inclusion rules for criteria and promotions: Use dynamic and static inclusion rules (c-recommendations/c-algorithms/use-dynamic-and-static-inclusion-rules.md)

**Personas:**

* **marketer:** Can use Profile Attribute Matching to show recommendations that match a value stored in the profile of the visitor, such as size or favorite brand. Can create a rule that recommends items only where the brand equals the value or text stored in `profile.favoritebrand`. Can match jobs to job seekers by recommending only the jobs that are in the same city as the job seeker. Where: "FAQ".

**Onboarding:**

* **Level:** Intermediate
* **First minimal step:** Use Profile Attribute Matching to create a rule that recommends items only where the brand equals the value or text stored in `profile.favoritebrand`.
* **Next:** Create and use inclusion rules for criteria and promotions: Use dynamic and static inclusion rules (c-recommendations/c-algorithms/use-dynamic-and-static-inclusion-rules.md)

+++

<!-- ai-section-version: 1 | source-hash: f6251275 -->
