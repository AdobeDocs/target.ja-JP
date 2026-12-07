---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** Explains how to display visitor and activity information in Adobe Target offers with dynamic values that Adobe Target replaces on the server side, including the syntax, the available values, default values, and escaping.

**Intents:**

* Display visitor information stored in the Adobe Target profile in an offer.
* Display activity information, such as the name of the activity or of the experience, in an offer.
* Pass a profile parameter in the page load request with at.js 2.x and use it in an offer.
* Find which values can be replaced by their content in an offer.
* Write a default value for an attribute that does not exist or is blank.
* Escape or unescape a displayed value.

**Glossary:**

* **Token replacement** *(product-specific)*: the replacement of a value, such as `${profile.age}`, by its content in an offer. The page states that the variables are replaced with their value on the server side, so the display requires no quotes or other JavaScript.
* **In-mbox profile parameters** *(product-specific)*: values available for token replacement, for example `${profile.age}`.
* **Profile parameters passed into an mbox:** use the syntax `${profile.parameter}`.
* **Script profile parameters** *(product-specific)*: values available for token replacement, for example `${user.lifetimeSpend}`.
* **Profile parameters created in a profile script:** use the syntax `${user.parameter}`.
* **Mbox parameters** *(product-specific)*: values available for token replacement, for example `${mbox.favoriteColor}`.
* **Campaign information** *(product-specific)*: `${campaign.name}`, `${campaign.recipe.name}`, `${campaign.id}`, `${campaign.recipe.id}`, and `${campaign.recipe.trafficType}`.
* **Past behavior** *(product-specific)*: `${user.endpoint.lastPurchasedEntity}`, `${user.endpoint.lastViewedEntity}`, `${user.endpoint.mostViewedEntity}`, and `${user.endpoint.categoryAffinity}`.
* **Unique visitor ID, unique session ID, first session of the visitor:** `${user.pcId}`, `${user.sessionId}`, and `${user.isFirstSession}` (true or false).
* **default:** used in the token syntax to set the value written out when the attribute does not exist or is blank, for example `${user.testAttribute default="All Items!"}`.
* **show_blank:** used in the token syntax, set with `show_blank="true"`, to write out an empty attribute value instead of the default when the empty value is valid.
* **encode:** used in the token syntax with the values `"escape"` and `"unescape"` to escape and unescape displayed values.
* **targetPageParams():** the function with which the profile parameter is passed in the page load request with at.js 2.x. Example parameter: `"profile.keyword": "World Cup"`.

**Guardrails:**

* In a Recommendations design, a dynamic attribute renders properly only with a backslash before the dollar sign, for example `\${user.endpoint.lastViewedEntity}`.
* Offer parameters (`offer.name`, `offer.id`) used in the content of an offer are evaluated at the experience level. When the offer is one of several offers set on an experience, the parameter takes the value of the last added offer.

**Terminology:**

* Page wording for the feature: "dynamic values", "dynamic text", "dynamic offers", "dynamic attribute", "dynamic data" (title of the page), "token replacement" (in the heading "Values available for token replacement").
* Do not confuse: `${profile.parameter}` (profile parameters passed into an mbox) ≠ `${user.parameter}` (profile parameters created in a profile script).

**FAQ:**

* **Which syntax do I use for a profile parameter passed into an mbox?** Use `${profile.parameter}`.
* **Which syntax do I use for a profile parameter created in a profile script?** Use `${user.parameter}`.
* **What is written out when the attribute does not exist or is blank?** The value of `default`, for example "All Items!" for `${user.testAttribute default="All Items!"}`.
* **How do I write out an empty attribute value instead of the default?** Add `show_blank="true"`, as in `${user.testAttribute default="All Items!" show_blank="true"}`.
* **Why can a value be escaped?** The page states that offers are written in JavaScript, so a single apostrophe can be confused with a quote. A value with an apostrophe can be escaped so that it does not break the JavaScript on the page.
* **Which value does `offer.name` or `offer.id` take when several offers are set on an experience?** The value of the last added offer.

**Examples:**

* Promote a discounted offer to "refill" or "replenish" the last product purchased: one offer with dynamic text reads the "last product purchased" from the profile and displays a link in the offer, instead of a separate offer for every item in the catalog.
* A visitor arrives on the landing page with `keyword=world cup`. The offer displays the term *World cup*.
* Personalize a recommendations label with the last item added to the cart of the visitor (Nike Air Max 1000s), the color preference of the visitor (black), and the favorite non-shoe category of the visitor (hoodies). Result: "Accessorize your 'Nike Air Max 1000s' with these cool 'black' 'hoodies'!"
* With at.js 2.x, `targetPageParams` returns `"profile.keyword": "World Cup"`. The HTML offer code `Get your ${profile.keyword} information here!` displays "Get your World Cup information here!" to the visitor.

**Related pages:**

* Additional examples for Recommendations designs: Design Overview (c-recommendations/c-design-overview/design-overview.md)

**Personas:**

* **marketer:** Can display visitor information stored in the Adobe Target profile and activity information, such as the name of the activity or of the experience, in an offer. Can use `${campaign.name}`, `${user.isFirstSession}` or `${user.endpoint.lastPurchasedEntity}` so that one offer returns personalized content, for example a link to refill the last product purchased. The page states that in a Recommendations design, a dynamic attribute renders properly only with a backslash before the dollar sign. Where: "Business cases".
* **developer:** Can pass a profile parameter such as `"profile.keyword": "World Cup"` with `targetPageParams()` in the page load request with at.js 2.x, then use `${profile.keyword}` in HTML offer code. Can use `${profile.parameter}` for in-mbox parameters and `${user.parameter}` for profile script parameters. Can set `default="All Items!"`, `show_blank="true"` and `encode="escape"` or `"unescape"` in the token syntax. The page states that `offer.name` and `offer.id` take the value of the last added offer when several offers are set on an experience. Where: "Implementation".

**Onboarding:**

* **Level:** Intermediate
* **First minimal step:** Pass a profile parameter in the page load request with `targetPageParams()` in at.js 2.x, for example `"profile.keyword": "World Cup"`.
* **Success check:** The offer code `Get your ${profile.keyword} information here!` displays the text "Get your World Cup information here!" to the visitor.
* **Next:** For additional examples for Recommendations designs: Design Overview (c-recommendations/c-design-overview/design-overview.md)

+++

<!-- ai-section-version: 1 | source-hash: 1ed74ee8 -->
