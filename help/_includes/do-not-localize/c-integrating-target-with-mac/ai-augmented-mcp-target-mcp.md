---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** The Adobe Target MCP server lets you inspect, analyze, and manage A/B tests and personalization activities directly from your AI assistant, without navigating the UI or writing API calls.

**Intents:**

* Inspect and audit experiments, and explore activities: get status, performance, change history, and QA preview links for any activity; list, inspect, and analyze A/B and XT activities.
* Analyze results: retrieve performance, revenue, and A4T reports for A/B, XT, AP, and Auto-Target activities.
* Create and update activities: create new A/B and Experience Targeting activities, update configurations, manage traffic splits, add or remove variants, and control activity state (activate, pause, deactivate).
* Explore and manage audiences and offers: list, inspect, create, and update audiences, HTML offers, and JSON offers.
* Manage Recommendations: list, inspect, create, and update criteria, collections, designs, promotions, and exclusions, and search the product catalog.
* Audit implementation: review at.js settings, response tokens, and per-entity revision history.

**Glossary:**

* **Model Context Protocol (MCP):** an open standard that lets applications expose back-end tools to large language models (LLMs) in a uniform way.
* **Adobe Target MCP server** *(product-specific)*: the MCP server that Adobe Target provides to surface experimentation and personalization operations. It provides both read and write access to activities, audiences, offers, and implementation configuration, and it exposes 62 tools across 11 categories (from activity creation and reporting to audience management, QA previews, and Recommendations configuration). Adobe Target acts as the decisioning and execution layer while the AI assistant handles reasoning and explanation.

**Guardrails:**

* MCP is an emerging open-source standard and may present security or reliability risks.
* Adobe MCP server integrations and related documentation are provided "as is," without warranties of any kind.
* Connecting MCP clients or servers to Adobe products is a customer-elected configuration, and customers are responsible for evaluating the security and suitability of any MCP integration.
* Adobe is not responsible for issues arising from misconfiguration, misuse of the MCP, vulnerabilities in third-party implementations, or unintended actions performed through MCP-enabled workflows.
* Write tools include safety annotations and confirmation gates so that no state-changing action is executed without explicit user confirmation.

**Prerequisites and permissions:**

* **Observer** role or higher in Adobe Target: grants access to all read-only tools.
* **Editor** role or higher in Adobe Target: required for write tools (create, update).
* **Approver** role in Adobe Target: required for state-change tools (activate, deactivate).
* **Target Premium** entitlement: required for the Recommendations tools, which are not available on non-Premium accounts.

**Applicability:**

* **Applies:** the Adobe Target MCP server is currently supported in the MCP clients Claude Web, Claude Desktop, Claude Code, Cursor, and ChatGPT.

**Terminology:**

* Canonical name: Model Context Protocol — Acronym: MCP
* Canonical name: large language models — Acronym: LLMs
* Canonical name: Adobe Target — variants: Target

**FAQ:**

* **What Adobe Target objects can I access via MCP?** You can access and manage activities (A/B, XT, AP), audiences, offers, properties, mboxes, response tokens, at.js configuration, A4T reports, entity revision history, and Recommendations configuration (criteria, collections, designs, promotions, exclusions, and catalog search). The MCP server exposes 62 tools covering both read and write operations. Recommendations tools require a Target Premium entitlement and are not available on non-Premium accounts.
* **Do I need developer access to use the MCP server?** No. The MCP server is designed for both marketing and technical personas. Marketers can interact with it using natural language prompts in any supported MCP client, while developers can use it in tools like Claude Code or Cursor.
* **Is my Adobe Target data sent to the MCP client provider?** When you submit a prompt, the MCP client may send relevant context (including Adobe Target data returned by the MCP server) to its model for processing. Review the privacy and data-handling policies of your MCP client provider before connecting to production data. Adobe data handling is governed by the Adobe Privacy Policy and Data Protection Terms.
* **Can write operations cause unintended changes to live activities?** Write tools include safety annotations and confirmation gates so that no state-changing action is executed without explicit user confirmation. Adobe recommends testing integrations in a sandbox environment before using write tools in production, and carefully reviewing all MCP-initiated actions before confirming them.
* **What permissions do I need in Adobe Target?** Observer role or higher grants access to all read-only tools. Editor role or higher is required for write tools (create, update). Approver role is required for state-change tools (activate, deactivate). Contact your Adobe Target administrator if you are unsure about your current access level.
* **Can I use the MCP server across multiple Target organizations or properties?** The MCP server scopes operations to the organization associated with your authenticated Adobe IMS credentials. If you have access to multiple properties within that organization, you can query by property using the `list_target_properties` tool and filter subsequent requests accordingly.

**Best practices:**

* Sandbox testing: Adobe encourages testing integrations in a sandbox environment prior to productive use, to reduce risk. Adobe recommends testing integrations in a sandbox environment before using write tools in production.
* Review of MCP-initiated actions: Adobe encourages carefully reviewing and validating all MCP-initiated actions and responses before confirming or relying on them, to reduce risk. Adobe recommends carefully reviewing all MCP-initiated actions before confirming them.

**Related pages:**

* For the complete parameter reference: MCP server tools reference (c-integrating-target-with-mac/mcp/target-mcp-tools-reference.md)
* To explore what you can do with the Adobe Target MCP server, including step-by-step prompt walkthroughs: Use cases and walkthroughs (c-integrating-target-with-mac/mcp/target-mcp-use-cases.md)
* To connect the Adobe Target MCP server to your AI assistant, including prerequisites, client-specific configuration, and troubleshooting: Get started (c-integrating-target-with-mac/mcp/target-mcp-get-started.md)

**Personas:**

* **marketer:** Can create A/B and Experience Targeting activities, update activity configurations, manage traffic splits, add or remove variants, and activate, pause, or deactivate activities. Can also retrieve performance, revenue, and A4T reports for A/B, XT, AP, and Auto-Target activities, and manage audiences, HTML offers, JSON offers, and Recommendations. The page states that managing Recommendations requires a Target Premium entitlement. Where: "Key capabilities".
* **developer:** Can use the MCP server, which exposes 62 tools covering both read and write operations, in tools like Claude Code or Cursor. Can also access properties, mboxes, response tokens, at.js configuration, and entity revision history, and query by property with the `list_target_properties` tool. The page states that the MCP server scopes operations to the organization associated with the authenticated Adobe IMS credentials. Where: "Frequently asked questions".

**Onboarding:**

* **Level:** Beginner, Intermediate
* **First minimal step:** Connect the Adobe Target MCP server to your AI assistant in Claude Web, Claude Desktop, Claude Code, Cursor, or ChatGPT.
* **Success check:** You can get the status, performance, change history, and QA preview links for any activity directly from your AI assistant.
* **Next:** To connect the Adobe Target MCP server to your AI assistant, including prerequisites, client-specific configuration, and troubleshooting: Get started (c-integrating-target-with-mac/mcp/target-mcp-get-started.md); To explore what you can do with the Adobe Target MCP server, including step-by-step prompt walkthroughs: Use cases and walkthroughs (c-integrating-target-with-mac/mcp/target-mcp-use-cases.md)

+++

<!-- ai-section-version: 1 | source-hash: d8a59c9a -->
