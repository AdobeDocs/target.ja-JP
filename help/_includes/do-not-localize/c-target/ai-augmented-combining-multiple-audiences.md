---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** Combine multiple audiences (including Adobe Experience Cloud, Adobe Experience Platform, and Target audiences) on the fly to create ad hoc audiences, with optional exclusion rules, while creating or editing an activity.

**Intents:**
* Combine multiple audiences on the fly to create an ad hoc audience.
* Create a combined audience while creating an activity.
* Create a combined audience for use in metric targeting.
* Create a combined audience for use in reporting.
* Create a combined audience while editing an activity.
* Add an exclusion rule or exclude an audience from a rule.

**Glossary:**
* **Ad hoc audience:** an audience created by combining multiple audiences on the fly, instead of creating a third audience and storing it in the Audiences library.
* **Audience building block:** an existing audience that is used to build a combined audience; it can be added within an existing section as a level 2 building block.
* **Exclusion rule:** a rule added with Exclude in a combined audience; an audience is dragged into it to exclude it.

**Guardrails:**
* You can combine up to 20 audiences using AND and OR operators.
* The operator (AND or OR) must remain the same as you combine audiences. You cannot mix and match operators.

**Terminology:**
* Canonical name: Combine multiple audiences
* Variants: combined audience, ad hoc audience, ad hoc combined audience

**FAQ:**
* **How many audiences can I combine?** You can combine up to 20 audiences using AND and OR operators.
* **Can I mix the AND and OR operators when I combine audiences?** No. The operator (AND or OR) must remain the same as you combine audiences. You cannot mix and match operators.
* **Can I combine Adobe Experience Platform audiences with other audiences?** Yes. The Adobe Experience Platform source is available to all Target customers using the Adobe Experience Platform Web SDK. Audiences available from Adobe Experience Platform can be used as is or combined with existing audiences.
* **Where can I create a combined audience?** You can create an ad hoc combined audience while creating an activity, on the Goals & Settings page of an activity for metric targeting or for reporting, and while editing an existing activity.
* **How can I exclude an audience?** To add an exclusion to a rule, click Exclude and drag and drop an audience. To exclude an audience from a rule, click Exclusion > Exclude this Audience.
* **Do I have to create a third audience and store it in the Audiences library to combine audiences?** Not necessarily. Instead of creating a third audience and storing it in the Audiences library, you can combine audiences during activity creation or while editing an existing activity.

**Examples:**
* Combine a "New Visitors" audience and a "Chrome Users" audience to target new visitors using Chrome browsers for a specific activity.
* Target all loyalty customers by combining a specific Audience Manager audience for loyalty status with a Target audience made up of people who signed up for the loyalty program during the current session.
* Add the "Safari Browser" audience into the "Firefox Browser" box as a level 2 building block, then change the operator from "And" to "OR" to create a combined audience for new visitors using either Firefox or Safari.
* Exclude an audience from a rule to create a combined audience that includes all new visitors to a site, excluding those using Firefox.

**Best practices:**
* Be careful to avoid creating rules that exclude all potential audience members. For example, it is not possible for someone to visit a page using Firefox and Safari simultaneously.

**Related pages:**
* Audiences available from Adobe Experience Platform: Use audiences from Adobe Experience Platform (c-target/c-audiences/audiences.md)
* Creating or editing an activity: activity (c-activities/activities.md)

**Personas:**

* **marketer:** Can combine up to 20 audiences using AND and OR operators. Can create an ad hoc combined audience while creating an activity, on the Goals & Settings page for metric targeting or for reporting, and while editing an existing activity. Can add an exclusion to a rule with Exclude, or exclude an audience from a rule with Exclusion > Exclude this Audience. The page states that the operator (AND or OR) must remain the same as audiences are combined. Where: "FAQ".

**Onboarding:**

* **Level:** Intermediate
* **First minimal step:** On the Targeting page of the activity you are creating, select the three vertical ellipses, then select Replace Audience.

+++

<!-- ai-section-version: 1 | source-hash: bc9048f7 -->
