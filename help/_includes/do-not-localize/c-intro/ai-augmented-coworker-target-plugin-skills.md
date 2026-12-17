---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** This page lists the Coworker skills of the Adobe Target plugin, which browse Target resources, retrieve activity reports, and manage activities, audiences, offers, and Recommendations, including how Target Configure creates an activity from a live page.

**Intents:**

* Find the Target skill that matches a task, such as browsing activities, creating an activity, composing an audience, or diagnosing Recommendations.
* Find the example prompts to use for each skill.
* Understand how Target Configure identifies the elements of a live page and previews the changes before it creates an activity.

**Glossary:**

* **Target plugin** *(product-specific)*: The Adobe Target plugin, under which users browse Target resources, retrieve activity reports, and manage activities, audiences, offers, and Recommendations.
* **Coworker Chat** *(product-specific)*: The place where the user describes the task, then reviews the returned recommendations, configuration, or analysis before taking action.
* **Target Browse**: Looks up activities, audiences, offers, and reports in Adobe Target.
* **Target Analyze**: Provides performance, conversion, lift, confidence, and revenue reports for one Adobe Target activity.
* **Target Configure**: Creates or updates activities, offers, and audiences in Adobe Target, including Visual Experience Composer activities, and generates QA preview URLs. It can also create an activity from a description of a change on a live web page, without the user needing to know the page markup or write CSS selectors.
* **Compose Target Audience**: Creates and edits Adobe Target-native audiences from a natural-language description.
* **Browse Target Recommendations**: Browses and inspects Adobe Target Recommendations criteria, collections, designs, and catalog.
* **Manage Target Recommendations**: Creates and configures Adobe Target Recommendations criteria, designs, feeds, and activities.
* **Diagnose Target Recommendations**: Explains why Adobe Target recommendations are empty, stale, or not showing.

**Guardrails:**

* Coworker confirms every element and value with the user, and asks separate questions to resolve any ambiguity, before it creates an activity from a live page.
* Target Configure saves nothing in Target until the user approves the plan; the preview in the chat does not create an activity.
* Target Configure does not create an Automated Personalization activity.

**Terminology:**

* Canonical name: Adobe Target — variants: Target
* Canonical name: Visual Experience Composer — Acronym: VEC
* Do not confuse: "Target Browse" (looks up) ≠ "Target Configure" (creates and updates)

**FAQ:**

* **Which skill creates and edits Visual Experience Composer activities?** Target Configure creates or updates activities, offers, and audiences, including Visual Experience Composer activities and QA preview URLs.
* **How does Target Configure create an activity from a live page?** Coworker inspects the page, identifies the element and its selector, and builds the changes. It confirms every element and value with the user, and shows the original and modified experiences in the chat, with a rectangle around each change. It creates the activity in Target only after the user approves the plan.
* **What does Target Configure create after the go-ahead?** The activity, with its type selected by Coworker, and the audiences that the request needs, such as an audience based on the region. It provides review links and can open the activity in the Target UI.
* **Can Target Configure test several experiences?** Yes. Coworker proposes the experiences, keeps the control unchanged, and suggests how to split the traffic.
* **Which skill diagnoses Recommendations that do not appear?** Diagnose Target Recommendations explains why Adobe Target recommendations are empty, stale, or not showing.

**Examples:**

* Target Browse: "List my active activities."
* Target Analyze: "How is my activity performing?"
* Target Configure: "Create an A/B test for the homepage."
* Compose Target Audience: "Create an audience of returning visitors from California."
* Diagnose Target Recommendations: "Why are my recommendations empty?"

**Related pages:**

* For the overview of the plugins and the previous skills: Coworker skills for Adobe Target (c-intro/coworker-skills.md)

**Personas:**

* **marketer:** Can use Target Configure to create an activity from a live page, confirm every element and value, and review the preview before anything is saved, and Compose Target Audience to create or edit Target-native audiences. Where: "Target plugin".

**Onboarding:**

* **Level:** Beginner, Intermediate
* **First minimal step:** In Coworker Chat, describe the task you want a Target skill to perform.
* **Success check:** You can review the returned recommendations, configuration, or analysis before taking action.

+++

<!-- ai-section-version: 1 | source-hash: 00000000 -->
