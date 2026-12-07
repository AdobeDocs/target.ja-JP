---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** The page explains how to connect the Adobe Target MCP server to an AI assistant, verify the connection, and solve common connection issues.

**Intents:**

* Connect the Adobe Target MCP server from Claude Desktop, Claude Web, Claude Code, or Cursor.
* Check which Adobe Target role is needed for read-only tools, write tools, and activation and deactivation.
* Verify the connection from Claude Desktop or Claude Web with the prompt "List all active Target activities".
* Solve an OAuth flow that fails or redirects incorrectly, data from the wrong organization, a tool error message, or a connection failure.
* Find the OAuth scopes the server requests and how tokens are handled.

**Glossary:**

* **Adobe Target MCP server** *(product-specific)*: the server that, once connected to an AI assistant, makes the Target tools available in that assistant so that activities, audiences, and offers can be inspected and managed through prompts. Its URL is `https://targetmcp.adobe.io/mcp`.
* **Model Context Protocol (MCP)**: an emerging open-source standard. The page states that it may present security or reliability risks.
* **Observer**, **Editor**, **Approver**: the Adobe Target roles configured in Adobe Admin Console that determine which tools are accessible.
* **OAuth scopes** requested by the server: `AdobeID` (basic Adobe identity), `openid` (OpenID Connect authentication), `additional_info.projectedProductContext` (tenant discovery), `read_organizations` (organization-level operations), `additional_info.roles` (role-based access control).

**Guardrails:**

* The server can only access the data that the Adobe user account has permission to view or modify.
* All operations respect the Target role assignments and workspace permissions of that user.
* OAuth tokens are validated against Adobe IMS on each request and are not stored persistently by the MCP server.
* All communication uses HTTPS.
* The page states that Adobe MCP server integrations and related documentation are provided "as is," without warranties of any kind, and that customers are responsible for evaluating the security and suitability of any MCP integration.
* Adobe is not responsible for issues arising from misconfiguration, misuse of the MCP, vulnerabilities in third-party implementations, or unintended actions performed through MCP-enabled workflows.

**Prerequisites and permissions:**

* An active Adobe Target license (Adobe Experience Cloud subscription) with an Adobe Experience Platform organization.
* Adobe Target permissions configured in Adobe Admin Console. The required role depends on the operations to perform: Observer role or higher gives access to all read-only tools (inspect, report, audit); Editor role or higher gives access to the read tools and the write tools (create, update); Approver role gives access to all tools, including activation and deactivation.

**Applicability:**

* Applies to all customers: the Adobe Target MCP server is available in Public Beta.
* Applies to these clients, which are currently supported: Claude Web, Claude Desktop, Claude Code, Cursor, and ChatGPT.

**Terminology:**

* Canonical name: Adobe Target MCP server — variants: "Target MCP server", "MCP server".
* Acronym: MCP — Model Context Protocol.
* Authentication: OAuth 2.0; the login is the "Adobe IMS OAuth login" with the Adobe Experience Cloud credentials.

**FAQ:**

* **Which clients are supported?** Claude Web, Claude Desktop, Claude Code, Cursor, and ChatGPT are currently supported.
* **Which role do I need for the activation and deactivation tools?** The Approver role. Read-only tools require Observer or higher, and write tools require Editor or higher.
* **Do I need to enter credentials in the client configuration?** No. No static credentials are required; the first use of a Target MCP tool completes the authentication through OAuth.
* **What URL do I enter for the server?** `https://targetmcp.adobe.io/mcp`.
* **How do I verify the connection from Claude Desktop or Claude Web?** After the authentication, try the prompt "List all active Target activities".
* **Can the server access data my account cannot see?** No. The server can only access the data that the Adobe user account has permission to view or modify.

**Troubleshooting:**

* OAuth flow fails or redirects incorrectly: log out of Adobe Experience Cloud completely, clear the browser cookies for the adobe.com domains, retry the authentication flow, and select the correct organization when prompted.
* Activities or data from the wrong organization appear: log out of Adobe Experience Cloud completely, disconnect and reconnect the MCP server in the client settings, and select the correct organization carefully during the re-authentication.
* A tool returns an error message: verify that the user has the Adobe Target role required for the operation, check that the referenced resources (activities, offers, audiences) exist in the organization, and confirm that the activity IDs and other identifiers are correct.
* Cannot connect to the MCP server: verify the internet connection, check that the MCP server URL is entered correctly in the client configuration, and remove the server and add it again in the MCP client settings.

**Examples:**

* Claude Code configuration: an `mcpServers` entry named `adobe-target` with the `url` `https://targetmcp.adobe.io/mcp`.
* Cursor configuration: an `mcpServers` entry named `target` with `type` `streamable-http` and the `url` `https://targetmcp.adobe.io/mcp`.

**Best practices:**

* Adobe encourages testing integrations in a sandbox environment prior to productive use (recommendation).
* Adobe encourages carefully reviewing and validating all MCP-initiated actions and responses before confirming or relying on them (recommendation).

**Personas:**

* **marketer:** Can connect the Adobe Target MCP server to Claude Desktop, Claude Web, Claude Code or Cursor with the URL `https://targetmcp.adobe.io/mcp`. Can verify the connection from Claude Desktop or Claude Web with the prompt "List all active Target activities". The page states that the Observer, Editor and Approver roles set which tools are accessible, and that activation and deactivation require the Approver role. Where: "Connect the Adobe Target MCP server".
* **developer:** Can add the `mcpServers` configuration with the `url` `https://targetmcp.adobe.io/mcp` (entry `adobe-target` for Claude Code, entry `target` with `type` `streamable-http` for Cursor). Can review the OAuth scopes the server requests: `AdobeID`, `openid`, `additional_info.projectedProductContext`, `read_organizations` and `additional_info.roles`. Can confirm that activity IDs and other identifiers are correct when a tool returns an error message. The page states that OAuth tokens are validated against Adobe IMS on each request and are not stored persistently by the MCP server. Where: "Security and permissions".

**Onboarding:**

* **Level:** Beginner, Intermediate
* **First minimal step:** Open the settings of the MCP client and add an MCP server with the server URL `https://targetmcp.adobe.io/mcp`.
* **Success check:** After the authentication, all tools are available, and the prompt "List all active Target activities" verifies the connection from Claude Desktop or Claude Web. In Cursor, the Target MCP server then appears among the available MCP servers.

+++

<!-- ai-section-version: 1 | source-hash: 0ac70383 -->
