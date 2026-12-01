---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** This page explains how to define an audience in Adobe Target that dynamically compares the values of two different profile attributes, using operators such as greater than, less than, or equal to.

**Intents:**

* Define an audience that compares two profile attributes for the Audience library or for an activity-only audience.
* Compare the values of two different visitor profile attributes by using operators such as greater than, less than, or equal to.
* Choose the Attribute comparison type instead of the static value comparison type.
* Identify the visitor profile categories for which the dynamic comparison options are not available.

**Glossary:**

* **Visitor Profile** *(product-specific)*: the audience rule category in which a rule can be based on a visitor profile attribute's specific value or on a comparison of that attribute to another visitor profile attribute.
* **Attribute (comparison type)** *(product-specific)*: the option in the **Choose Comparison Type** drop-down list that compares a visitor profile attribute to another visitor profile attribute.
* **Static value (comparison type)** *(product-specific)*: the comparison type that lets you compare your visitor profile attribute to specific values.

**Guardrails:**

* The profile attribute comparison functionality is available for the Visitor Profile category only.
* For the default visitor profile categories (for example, New Visitor or Returning Visitor), you can choose only the static value option; the dynamic comparison options are not available.
* The dynamic comparison options are also not available for "First page of session," "Not in other tests," "Not first page of session," and "Category Affinity."

**Terminology:**

* Canonical name: Adobe Target — variants: Target
* Canonical name: profile attribute comparison audience

**FAQ:**

* **Which categories support comparing two profile attributes?** The functionality is available for the Visitor Profile category only.
* **Can I use the dynamic comparison options with New Visitor or Returning Visitor?** No. For the default visitor profile categories, you can choose only the static value option.
* **Where can I use an audience that compares two profile attributes?** You can define it for your Audience library or in an activity-only audience.
* **What does the static value comparison type do?** It lets you compare your visitor profile attribute to specific values.
* **Which comparison type do I choose to compare two profile attributes?** From the **Choose Comparison Type** drop-down list, choose **Attribute**.

**Examples:**

* Furniture company with two uploaded customer propensity scores in Target (likelihood to buy dining room furniture in the next 90 days, and likelihood to buy living room furniture in the next 90 days): an audience can be defined as the propensity to buy dining room furniture is greater than the propensity to buy living room furniture. Target then dynamically compares the two propensity scores for a specific visitor to determine if that visitor qualifies for the audience.

**Related pages:**

* Defining the audience for your library: Audience library (c-target/c-audiences/audiences.md)
* Defining the audience for a single activity: activity-only audience (c-target/creating-activity-only-audience.md)
* Functionality limited to this category: Visitor Profile (c-target/c-audiences/c-target-rules/visitor-profile.md)

**Personas:**

* **marketer:** Can create a profile attribute comparison audience by selecting Audiences > Create Audience, naming the audience and dragging Visitor Profile into the audience builder pane. Can then choose an attribute and an Evaluator, choose Attribute from the Choose Comparison Type drop-down list, choose the additional attribute and select Done. The page states that the dynamic comparison options are not available for the default visitor profile categories, which allow only the static value option. Where: "Create a profile attribute comparison audience".

**Onboarding:**

* **Level:** Intermediate
* **First minimal step:** Select Audiences > Create Audience.

+++

<!-- ai-section-version: 1 | source-hash: a977860e -->
