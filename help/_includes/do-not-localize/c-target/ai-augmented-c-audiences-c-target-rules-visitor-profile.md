---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** This page explains how to create audiences in Adobe Target that target visitors who meet specific profile parameters, by using Visitor Profile in the audience builder.

**Intents:**

* Create an audience in Target to target visitors who meet specific profile parameters.
* Add Visitor Profile to the audience builder pane and select one of its options.
* Target new visitors, returning visitors, or all users.
* Target custom profile parameters and `user.` parameters.
* Understand when a visitor profile is saved to the Target database.

**Glossary:**

* **Visitor Profile (audience builder item)** *(product-specific)*: the item that you drag and drop into the audience builder pane to target visitors who meet specific profile parameters.
* **Visitor profile (profile created per mbox call)** *(product-specific)*: a profile created in the local edge memory for each mbox call with new `mboxPC`. After 30 minutes of inactivity, the profile is saved to the Target database and is accessible from other edges.

**Terminology:**

* Canonical name: Visitor Profile

**FAQ:**

* **How are visitor profile parameters passed?** Visitor profile parameters are passed via the mbox (profile).
* **Which options can I select for Visitor Profile?** New Visitor, Returning Visitor, In Other Tests, Not In Other Tests, First Page of Session, Not First Page of Session, and Category Affinity.
* **When is a visitor profile saved to the Target database?** After 30 minutes of inactivity, the profile is saved to the Target database and is accessible from other edges.
* **What happens when a site visitor logs in mid-session and gets a `3rdpartyId`?** All previously loaded profile attributes tied to the `3rdPartyId` are immediately available.
* **Can I target custom profile parameters?** Yes, you can target custom profile parameters and `user.` parameters.

**Troubleshooting:**

* **The desired custom profile parameter or `user.` parameter does not display.** The parameter has not been fired by an mbox.

**Personas:**

* **marketer:** Can create an audience in Target by selecting Audiences > Create Audience, naming it, adding an optional description, and dragging Visitor Profile into the audience builder pane. Can select one of New Visitor, Returning Visitor, In Other Tests, Not In Other Tests, First Page of Session, Not First Page of Session or Category Affinity, and can target custom profile parameters and `user.` parameters. The page states that if the desired parameter does not display, the parameter has not been fired by an mbox. Where: "Visitor Profile".

**Onboarding:**

* **Level:** Beginner, Intermediate
* **First minimal step:** In the Target interface, select Audiences > Create Audience.

+++

<!-- ai-section-version: 1 | source-hash: 9bd18029 -->
