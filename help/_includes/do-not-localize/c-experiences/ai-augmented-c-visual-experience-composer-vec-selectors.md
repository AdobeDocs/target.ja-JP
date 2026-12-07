---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** Explains how element selectors work in the Visual Experience Composer (VEC), how to choose which selectors are used in the account preferences, and how Target generates a selector for an element.

**Intents:**

* Understand what an element selector is in the VEC.
* Choose which CSS selectors are used by setting the preferences under Administration > Visual Experience Composer.
* Understand how Target generates a selector for an element that has an ID, a class, or no class.
* Read a generated selector such as `#container` > `ul.navigation:eq(0)` > `li.item:eq(0)`.
* Know that a selector other than the one Target generates can be added.

**Glossary:**

* **Element selector:** A CSS expression that can identify one or more elements.
* **Use element IDs** *(product-specific)*: An account preference. Disable it if the same ID is used for multiple elements, or if element IDs might change on page load.
* **Use element classes** *(product-specific)*: An account preference. Disable it if element classes on a page might change.
* **Use preferred selectors** *(product-specific)*: An account preference. Enable it to use unique selectors in the VEC to identify key areas of the website.
* **`eq`:** Gives the index of the element that has "tagName=UL" and the first class `navigation`, so the index is 0 in the page example.
* **" > ":** In a selector, indicates the immediate child.

**Guardrails:**

* Element classes are available as selectors in A/B Test, Automated Personalization, and Multivariate Test activities.
* Any CSS selector can be used, as long as it uniquely identifies an element in the DOM. Target does not mandate its own approach: any selector can be added, as long as it uniquely identifies the element.

**Terminology:**

* Canonical name: Visual Experience Composer — Acronym: VEC
* Related terms used on the page: element IDs, element classes, preferred selectors, CSS selectors, DOM.

**FAQ:**

* **Where do I choose whether element classes or element IDs are used?** In the account preferences: select Administration > Visual Experience Composer, then choose the preferred CSS selectors.
* **When should I disable Use element IDs?** When the same ID is used for multiple elements, or when element IDs might change on page load.
* **When should I disable Use element classes?** When element classes on a page might change.
* **How does Target generate a selector for an element with an ID?** The selector is the ID, for example `#container` for `id="container"`.
* **How does Target generate a selector for an element with a class?** It attempts to use the first class of any classes present on the element, and it attempts to parse the parent element until it finds the `<HTML>` element or an element with an ID. An ID found on a parent contributes to the selector.
* **How does Target generate a selector for an element without a class?** It uses `tagName` for the element and traverses up the parent element until either the `<HTML>` element or an element with an ID is found. An example selector is `#container` > `ul.navigation:eq(0)` > `li:nth-of-type(4)`.

**Examples:**

* An element with `id="container"` gets the selector `#container`.

**Related pages:**

* Choosing when to use CSS selectors and when to use unique IDs: Visual Experience Composer best practices and limitations (c-experiences/c-visual-experience-composer/experience-composer-best-practices.md)

**Personas:**

* **admin:** Can set the account preferences under Administration > Visual Experience Composer by choosing the preferred CSS selectors: Use element IDs, Use element classes and Use preferred selectors. Can disable Use element IDs if the same ID is used for multiple elements or if element IDs might change on page load. Can disable Use element classes if element classes on a page might change. Can enable Use preferred selectors to use unique selectors in the VEC to identify key areas of the website. The page states that element classes are available as selectors in A/B Test, Automated Personalization, and Multivariate Test activities. Where: "FAQ".
* **developer:** Can read how Target generates a selector: an element with id="container" gets `#container`, for an element with a class, Target attempts to use its first class, and an element without a class uses tagName. Can read a generated selector such as `#container` > `ul.navigation:eq(0)` > `li:nth-of-type(4)`, where " > " indicates the immediate child. Can use any CSS selector, as long as it uniquely identifies an element in the DOM. The page states that Target does not mandate its own approach. Where: "Examples".

**Onboarding:**

* **Level:** Experienced
* **First minimal step:** Select Administration > Visual Experience Composer, then choose the preferred CSS selectors: Use element IDs, Use element classes or Use preferred selectors.

+++

<!-- ai-section-version: 1 | source-hash: 80336053 -->
