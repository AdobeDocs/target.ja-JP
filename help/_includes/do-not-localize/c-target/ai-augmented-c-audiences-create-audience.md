---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** This page explains how to create customized audiences, defined by rules combined with the boolean operators AND and OR, and save them to the Adobe Target Audiences library for use in activities.

**Intents:**

* Create an audience and save it to the Adobe Target Audiences library for use in activities.
* Copy an existing audience with Duplicate, then edit it to create a similar audience.
* Combine rules or parameters with the boolean operators AND and OR to control which site visitors are counted as activity entrants.
* Add attributes to the audience builder pane and define their rule parameters.
* Add another container with Add container.

**Glossary:**

* Audience *(product-specific)*: defined by rules that determine who is included or excluded from a Target activity. An audience definition can include multiple rules and each rule can include multiple parameters.
* Audiences library *(product-specific)*: where customized audiences are saved for use in activities.
* Activity entrants: the site visitors counted as included in a Target activity.
* AND: when rules or parameters are combined with AND, any potential audience member must meet all defined conditions to be included as an entrant.
* OR: when rules or parameters are combined with OR, any potential audience member need only meet any single defined condition to be included as an entrant.

**Guardrails:**

* Operators at the same rule level must match when both boolean operators are mixed in a complex rule. The user interface automatically applies the correct operator.
* Audience names cannot start with the following characters: `=  +  -  !  @`
* Audience names cannot contain any of the following character sequences: `;=  ;+  ;-  ;@  ,=  ,+  ,-  ,@  ["  "]  ['  ]'`

**FAQ:**

* How do I copy an existing audience? From the Audiences list, click the More Actions icon for the audience that you want to copy, then click Duplicate. You can then edit the audience to create a similar audience.
* What happens when I combine rules or parameters with AND? Any potential audience member must meet all defined conditions to be included as an entrant.
* What happens when I combine rules or parameters with OR? Any potential audience member need only meet any single defined condition to be included as an entrant.
* Can I mix AND and OR in the same audience? Yes, you can mix both boolean operators to create complex rules; however, operators at the same rule level must match.
* How do I add another container to an audience? Click Add container or drag another attribute into the Audience Builder pane, then adjust the operator (AND or OR) using the drop-down list.
* Why does a newly created audience not appear in the list? Newly created audiences appear in the list after a few seconds of processing delay.

**Troubleshooting:**

* The audience does not display immediately in the list: newly created audiences appear in the list after a few seconds of processing delay. Try searching for the audience or refresh the list.

**Examples:**

* Combining operators: a rule that targets visitors who use either Chrome or Firefox on a Windows computer, shown as an example of mixing the boolean operators AND and OR.
* AND: if you define an OS rule AND a browser rule, only visitors using both the defined OS and the defined browser are included in the activity.
* OR: if you define multiple mobile rules connected by OR, visitors meeting any of the defined criteria are included in the activity.
* Rule parameters: an audience that targets visitors from Utah using the Macintosh operating system.

**Best practices:**

* Be careful to avoid creating rules that exclude all potential audience members. For example, it is not possible for someone to visit a page using Chrome and Firefox simultaneously.

**Related pages:**

* Configuring each type of audience rule, because each rule type has its own parameters: Categories for Audiences (c-target/c-audiences/c-target-rules/target-rules.md)

**Personas:**

* **marketer:** Can create an audience by selecting Create Audience in the Audiences list, or copy an existing audience with the More Actions icon and Duplicate, then edit it. Can enter a unique, descriptive audience name and an optional description, drag attributes from the Attributes list to the audience builder pane, and define the rule parameters. Can select Add container to add another container, adjust the operator (AND or OR) with the drop-down list, and select Done. The page states that audience names cannot start with the characters = + - ! @. Where: "Create an audience".

**Onboarding:**

* **Level:** Beginner, Intermediate
* **First minimal step:** Select Audiences in the top menu bar, then select Create Audience in the Audiences list.
* **Success check:** Newly created audiences appear in the list after a few seconds of processing delay.
* **Next:** Configure each type of audience rule and its parameters: Categories for Audiences (c-target/c-audiences/c-target-rules/target-rules.md)

+++

<!-- ai-section-version: 1 | source-hash: 17dfd3ed -->
