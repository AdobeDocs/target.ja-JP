---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** The page lists the tasks that the Adobe Target MCP server handles from natural-language prompts, with example prompts and the tool that the AI assistant uses for each walkthrough.

**Intents:**

* Identify which tasks the Adobe Target MCP server performs from natural-language prompts, from quick lookups to multi-step analysis and reporting.
* Find an example prompt for a goal such as an experiment status audit, a performance review, a revenue analysis, A4T reporting, activity insights, or a change audit.
* Find an example prompt to create an A/B test, an offer, an audience, or an Experience Targeting activity.
* Find an example prompt to schedule, activate, pause, or change the traffic split of an activity, or to add a variant.
* Identify which tool the AI assistant uses for a walkthrough task, for example `create_ab_activity` or `preview_activity`.
* Understand the risks and responsibilities that apply to MCP integrations with Adobe products.

**Glossary:**

* **Adobe Target MCP server** *(product-specific)*: The server that handles tasks expressed as natural-language prompts, from quick lookups to multi-step analysis and reporting.
* **Model Context Protocol (MCP):** An emerging open-source standard that may present security or reliability risks.
* **AI assistant:** The assistant that uses a tool of the MCP server to complete the task described in a prompt.
* **Tool** *(product-specific)*: What the AI assistant uses to complete a task described in a prompt, for example `create_target_offer`.
* **Use case walkthrough:** A prompt for a common task, with the tool that the AI assistant uses to complete it.

**Guardrails:**

* The Adobe Target MCP server is available to all customers in **Public Beta**.
* The server is currently supported in **Claude Web**, **Claude Desktop**, **Claude Code**, **Cursor**, and **ChatGPT**.
* Adobe MCP server integrations and related documentation are provided "as is," without warranties of any kind.
* Connecting MCP clients or servers to Adobe products is a customer-elected configuration, and customers are responsible for evaluating the security and suitability of any MCP integration.
* Adobe is not responsible for issues arising from misconfiguration, misuse of the MCP, vulnerabilities in third-party implementations, or unintended actions performed through MCP-enabled workflows.

**Terminology:**

* Canonical name: Adobe Target MCP server — Acronym: MCP (Model Context Protocol) — variants: "MCP server".
* Synonyms: "XT activity" = "Experience Targeting activity".

**FAQ:**

* **Which tasks does the Adobe Target MCP server handle?** It handles tasks expressed as natural-language prompts, from quick lookups to multi-step analysis and reporting.
* **Which clients support the Adobe Target MCP server?** Claude Web, Claude Desktop, Claude Code, Cursor, and ChatGPT.
* **What is the availability of the Adobe Target MCP server?** It is available to all customers in Public Beta.
* **Which tool creates an A/B test?** The AI assistant uses the `create_ab_activity` tool, which returns the ID of the new activity and a confirmation of the created experiences.
* **Which tool retrieves the performance of an activity?** The AI assistant uses `get_ab_performance_report` or `get_xt_performance_report`, depending on the activity type.
* **Which tool generates QA preview links?** The AI assistant uses the `preview_activity` tool to generate clickable URLs that bypass audience targeting, so each experience can be viewed directly in the browser.

**Examples:**

* Experiment status audit: "What A/B tests are currently active on the homepage? Show me status, traffic allocation, and how long each has been running."
* Revenue analysis: "Get the orders and revenue report for activity AT4821 and summarize which experience is driving the most revenue per visitor."
* Create an A/B test: "Create an A/B test called 'Homepage Hero Image Test' with two experiences: 'Control' and 'Variant' targeting the homepage-hero mbox."
* Create an offer: "Create an HTML offer called 'Summer Sale Banner' with a promotional banner that says '20% off all summer items'." The AI assistant uses the `create_target_offer` tool.
* Build an audience: "Create an audience called 'Mobile Visitors from California' that targets users on mobile devices located in California." The AI assistant uses the `create_target_audience` tool.
* Create an Experience Targeting activity: "Create an Experience Targeting activity called 'Geo Personalization' that shows different hero banners to visitors from different regions." The AI assistant uses `create_xt_activity`.
* Schedule an activity: "Update the schedule for activity 12345 to start on May 1st and end on May 31st." The AI assistant uses the `update_activity_schedule` tool.

**Best practices:**

* Adobe encourages testing integrations in a sandbox environment prior to productive use.
* Adobe encourages carefully reviewing and validating all MCP-initiated actions and responses before confirming or relying on them.

**Related pages:**

* Related resource: Overview (c-integrating-target-with-mac/mcp/target-mcp.md)
* Related resource: Get started (c-integrating-target-with-mac/mcp/target-mcp-get-started.md)
* Related resource: MCP server tools reference (c-integrating-target-with-mac/mcp/target-mcp-tools-reference.md)

**Personas:**

* **marketer:** Can use natural-language prompts with the Adobe Target MCP server to create an A/B test, an offer, an audience or an Experience Targeting activity. Can also schedule, activate or pause an activity, update the traffic split and add a variant. The page states that Adobe encourages testing integrations in a sandbox environment prior to productive use. Where: "Use cases".
* **developer:** Can identify the tools that the AI assistant uses: `create_ab_activity`, `get_ab_performance_report`, `get_xt_performance_report`, `create_target_offer`, `create_target_audience`, `preview_activity`, `create_xt_activity` and `update_activity_schedule`. The page states that the `create_ab_activity` tool returns the ID of the new activity. Where: "Use case walkthroughs".

**Onboarding:**

* **Level:** Beginner, Intermediate
* **First minimal step:** Select one of the example prompts in the Use cases table, for example the prompt to create an A/B test called 'Homepage Hero Image Test', and give it to the AI assistant.

+++

<!-- ai-section-version: 1 | source-hash: 07686b5f -->
