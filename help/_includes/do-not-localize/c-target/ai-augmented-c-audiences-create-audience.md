---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** This page explains how audience rules work in Adobe Target and how to create an audience, or copy an existing one, and save it to the Audiences library for reuse in activities.

**Intents:**

* Understand how audience rules and parameters determine who is included in or excluded from a Target activity.
* Combine rules and parameters with the boolean operators AND and OR.
* Create a new audience from the Audiences list.
* Copy an existing audience with Duplicate and edit the copy to create a similar audience.
* Type a unique, descriptive audience name that follows the naming rules.
* Save an audience to the Audiences library so that it can be reused in any activity.

**Glossary:**

* **Audience** *(product-specific)*: A customized audience saved to the Adobe Target Audiences library, which can be reused in any activity.
* **Audiences library** *(product-specific)*: The place where customized audiences are saved and reused in activities.
* **Audience rule:** A rule that determines who is included or excluded from a Target activity. An audience definition can include multiple rules, and each rule can include multiple parameters.
* **Boolean operators (AND, OR):** The operators used in complex audience definitions to combine rules and parameters. AND includes a visitor who meets all defined conditions; OR includes a visitor who meets any single defined condition.
* **Entrant:** A site visitor counted as a member of an activity because the audience definition includes them.
* **Attributes list:** The list on the left from which attributes are dragged and dropped to the audience builder pane.
* **Audience builder pane:** The pane to which attributes are dragged and dropped from the Attributes list.
* **Container:** A container created by selecting Add container or by dragging another attribute into the audience builder pane.
* **More Actions icon:** The icon used for an audience in the Audiences list to reach Duplicate.

**Guardrails:**

* Operators at the same rule level must match when both boolean operators are mixed. The user interface automatically applies the correct operator.
* Be careful to avoid creating rules that exclude all potential audience members. For example, it is not possible for someone to visit a page using Chrome and Firefox simultaneously.
* Audience names must follow these rules:
  * Names cannot start with `=  +  -  !  @`.
  * Names cannot contain any of the following character sequences: `;=  ;+  ;-  ;@  ,=  ,+  ,-  ,@  ["  "]  ['  ]'`.

**Terminology:**

* Canonical name: Adobe Target — variants: Target.
* Canonical name: Audiences library.

**FAQ:**

* **What is the difference between AND and OR in an audience?** With AND, the visitor must meet all defined conditions to be included as an entrant. With OR, the visitor must meet any single defined condition.
* **Can I mix AND and OR in the same audience?** Yes, both boolean operators can be mixed to create complex rules, but operators at the same rule level must match.
* **How do I create a similar audience from an existing one?** In the Audiences list, select the More Actions icon for the audience to copy, then select Duplicate. The copy can then be edited.
* **Which names are not allowed for an audience?** Names cannot start with `=  +  -  !  @` and cannot contain the character sequences listed in the naming rules table on the page.
* **Why does my new audience not appear in the list?** Newly created audiences appear in the list after a few seconds of processing delay. Search for the audience or refresh the list.
* **Where can I reuse an audience?** Audiences saved to the Audiences library can be reused in any activity.

**Troubleshooting:**

* The audience does not display immediately after you select Done: newly created audiences appear in the list after a few seconds of processing delay. Search for it or refresh the list.

**Examples:**

* An OS rule AND a browser rule: only visitors using both the defined OS and the defined browser are included in the activity.
* Multiple mobile rules connected by OR: visitors meeting any of the defined criteria are included in the activity.
* A rule that targets visitors who use either Chrome or Firefox on a Windows computer.
* An audience that targets visitors from Utah using the Macintosh operating system.

**Related pages:**

* To combine multiple audiences: combined (c-target/combining-multiple-audiences.md)
* For the parameters of each rule type: Categories for audiences (c-target/c-audiences/c-target-rules/target-rules.md)

**Personas:**

* **marketer:** Can create a new audience from the Audiences list, or copy an existing audience with More Actions and Duplicate and edit the copy. Can name the audience with a unique, descriptive name and an optional description, drag attributes from the Attributes list to the audience builder pane, define rule parameters, add containers with Add container, adjust the operator (AND or OR), and select Done to save the audience to the Audiences library for reuse in any activity. The page states that audience names cannot start with `=  +  -  !  @` and operators at the same rule level must match. Where: "Create an audience".

**Onboarding:**

* **Level:** Beginner, Intermediate
* **First minimal step:** Select Audiences in the top menu bar, then select Create Audience from the Audiences list.
* **Success check:** Newly created audiences appear in the Audiences list after a few seconds of processing delay. If the audience does not display immediately, search for it or refresh the list.
* **Next:** You want to combine multiple audiences: combined (c-target/combining-multiple-audiences.md); You want to know the parameters of each rule type: Categories for audiences (c-target/c-audiences/c-target-rules/target-rules.md)

+++

<!-- ai-section-version: 1 | source-hash: 9a47d8ed -->
