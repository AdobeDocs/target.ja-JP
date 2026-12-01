---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** This page lists the Coworker skills available under the Target plugin for Adobe Target, which let practitioners use natural language to explore, create and configure, analyze, and troubleshoot their testing and personalization programs.

**Intents:**

* Identify which Coworker skill to use for exploring activities, audiences, and offers.
* Identify which skill creates and configures activities, offers, and audiences.
* Identify which skill analyzes performance, plans A/B/n sample size, duration, and detectable lift, or recommends what to test next.
* Identify which skill audits a Target program or diagnoses Recommendations delivery, configuration, catalog, and feed issues.
* Compare the capabilities of Target MCP and Coworker.

**Glossary:**

* **Coworker skills:** capabilities that let Adobe Target practitioners use natural language to explore their testing and personalization programs, create and configure activities, analyze results, and resolve delivery issues. *(product-specific)*
* **Coworker Chat:** where you describe what you want to do. *(product-specific)*
* **Target plugin:** the plugin under which the Coworker skills for Adobe Target are available. *(product-specific)*
* **Target Browse:** provides read-only discovery, inspection, and counting of Target entities, including activities, audiences, offers, and related configuration. *(product-specific)*
* **Target Activity Verdict:** determines whether an activity is ready to ship, should wait for more data, should stop, or needs a fix, using significance calculations and configuration checks. *(product-specific)*
* **Target Design:** creates and configures activities and offers, generates QA URLs, and authors or optimizes offer content. *(product-specific)*
* **Target VEC:** creates and edits Visual Experience Composer activities and their page-delivery audiences. *(product-specific)*
* **Target Setup:** guides complete A/B, Experience Targeting, or Visual Experience Composer activity creation, including prerequisites, scheduling, QA, and activation. *(product-specific)*
* **Target Intelligence:** audits Target programs for risks, collisions, misconfigurations, hygiene issues, and quick wins. *(product-specific)*
* **Target Strategist:** analyzes historical Target data for winning patterns and recommends future tests. *(product-specific)*
* **Target Test Calculator:** plans A/B/n sample size, duration, and detectable lift for conversion and revenue metrics, with Bonferroni correction for multiple comparisons. *(product-specific)*
* **Target Portfolio Report:** provides read-only, program-wide performance rollups and activity trend and momentum analysis. *(product-specific)*
* **Target Audience Composer:** creates or edits Target-native audiences from natural-language descriptions or explicit rules. *(product-specific)*
* **Target Recommendations:** manages and works with Target Recommendations activities and configurations. *(product-specific)*
* **Target Recommendations Diagnose:** diagnoses Recommendations delivery, configuration, catalog, and feed issues. *(product-specific)*

**Terminology:**

* Canonical name: Coworker skills for Adobe Target
* Do not confuse: "Target MCP" ≠ "Coworker". Target MCP documents the individual tools exposed by the direct MCP server, including their supported activity types, parameters, permissions, and read or write scope. Coworker provides a separate natural-language orchestration layer that can combine capabilities and apply additional workflows.

**FAQ:**

* **Which Coworker skills are available under the Target plugin?** Target Browse, Target Activity Verdict, Target Design, Target VEC, Target Setup, Target Intelligence, Target Strategist, Target Test Calculator, Target Portfolio Report, Target Audience Composer, Target Recommendations, and Target Recommendations Diagnose.
* **Which skills are described as read-only?** The page describes as read-only Target Browse, which provides read-only discovery, inspection, and counting of Target entities, and Target Portfolio Report, which provides program-wide performance rollups and activity trend and momentum analysis.
* **Can Coworker use an AEM Content Fragment in a Target activity?** Yes, Coworker can, while Target MCP cannot.
* **Can Coworker or Target MCP create an Automated Personalization activity?** No, neither can.
* **Can Coworker recommend what is working and what to test next?** Yes. For Target MCP, the answer in the comparison table is "No or generic advice".
* **What should I do after describing what I want to do in Coworker Chat?** Review the returned recommendations, configuration, or analysis before taking action.

**Examples:**

* Target Browse example prompts: "List my active activities.", "How many activities are currently running?", "Show me the audiences and offers used by this activity."
* Target Activity Verdict example prompts: "Should I ship this test?", "Is this activity ready to stop?"
* Target Test Calculator example prompt: "How long should I run this A/B test to detect a 5% lift?"
* Target Recommendations Diagnose example prompt: "Diagnose the feed and catalog configuration for this Recommendations activity."

**Related pages:**

* For the individual tools exposed by the direct MCP server, including their supported activity types, parameters, permissions, and read or write scope: Target MCP (c-integrating-target-with-mac/mcp/target-mcp-tools-reference.md)

**Personas:**

* **marketer:** Can use the skills under the Target plugin to create and configure activities and offers, generate QA URLs, and create and edit Visual Experience Composer activities. Can also create or edit Target-native audiences from natural-language descriptions or explicit rules. Where: "Target plugin".

**Onboarding:**

* **Level:** Beginner, Intermediate
* **First minimal step:** Describe what you want to do in Coworker Chat, then review the returned recommendations, configuration, or analysis before taking action.
* **Next:** See the individual tools exposed by the direct MCP server: Target MCP (c-integrating-target-with-mac/mcp/target-mcp-tools-reference.md)

+++

<!-- ai-section-version: 1 | source-hash: 6770b9e9 -->
