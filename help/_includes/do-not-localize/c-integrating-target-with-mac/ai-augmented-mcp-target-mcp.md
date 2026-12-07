---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** The Adobe Target MCP server gives an AI assistant direct access to A/B tests and personalization activities so that users can inspect, analyze, and manage them through plain-language workflows.

**Intents:**
* Understand what the Adobe Target MCP server is and how it connects Target to an AI assistant.
* Identify the tasks the MCP server supports: inspect and audit experiments, analyze results, explore activities, create and update activities, explore and manage audiences and offers, manage Recommendations, and audit the implementation.
* Find out which MCP clients are supported.
* Find out which Target roles are needed for read-only tools, write tools, and state-change tools.
* Understand how data is handled and how write operations are protected.
* Find the pages for the connection steps, example prompts, and the tools parameter reference.

**Glossary:**
* **Model Context Protocol (MCP):** an open standard that lets applications expose back-end tools to large language models (LLMs) in a uniform way. The page describes it as an emerging open-source standard.
* **Adobe Target MCP server:** the MCP server provided by Adobe Target that makes experimentation and personalization operations available inside any MCP-compatible application. Adobe Target acts as the decisioning and execution layer, and the AI assistant handles reasoning and explanation. *(product-specific)*
* **MCP client:** the chat-based application or developer tool that connects to the MCP server. The page lists Claude Web, Claude Desktop, Claude Code, Cursor, and ChatGPT as supported.
* **Tools:** the operations exposed by the MCP server. The server exposes 62 tools in 11 categories, covering read and write operations. *(product-specific)*
* **Write tools / state-change tools:** write tools create or update; state-change tools activate or deactivate.
* **Safety annotations and confirmation gates:** the safeguards of the write tools, so that no state-changing action runs without an explicit confirmation from the user. *(product-specific)*
* **`list_target_properties`:** the tool that lists the properties available to the authenticated credentials within the organization.

**Guardrails:**
* The MCP server limits operations to the organization associated with the authenticated Adobe IMS credentials.
* No state-changing action runs without an explicit confirmation from the user.
* The page states that MCP is an emerging open-source standard that may present security or reliability risks, and that Adobe MCP server integrations and related documentation are provided "as is," without warranties of any kind.
* Connecting MCP clients or servers to Adobe products is a customer-elected configuration, and customers are responsible for evaluating the security and suitability of any MCP integration.
* Adobe is not responsible for issues arising from misconfiguration, misuse of the MCP, vulnerabilities in third-party implementations, or unintended actions performed through MCP-enabled workflows.
* When a prompt is submitted, the MCP client may send relevant context, including Adobe Target data returned by the MCP server, to its model for processing.

**Prerequisites and permissions:**
* Observer role or higher: grants access to all read-only tools.
* Editor role or higher: required for write tools (create, update).
* Approver role: required for state-change tools (activate, deactivate).

**Applicability:**
* Applies: the MCP server is currently supported in Claude Web, Claude Desktop, Claude Code, Cursor, and ChatGPT.
* Applies: the Recommendations tools, for accounts with a Target Premium entitlement.

**Terminology:**
* Canonical name: Adobe Target MCP server — Acronym: MCP (Model Context Protocol).
* Acronym: LLM (large language model).
* Do not confuse: "Observer" role (read-only tools) ≠ "Editor" role (write tools) ≠ "Approver" role (state-change tools).
* Do not confuse: write tools (create, update) ≠ state-change tools (activate, deactivate).

**FAQ:**
* Which MCP clients are supported? Claude Web, Claude Desktop, Claude Code, Cursor, and ChatGPT. Support for additional MCP-compatible applications may be added in future releases.
* Which Adobe Target objects are available through MCP? Activities (A/B, XT, AP), audiences, offers, properties, mboxes, response tokens, the at.js configuration, A4T reports, the revision history of entities, and the Recommendations configuration (criteria, collections, designs, promotions, exclusions, and catalog search). The 62 tools cover read and write operations.
* Can the MCP server create or modify activities? Yes. It supports creating A/B and Experience Targeting activities, updating activity configurations, managing traffic splits, adding or removing variants, and activating, pausing, and deactivating activities. Write operations require the Editor role or higher, and activation and deactivation require the Approver role.
* Is developer access required to use the MCP server? No. Marketers interact with it through natural language prompts in any supported MCP client, and developers can use it in tools such as Claude Code or Cursor.
* Is Adobe Target data sent to the MCP client provider? The MCP client may send relevant context, including Adobe Target data returned by the MCP server, to its model for processing. The data handling of Adobe is governed by the Adobe Privacy Policy and the Data Protection Terms.
* Can write operations cause unintended changes to live activities? Write tools include safety annotations and confirmation gates, so no state-changing action runs without an explicit confirmation from the user.
* Can the MCP server work across several Target organizations or properties? Operations are limited to the organization of the authenticated credentials. With access to several properties within that organization, the `list_target_properties` tool lists them, and the following requests can be filtered by property.

**Best practices:**
* Adobe encourages testing integrations in a sandbox environment prior to productive use, and recommends testing before using write tools in production.
* Carefully review and validate all MCP-initiated actions and responses before confirming or relying on them.
* Review the privacy and data-handling policies of the MCP client provider before connecting to production data.

**Related pages:**
* For the complete parameter reference of the tools: MCP server tools reference (c-integrating-target-with-mac/mcp/target-mcp-tools-reference.md)
* For examples of tasks, including step-by-step prompt walkthroughs: Use cases and walkthroughs (c-integrating-target-with-mac/mcp/target-mcp-use-cases.md)
* For the connection to an AI assistant, including prerequisites, client-specific configuration, and troubleshooting: Get started (c-integrating-target-with-mac/mcp/target-mcp-get-started.md)

**Personas:**

* **marketer:** Can create A/B and Experience Targeting activities, update activity configurations, manage traffic splits, add or remove variants, and activate, pause, or deactivate activities through plain-language prompts in a supported MCP client. Can also list, inspect, create, and update audiences, HTML offers, and JSON offers. The page states that activation and deactivation require the Approver role, and no state-changing action runs without an explicit confirmation from the user. Where: "Key capabilities".
* **developer:** Can use the 62 tools of the Adobe Target MCP server in tools such as Claude Code or Cursor. Can review the at.js settings, the response tokens, and the revision history of each entity, retrieve A4T reports, and use the `list_target_properties` tool to list properties and filter requests by property. The page states that the server limits operations to the organization associated with the authenticated Adobe IMS credentials. Where: "Frequently asked questions".

**Onboarding:**

* **Level:** Beginner, Intermediate
* **First minimal step:** Connect the Adobe Target MCP server to an AI assistant by following Get started.
* **Next:** To connect the Adobe Target MCP server to an AI assistant, including prerequisites, client-specific configuration, and troubleshooting: Get started (c-integrating-target-with-mac/mcp/target-mcp-get-started.md); To see examples of tasks with the Adobe Target MCP server, including step-by-step prompt walkthroughs: Use cases and walkthroughs (c-integrating-target-with-mac/mcp/target-mcp-use-cases.md)

+++

<!-- ai-section-version: 1 | source-hash: 2a6bcd13 -->
