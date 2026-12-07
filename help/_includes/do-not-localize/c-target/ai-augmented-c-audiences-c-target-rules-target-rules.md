---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** The page explains how to target visitors with the categories of the audience builder, how rules and conditions are combined, and how to search and sort the list of audiences.

**Intents:**

* Drag and drop category attributes into the audience builder pane to create targeting rules or groups.
* Define a rule in a category, such as City=San Francisco in the Geo category.
* Combine multiple values in a category and rules across categories.
* Target custom profile parameters and `user.` parameters with the Visitor Profile category.
* Search the Audiences list and sort it by audience name or by last modified date.

**Glossary:**

* **Category** *(product-specific)*: A group of targeting attributes in the audience builder. The page names Geo, Browser, Traffic Sources and Visitor Profile.
* **Audience builder pane** *(product-specific)*: The area where you drag and drop attributes to create targeting rules (or groups).
* **Rule**: A targeting definition created in the audience builder for a category.
* **From Google** *(product-specific)*: A value set in the Traffic Sources category on the page to target users who come from Google.
* **Visitor Profile** *(product-specific)*: The category you drag and drop to target custom profile parameters and `user.` parameters.
* **Expression target** *(product-specific)*: The page says to create a custom expression target for AND conditions on the same parameter, and an expression target for complex targeting rules that include OR operations across categories.

**Terminology:**

* Do not confuse: "multiple values in a category" (OR condition) ≠ "rules across categories" (AND operator).

**FAQ:**

* **How are multiple values in a category combined?** Adding multiple values creates an OR condition. The visitor has to match only one of the values to meet the targeting condition.
* **How are rules across categories combined?** They are combined with the AND operator.
* **How do I create an AND condition on the same parameter?** Create a custom expression target.
* **How do I create a targeting rule that includes OR operations across categories?** Create an expression target.
* **How can I search the Audiences list?** Use the search box with any part of an audience name, or a specific string enclosed in quotes.

**Troubleshooting:**

* The desired parameter does not display when you drag and drop Visitor Profile: the parameter has not been fired by an mbox.

**Examples:**

* Target only Firefox users from San Francisco who access the site from Google: set the Geo category to target users from San Francisco, the Browser category to target users who use Firefox, and the Traffic Sources category to target users who come from From Google.

**Personas:**

* **marketer:** Can drag and drop category attributes such as Geo, Browser, Traffic Sources and Visitor Profile into the audience builder pane to create targeting rules. Can define a rule like City=San Francisco in the Geo category and select Done. Can add multiple values in a category to create an OR condition. Can combine rules across categories with the AND operator, for example Firefox users from San Francisco who come from Google. Can create a custom expression target for AND conditions on the same parameter, or an expression target for OR operations across categories. Can target custom profile parameters and `user.` parameters with Visitor Profile. Can search the Audiences list with any part of an audience name or a string in quotes, and sort it by audience name or last modified date. The page states that a Visitor Profile parameter does not display when it has not been fired by an mbox. Where: "Combine conditions and rules".

**Onboarding:**

* **Level:** Beginner
* **First minimal step:** Drag and drop the desired category attributes into the audience builder pane to create targeting rules (or groups).
* **Success check:** After you create a rule and select Done, a summary of the rule displays next to the targeting link for the level that is targeted.

+++

<!-- ai-section-version: 1 | source-hash: e6d8c380 -->
