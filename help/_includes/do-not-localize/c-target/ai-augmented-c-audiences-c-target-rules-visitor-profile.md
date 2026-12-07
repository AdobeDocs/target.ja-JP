---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** The Visitor Profile category of the audience builder in Adobe Target lets you create audiences that target visitors who meet specific profile parameters, such as new or returning visitor, category affinity, and more.

**Intents:**

* Create an audience in Adobe Target that targets visitors who meet specific profile parameters.
* Add the Visitor Profile category to the audience builder pane.
* Choose one of the Visitor Profile options (for example New Visitor or Returning Visitor).
* Target custom profile parameters and `user.` parameters.
* Set up additional rules for the audience.

**Glossary:**

* **Visitor Profile** *(product-specific)*: a category of the audience builder in Adobe Target that targets visitors who meet specific profile parameters.
* **Visitor profile parameters**: the parameters targeted by the Visitor Profile category; they are passed via the mbox (profile).
* **Visitor Profile options** *(product-specific)*: New Visitor, Returning Visitor, In Other Tests, Not In Other Tests, First Page of Session, Not First Page of Session and Category Affinity.
* **Custom profile parameters** and **`user.` parameters**: parameters that can also be targeted; the parameter to use is chosen to target the activity.
* **Visitor profile creation** *(product-specific)*: a visitor profile is created in the local edge memory for each mbox call with new `mboxPC`.

**Terminology:**

* Canonical name: Visitor Profile (category of the audience builder).
* Canonical name: Adobe Target — Acronym: AT — variants: Target.

**FAQ:**

* **What does the Visitor Profile category target?** It targets visitors who meet specific profile parameters, such as new or returning visitor, category affinity, and more.
* **Which options can be selected in the Visitor Profile category?** New Visitor, Returning Visitor, In Other Tests, Not In Other Tests, First Page of Session, Not First Page of Session and Category Affinity.
* **Can custom profile parameters be targeted?** Yes. Custom profile parameters and `user.` parameters can also be targeted.
* **When is the profile saved to the Target database?** After 30 minutes of inactivity, the profile is saved to the Target database and is accessible from other edges.
* **What happens when a site visitor logs in mid-session and gets a `3rdpartyId`?** All previously loaded profile attributes tied to the `3rdPartyId` are immediately available.

**Troubleshooting:**

* The desired custom profile parameter or `user.` parameter does not display: the parameter has not been fired by an mbox.

**Personas:**

* **marketer:** Can create an audience in Adobe Target with the Visitor Profile category of the audience builder to target visitors who meet specific profile parameters. Can select New Visitor, Returning Visitor, In Other Tests, Not In Other Tests, First Page of Session, Not First Page of Session or Category Affinity. Can also target custom profile parameters and `user.` parameters, and set up additional rules for the audience. The page states that if the desired parameter does not display, the parameter has not been fired by an mbox. Where: "Visitor Profile".

**Onboarding:**

* **Level:** Beginner, Intermediate
* **First minimal step:** In the Target interface, select Audiences, then Create Audience, name the audience and drag Visitor Profile into the audience builder pane.

+++

<!-- ai-section-version: 1 | source-hash: ff2a8323 -->
