---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** This page lists the Coworker skills available under the Target plugin, which let Adobe Target practitioners use natural language to explore activities and audiences, create and configure activities, analyze results, compose audiences, and manage and diagnose Recommendations, and it compares Target MCP with Coworker.

**Intents:**

* Find the Coworker skill that matches a task, such as browsing Target entities, creating a test, or diagnosing Recommendations delivery.
* Understand what each skill of the Target plugin does and which example prompts to use.
* Compare the capabilities of Target MCP and Coworker.
* Decide whether to review the Target MCP tool reference or the Coworker documentation for a given need.
* Plan a test with the Calculate Target Test Size skill, or decide whether to ship, wait, stop, or fix an activity with the Target Activity Verdict skill.

**Glossary:**

* **Coworker skill** *(product-specific)*: A capability that lets Adobe Target practitioners use natural language to explore their testing and personalization programs, create and configure activities, analyze results, and resolve delivery issues.
* **Coworker Chat** *(product-specific)*: The place where the user describes the task, then reviews the returned recommendations, configuration, or analysis before taking action.
* **Target plugin** *(product-specific)*: The plugin under which the Target skills of the page are available.
* **Target MCP** *(product-specific)*: The direct MCP server; its individual tools are documented separately, including their supported activity types, parameters, permissions, and read or write scope.
* **Coworker** *(product-specific)*: A separate natural-language orchestration layer that can combine capabilities and apply additional workflows.
* **Browse Target Entities**: Read-only discovery, inspection, and counting of Target entities, including activities, audiences, offers, and related configuration.
* **Target Activity Verdict**: Determines whether an activity is ready to ship, should wait for more data, should stop, or needs a fix, using significance calculations and configuration checks.
* **Manage Target Entities**: Creates and configures activities and offers, generates QA URLs, and authors or optimizes offer content.
* **Target Visual Experience Composer**: Creates and edits Visual Experience Composer activities and their page-delivery audiences.
* **Set Up Target Activity**: Guides complete A/B, Experience Targeting, or Visual Experience Composer activity creation, including prerequisites, scheduling, QA, and activation.
* **Target Intelligence**: Audits Target programs for risks, collisions, misconfigurations, hygiene issues, and quick wins.
* **Target Strategy**: Analyzes historical Target data for winning patterns and recommends future tests.
* **Calculate Target Test Size**: Plans A/B/n sample size, duration, and detectable lift for conversion and revenue metrics, with Bonferroni correction for multiple comparisons.
* **Target Portfolio Report**: Read-only, program-wide performance rollups and activity trend and momentum analysis.
* **Compose Target Audience**: Creates or edits Target-native audiences from natural-language descriptions or explicit rules.
* **Manage Target Recommendations**: Manages and works with Target Recommendations activities and configurations.
* **Diagnose Target Recommendations**: Diagnoses Recommendations delivery, configuration, catalog, and feed issues.

**Terminology:**

* Canonical name: Adobe Target — variants: Target
* Canonical name: Visual Experience Composer — Acronym: VEC
* Canonical name: Adobe Experience Manager — Acronym: AEM
* Canonical name: Target MCP — variants: direct MCP server
* Do not confuse: "Target MCP" ≠ "Coworker" (the page documents them separately and states that they provide different capabilities)
* Do not confuse: "Browse Target Entities" (read-only) ≠ "Manage Target Entities" (creates and configures)

**FAQ:**

* **What are Coworker skills for Adobe Target?** They help Adobe Target practitioners use natural language to explore their testing and personalization programs, create and configure activities, analyze results, and resolve delivery issues.
* **How do I use a skill?** In Coworker Chat, describe the task, then review the returned recommendations, configuration, or analysis before taking action.
* **Which skill creates and edits Visual Experience Composer activities?** Target Visual Experience Composer creates and edits Visual Experience Composer activities and their page-delivery audiences.
* **Which skill diagnoses Recommendations that do not appear?** Diagnose Target Recommendations diagnoses Recommendations delivery, configuration, catalog, and feed issues.
* **Can Target MCP or Coworker create an Automated Personalization activity?** According to the comparison table, neither can: the Target MCP and Coworker columns both say No.
* **Can Target MCP or Coworker use an AEM Content Fragment in a Target activity?** According to the comparison table, Target MCP says No and Coworker says Yes.

**Examples:**

* Browse Target Entities: "List my active activities."
* Target Activity Verdict: "Should I ship this test?"
* Manage Target Entities: "Create an A/B test for the homepage."
* Target Visual Experience Composer: "Create a VEC A/B test for the homepage."
* Target Strategy: "What should I test next based on past results?"
* Compose Target Audience: "Create an audience for returning mobile visitors."
* Diagnose Target Recommendations: "Why are my recommendations not appearing?"

**Related pages:**

* For the individual tools exposed by the direct MCP server, including their supported activity types, parameters, permissions, and read or write scope: Target MCP (c-integrating-target-with-mac/mcp/target-mcp-tools-reference.md)

**Personas:**

* **marketer:** Can describe a task in Coworker Chat, then review the returned recommendations, configuration, or analysis before taking action. Can use Target Activity Verdict to determine whether an activity is ready to ship, should wait for more data, should stop, or needs a fix. Can use Compose Target Audience to create or edit Target-native audiences, and Calculate Target Test Size for A/B/n sample size, duration, and detectable lift. Can use Target Strategy for winning patterns and recommended future tests. The page states that neither Target MCP nor Coworker can create an Automated Personalization activity. Where: "Target plugin".

**Onboarding:**

* **Level:** Beginner, Intermediate
* **First minimal step:** In Coworker Chat, describe the task you want a Target skill to perform.
* **Success check:** You can review the returned recommendations, configuration, or analysis before taking action.

+++

<!-- ai-section-version: 1 | source-hash: 0f562bd7 -->
