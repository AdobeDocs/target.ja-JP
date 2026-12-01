---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** Explains how priority works in a Target Experience Targeting activity and when visitors switch between experiences as their profiles evolve.

**Intents:**

* Understand how the order of experiences controls priority in an Experience Targeting activity.
* Find out what a visitor sees when the visitor qualifies for more than one audience.
* Find out when a visitor switches to a higher-priority or a lower-priority experience.
* Understand how an experience targeted to "All Visitors" behaves depending on its position in the order.
* Understand what happens in a single-experience Experience Targeting activity when a visitor ceases to qualify for the audience.

**Glossary:**

* **Priority** *(product-specific)*: the order of the experiences in the Target UI, from top to bottom, controls their priority.
* **All Visitors experience** *(product-specific)*: an experience targeted to "All Visitors"; when it is the last experience, it "catches" the visitors that have not qualified for any other experience.

**Terminology:**

* Canonical name: Experience Targeting activity

**FAQ:**

* Which experience does a visitor see when the visitor qualifies for more than one audience? The content of the experience that has the higher priority.
* How is the priority of experiences controlled in an Experience Targeting activity? By the order of the experiences in the Target UI, from top to bottom.
* What happens when a visitor starts qualifying for the audience of a higher-priority experience? The visitor switches to the higher-priority experience.
* What happens when a visitor stops qualifying for the current audience but starts qualifying for a lower-priority experience? The visitor switches to the lower-priority experience.
* What does a visitor see when the visitor stops qualifying for the current experience and does not qualify for another experience? Default content.
* What happens when an experience targeted to "All Visitors" is not the last in the order? The targeted experiences listed lower than the "All Visitors" experience are still evaluated.

**Examples:**

* Priority with two experiences: with one experience targeted to "United States" and one targeted to "New York", a visitor located in New York qualifies for both audiences, so the "New York" experience is defined before the "United States" experience in the Target UI. This example illustrates the priority situation.
* Switching to a higher-priority experience: a visitor who accessed the website from the United States qualified for Experience A (US visitors); after viewing the website from Germany, the visitor switched to Experience B (Germany visitors). This example illustrates the situation of a visitor switching to a higher-priority experience.
* Leaving the audience: a visitor who accessed the website from the United States qualified for Experience A (US visitors); after viewing the website from France, the visitor remains in the original experience. This example illustrates the situation of a visitor leaving the audience.
* Experience targeted to All Visitors: a visitor who accessed the website from the United States qualified for Experience A (US visitors); after viewing the website from Germany, the visitor remains in Experience A (US visitors). If this is undesirable, a new audience explicitly defined as the inverse of the targeted audience can be created.
* Single-experience activity: with a single-experience Experience Targeting activity, visitors remain in an experience even if they cease to qualify for the audience that put them in that experience. If this is undesirable, another experience can be created that is targeted to the inverse audience (for example, "Not United States" as opposed to "United States"), or an A/B Test activity targeted to the desired audience with 100% traffic allocation can be created.

**Best practices:**

* Define the more targeted experience before the broader one, because the order of the experiences in the Target UI controls their priority.

**Related pages:**

* Visitor profile changes by category affinity (Target automatically captures the categories that visitors view and calculates the affinity of the visitors for each category for targeting purposes): category affinity (c-target/c-visitor-profile/category-affinity.md)

**Personas:**

* **marketer:** Can control the priority of experiences in an Experience Targeting activity through their order in the Target UI, from top to bottom, defining the more targeted experience before the broader one. Can have a visitor who qualifies for more than one audience see the content of the higher-priority experience, switch to a higher-priority or lower-priority experience, or see default content when the visitor stops qualifying for the current experience and does not qualify for another experience. The page states that an experience targeted to "All Visitors" that is not the last in the order still lets the targeted experiences listed lower be evaluated. Where: "How visitors are served".

**Onboarding:**

* **Level:** Intermediate
* **First minimal step:** Define the more targeted experience before the broader one in the Target UI, because the order of the experiences from top to bottom controls their priority.

+++

<!-- ai-section-version: 1 | source-hash: a2524700 -->
