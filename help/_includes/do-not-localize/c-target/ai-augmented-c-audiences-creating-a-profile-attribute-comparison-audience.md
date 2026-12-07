---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** This page explains how to define an Adobe Target audience that dynamically compares the values of two profile attributes using operators such as greater than, less than or equal to.

**Intents:**
* Define an audience that compares two visitor profile attributes, for the Audiences library or as an activity-only audience.
* Decide when a rule based on a visitor profile attribute should compare that attribute to another attribute instead of to a specific value.
* Create the audience by choosing Attribute as the comparison type.
* Identify the profile attributes and categories for which the dynamic comparison options are not available.

**Glossary:**
* **Profile attribute comparison audience** *(product-specific)*: an audience in which an operator such as greater than, less than or equal to dynamically compares the values of two different visitor profile attributes.
* **Visitor Profile** *(product-specific)*: the audience rule category used to build the comparison. A rule in this category can be based on a specific value of a visitor profile attribute or can compare that attribute to another visitor profile attribute.
* **Choose Comparison Type** *(product-specific)*: the drop-down list in which you choose Attribute for a dynamic comparison. The "static value" comparison type compares the visitor profile attribute to specific values.

**Guardrails:**
* The default visitor profile categories, for example New Visitor or Returning Visitor, support only the static value option. The dynamic comparison options are not available for default categories.
* The dynamic comparison options are also not available for "First page of session," "Not in other tests," "Not first page of session," and "Category Affinity."

**Applicability:**
* Applies to the Visitor Profile category only.
* Applies to audiences created for the Audiences library and to activity-only audiences.

**Terminology:**
* Canonical name: profile attribute comparison audience (page title: "Can I Compare Two Profile Attributes for Use in Audiences?").
* Acronym: AT = Adobe Target.
* Do not confuse: "static value" comparison type ≠ "Attribute" comparison type. The static value type compares the visitor profile attribute to specific values, while Attribute compares it to another visitor profile attribute.

**FAQ:**
* Can I compare two profile attributes in an audience? Yes. Define an audience in Adobe Target that uses operators such as greater than, less than or equal to to dynamically compare the values of two different profile attributes.
* How does Target determine whether a visitor qualifies? Target dynamically compares the values of the two attributes for a specific visitor to determine whether that visitor qualifies for the audience.

**Examples:**
* A furniture company has uploaded two customer propensity scores into Target: likelihood to buy dining room furniture in the next 90 days and likelihood to buy living room furniture in the next 90 days. An audience can be defined as the propensity to buy dining room furniture being greater than the propensity to buy living room furniture.

**Related pages:**
* Create the audience for the Audiences library: Audiences library (c-target/c-audiences/audiences.md)
* Create the audience as an activity-only audience: activity-only audience (c-target/creating-activity-only-audience.md)
* Learn about the category this functionality supports: Visitor Profile (c-target/c-audiences/c-target-rules/visitor-profile.md)

**Personas:**

* **marketer:** Can define an audience in Adobe Target that compares two profile attributes, either for the Audiences library or as an activity-only audience, using operators such as greater than, less than or equal to. Can create it by selecting Audiences > Create Audience, dragging Visitor Profile into the audience builder pane, choosing an attribute and an evaluator, selecting Attribute in the Choose Comparison Type list, and choosing the additional attribute. The page states that the dynamic comparison options are not available for default categories such as New Visitor or Returning Visitor, nor for "First page of session," "Not in other tests," "Not first page of session," and "Category Affinity." Where: "Create a profile attribute comparison audience".

**Onboarding:**

* **Level:** Intermediate
* **First minimal step:** Select Audiences > Create Audience, name the audience, and drag Visitor Profile into the audience builder pane.

+++

<!-- ai-section-version: 1 | source-hash: 9da2b6eb -->
