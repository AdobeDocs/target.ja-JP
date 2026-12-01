---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** Explains, through seven scenarios with examples, how changes made to a page outside of Target affect the ability of Target to display an experience.

**Intents:**

* Understand how the Target selector determines where an experience displays.
* Find out whether a page change made outside of Target might affect the ability of Target to find the location and display the experience.
* Check, for each of the seven scenarios, whether the action is applied.
* Understand why inserting an element with the same class name as the selected element breaks the selector.

**Glossary:**

* Target selector *(product-specific)*: determines where an experience displays.

**Applicability:**

* Applies: the scenarios use list items as examples, but the concepts apply to any element.

**Terminology:**

* Canonical name: Target selector (variant: selector)
* Do not confuse: "unique class" ≠ "ID" (the selector always works with a unique class, which is not equivalent to an ID)

**FAQ:**

* Q: What determines where an experience displays?
  A: The Target selector determines where an experience displays.
* Q: Can a page modified outside of Target affect the display of an experience?
  A: Yes. When a page is modified outside of Target, the changes might affect the ability of Target to find the location and display the experience.
* Q: What does the selector do when no class is assigned to the element?
  A: When no class is assigned to the element, the selector counts the previous siblings that have the same tag name.
* Q: Is the action applied when an element with a different class name is inserted before the selected element?
  A: Yes, the action is applied, because `li.women-section:eq(0)` is not affected. If the first class on the element was added by JavaScript, delivery fails and the action is not applied.
* Q: Is the action applied when an element with the same class name as the selected element is inserted?
  A: No. A new element takes the first position, which breaks the selector.
* Q: Is the action applied when the class of the selected element is renamed?
  A: No, because `class` is not found.

**Examples:**

* Selector used in every scenario of the page, to show whether the action is applied after a page change: `#wrap > ul.nav:eq(0) > li.women-section:eq(0)`.
* Insert an element with a different class name before the selected element: action applied (`li.women-section:eq(0)` is not affected).
* Insert an element with the same class name as the selected element: action not applied (a new element takes the first position, which breaks the selector). Adding a similar list item with the same class, dynamically or manually, after the activity is created has the same result.
* Insert an element after the selected element: action applied (the new element is added at the same position relative to the parent element).
* Remove the element immediately preceding the selected element: action applied (the class of the selected item is not altered).
* Remove the element immediately following the selected element: action applied (the class of the selected item is not altered and the removed element has a unique class within its parent subtree).
* Remove the selected element: action applied (the element is removed successfully).
* Rename the class of the selected element: action not applied (`class` is not found).

**Personas:**

* **developer:** Can check, for each of the seven scenarios, whether the action is applied with the selector `#wrap > ul.nav:eq(0) > li.women-section:eq(0)`. The action is not applied when an element with the same class name as the selected element is inserted or when the class of the selected element is renamed. The page states that adding a similar list item with the same class, dynamically or manually, after the activity is created has the same result. Where: "Examples".

**Onboarding:**

* **Level:** Experienced

+++

<!-- ai-section-version: 1 | source-hash: 72946393 -->
