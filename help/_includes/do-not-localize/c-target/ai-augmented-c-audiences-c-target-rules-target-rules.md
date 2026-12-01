---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** Adobe Target lets you target on category attributes by dragging them into the Audience Builder pane to create targeting rules, combine rules across categories, and search and sort the Audiences list.

**Intents:**

* Create targeting rules (or groups) for category attributes in the Audience Builder pane.
* Apply one or more targeting conditions to a selected category.
* Refine a rule by adding more conditions or by creating additional rules in other categories.
* Target custom profile parameters and `user.` parameters by dragging and dropping Visitor Profile.
* Search the Audiences list and sort it by audience name or by the date when it was last modified.

**Glossary:**

* **Category** *(product-specific)*: an attribute you can target on, such as Geo, Browser or Traffic Sources.
* **Audience Builder pane** *(product-specific)*: the pane where you drag and drop the desired attributes to create targeting rules (or groups).
* **Visitor Profile** *(product-specific)*: what you drag and drop to target custom profile parameters and `user.` parameters, then choose the parameter you want to use to target your activity.

**Terminology:**

* "targeting rules" = "groups"

**FAQ:**

* **What happens when I add multiple values to a targeting condition?** Adding multiple values creates an OR condition: the visitor has to match only one of the values to meet the targeting condition.
* **How do I create an AND condition on the same parameter?** Create a custom expression target.
* **How are rules from different categories combined?** The rules created across categories are combined with the AND operator.
* **How do I create complex targeting rules that include OR operations across categories?** Create an expression target.
* **Why does the parameter I want to target not display after I drag and drop Visitor Profile?** The parameter has not been fired by an mbox.
* **How do I search the Audiences list?** Use the search box. You can search for any part of an audience name, or you can enclose a specific string in quotes.

**Troubleshooting:**

* The desired parameter does not display (when choosing a parameter after dragging and dropping Visitor Profile): the parameter has not been fired by an mbox.

**Examples:**

* Geo category with the rule City=San Francisco: an example of a targeting condition applied to a selected category.
* Target only Firefox users from San Francisco who access your site from Google: set the Geo category to target users from San Francisco, the Browser category to target users using Firefox, and the Traffic Sources category to target users coming from From Google.

**Personas:**

* **marketer:** Can create targeting rules (or groups) on category attributes by dragging and dropping the desired attributes into the Audience Builder pane. Can apply one or more targeting conditions to a selected category, such as City=San Francisco in the Geo category. Adding multiple values creates an OR condition, so the visitor has to match only one of the values. Can create a custom expression target for AND conditions on the same parameter. Can combine rules across categories, which are combined with the AND operator, for example Geo for San Francisco, Browser for Firefox and Traffic Sources for From Google. Can create an expression target for complex targeting rules that include OR operations across categories. Can target custom profile parameters and `user.` parameters by dragging and dropping Visitor Profile. If the desired parameter does not display, the parameter has not been fired by an mbox. Can search the Audiences list for any part of an audience name or for a specific string in quotes, and sort it by audience name or by the date when it was last modified. Where: "Get started with categories for audiences".

**Onboarding:**

* **Level:** Beginner
* **First minimal step:** Drag and drop the desired category attributes into the Audience Builder pane to create targeting rules (or groups).
* **Success check:** After you create a rule and select Done, a summary of the rule displays next to the targeting link for the level you are targeting.

+++

<!-- ai-section-version: 1 | source-hash: 4664f8c8 -->
