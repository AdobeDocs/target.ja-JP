---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** This page explains how to connect the Adobe Target MCP server to a supported AI assistant, verify the connection, troubleshoot connection problems, and review the security and permissions of the server.

**Intents:**

* Check the prerequisites before connecting the Adobe Target MCP server to an MCP client.
* Connect the server from Claude Desktop, Claude Web, Claude Code or Cursor.
* Verify the connection after authentication.
* Fix an OAuth flow that fails, data from the wrong organization, a tool error or a failed connection.
* Find the OAuth scopes the server requests.

**Glossary:**

* **Adobe Target MCP server:** The server that you connect to your AI assistant, as described on this page. *(product-specific)*
* **Model Context Protocol (MCP):** An emerging open-source standard.
* **MCP client:** The supported MCP-compatible application to which you connect the Adobe Target MCP server.
* **Observer, Editor, Approver:** The Adobe Target roles that determine which tools you can use. *(product-specific)*
* **OAuth 2.0:** The authentication method used by the Adobe Target MCP server.

**Guardrails:**

* The Adobe Target MCP server can only access data that your Adobe user account has permission to view or modify.
* All operations respect your Target role assignments and workspace permissions.
* OAuth tokens are validated against Adobe IMS on each request and are not stored persistently by the MCP server.
* All communication uses HTTPS.
* The page states that the Model Context Protocol may present security or reliability risks. Adobe MCP server integrations and related documentation are provided "as is," without warranties of any kind.
* Connecting MCP clients or servers to Adobe products is a customer-elected configuration, and customers are responsible for evaluating the security and suitability of any MCP integration.
* Adobe is not responsible for issues arising from misconfiguration, misuse of the MCP, vulnerabilities in third-party implementations, or unintended actions performed through MCP-enabled workflows.

**Prerequisites and permissions:**

* An active Adobe Target license (Adobe Experience Cloud subscription) with an Adobe Experience Platform organization.
* A supported MCP-compatible application.
* Adobe Target permissions configured in Adobe Admin Console. The required role depends on the operations you want to perform:
  * Observer role or higher: access to all read-only tools (inspect, report, audit).
  * Editor role or higher: access to read tools plus write tools (create, update).
  * Approver role: access to all tools including activation and deactivation.

**Applicability:**

* The Adobe Target MCP server is available to all customers in Public Beta.
* It is currently supported in Claude Web, Claude Desktop, Claude Code, Cursor, and ChatGPT.
* Connection steps are given for Claude Desktop or Claude Web, Claude Code, and Cursor.

**Terminology:**

* Canonical name: Adobe Target MCP server — variants: "Target MCP server", "MCP server".
* Acronym: MCP (Model Context Protocol), an emerging open-source standard.
* Other terms used on the page: Adobe IMS, OAuth 2.0, Adobe Experience Cloud, Adobe Admin Console.

**FAQ:**

* **Which AI assistants support the Adobe Target MCP server?** It is currently supported in Claude Web, Claude Desktop, Claude Code, Cursor, and ChatGPT.
* **What is the server URL?** `https://targetmcp.adobe.io/mcp`
* **Are static credentials required?** No. The server uses OAuth 2.0 and no static credentials are required. You are redirected to Adobe Experience Cloud to log in, select your organization, and grant the requested permissions when you first use a Target MCP tool.
* **How do I verify the connection?** Once authenticated, all tools are immediately available. Try "List all active Target activities".
* **Which role do I need to use the activation and deactivation tools?** The Approver role gives access to all tools including activation and deactivation.
* **Which OAuth scopes does the server request?** `AdobeID`, `openid`, `additional_info.projectedProductContext`, `read_organizations` and `additional_info.roles`.

**Troubleshooting:**

* **OAuth flow fails or redirects incorrectly:** Log out of Adobe Experience Cloud completely, clear browser cookies for adobe.com domains, retry the authentication flow, and ensure you select the correct organization when prompted.
* **Activities or data from the wrong organization appear:** Log out of Adobe Experience Cloud completely, disconnect and reconnect the MCP server in your client settings, and select the correct organization carefully during re-authentication.
* **A tool returns an error message:** Verify you have the required role in Adobe Target for the operation (see Prerequisites and permissions), check that the referenced resources (activities, offers, audiences) exist in your organization, and confirm that activity IDs and other identifiers are correct.
* **Cannot connect to the MCP server:** Verify your internet connection, check that the MCP server URL is entered correctly in your client configuration, and try removing and re-adding the server in your MCP client settings.

**Examples:**

* Verification prompt after authentication: "List all active Target activities".
* Claude Code configuration entry: server name `adobe-target` with the `url` `https://targetmcp.adobe.io/mcp`.
* Cursor configuration entry: server name `target` with `type` `streamable-http` and the `url` `https://targetmcp.adobe.io/mcp`.

**Best practices:**

* Recommendation: Adobe encourages testing integrations in a sandbox environment prior to productive use.
* Recommendation: Adobe encourages carefully reviewing and validating all MCP-initiated actions and responses before confirming or relying on them.

**Personas:**

* **marketer:** Can connect the server from Claude Desktop, Claude Web, Claude Code or Cursor and verify it with the prompt "List all active Target activities". The page states that read-only tools require the Observer role or higher. Where: "Connect the Adobe Target MCP server".
* **developer:** Can enter the server URL `https://targetmcp.adobe.io/mcp` in the mcpServers JSON configuration, with the entry adobe-target for Claude Code or target with type streamable-http for Cursor. The page states that the server requests the OAuth scopes AdobeID, openid, additional_info.projectedProductContext, read_organizations and additional_info.roles. Where: "Security and permissions".

**Onboarding:**

* **Level:** Beginner, Intermediate
* **First minimal step:** Open your MCP client settings, add a new MCP server and enter the server URL `https://targetmcp.adobe.io/mcp`.
* **Success check:** Once authenticated, all tools are immediately available, and the prompt "List all active Target activities" verifies the connection.

+++

<!-- ai-section-version: 1 | source-hash: 798c6a17 -->
