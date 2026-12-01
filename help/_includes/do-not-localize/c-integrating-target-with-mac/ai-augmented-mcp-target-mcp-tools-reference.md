---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** Reference for the tools exposed by the Adobe Target MCP server, giving for each tool a description, parameter details, return value, and an example natural-language prompt.

**Intents:**

* Find a tool in the Activity, Offer, Audience, Mbox, Property, Reporting, Preview, Response token, Revision, Template, or Recommendations tools.
* Look up the parameters of a tool: type, whether it is required, and description.
* See what a tool returns and read its example prompt.
* Check which activity types a tool supports.
* Find out which tools are available to you for your Adobe Target role.

**Glossary:**

* **Model Context Protocol (MCP)**: An emerging open-source standard.
* **Activity type values** *(product-specific)*: For the `activity_type` filter of `list_target_activities`, the values are `ab` (A/B Test), `xt` (Experience Targeting), `abt` (Automated Personalization), `auto_allocate` (Auto-Allocate), `mvt` (Multivariate Test), and `recs` (Recommendations).
* **Activity state values** *(product-specific)*: For the `state` filter of `list_target_activities` and the `state` parameter of `update_activity_state`, the values are `approved` (live/active), `deactivated` (inactive), `paused`, and `saved` (draft).
* **Priority** *(product-specific)*: Higher-priority activities take precedence when multiple activities target the same location; a higher value means a higher priority.
* **Read-modify-write pattern**: The pattern that `update_activity` uses: it fetches the current state, merges your changes, validates, and sends the update.
* **Properties** *(product-specific)*: Properties organize activities and control access.
* **Response tokens** *(product-specific)*: `list_target_response_tokens` retrieves all configured response tokens, both built-in and custom; a custom response token collects additional data in Target responses.
* **Criteria** *(product-specific)*: Rules that determine which items to recommend, based on a predetermined set of visitor behaviors. Criteria are grouped into 9 typed families: `category`, `custom`, `item`, `cart`, `popularity`, `profileattribute`, `recent`, `sequence`, `userhistory`.
* **Collections** *(product-specific)*: Collections group catalog entities by matching rules, for use in criteria and promotions.
* **Designs** *(product-specific)*: Velocity or HTML templates that control how recommended entities are rendered.
* **Promotions** *(product-specific)*: Promotions force specific entities into recommendation results, taking precedence over criteria and backup recommendations.
* **Exclusions** *(product-specific)*: Exclusions remove matching entities from recommendation results. Exclusions apply account-wide, across all criteria and activities.
* **Catalog** *(product-specific)*: The Recommendations product/content catalog, inspected with `get_target_entity` and `search_target_catalog`.
* **A4T report** *(product-specific)*: Analytics-side metrics for a Target activity, including visitor counts, conversions, revenue, and lift by experience, sourced directly from Adobe Analytics and returned by `get_a4t_report`.

**Guardrails:**

* `list_target_activities`: the server returns at most 200 activities per page, and the `limit` parameter has a server max of 200 (hard limit); `total` may exceed the returned page size.
* Priority is 0–999; the default is 0 in `create_ab_activity` and `create_xt_activity`.
* `add_activity_variant`: `traffic_percentage` is 1–99; if omitted, traffic is rebalanced evenly.
* `update_traffic_split`: the percentages must sum to exactly 100, and `splits` must include all experiences.
* `create_ab_activity` and `create_xt_activity`: the initial `state` is `approved`, `deactivated`, or `saved` (default: `saved`).
* The `starts_after`, `starts_before`, `modified_after`, `ends_after`, and `ends_before` filters of `list_target_activities`, and the `starts_at` and `ends_at` parameters, take ISO 8601 dates.
* `preview_activity`: `url` is required for form-based activities; for VEC activities, `url` overrides the authored location if provided.
* Recommendations tools, `name`: max 250 characters (hard limit) for collections, designs, promotions, and exclusions.
* Recommendations tools, `description`: max 1000 characters (hard limit) for collections and exclusions.
* Collections: `rules` is required, with 1–1000 rules.
* Designs: `script` references at least one entity object, max 65,000 characters (hard limit).
* Promotions: `type` currently only `EXTERNAL` is supported.
* Recommendations tools support list, get, create, and update operations for Criteria, Collections, Designs, Promotions, and Exclusions; delete operations are not exposed through the MCP server.
* Catalog tools are read-only: there is no create, update, or delete tool for catalog entities through the MCP server. In `search_target_catalog`, field names in `query` must be real catalog attributes configured for the tenant.
* The Model Context Protocol (MCP) may present security or reliability risks. Adobe MCP server integrations and related documentation are provided "as is," without warranties of any kind.
* Connecting MCP clients or servers to Adobe products is a customer-elected configuration, and customers are responsible for evaluating the security and suitability of any MCP integration. Adobe is not responsible for issues arising from misconfiguration, misuse of the MCP, vulnerabilities in third-party implementations, or unintended actions performed through MCP-enabled workflows.

**Prerequisites and permissions:**

* Your Adobe Target role determines which tools are available to you.
* Observer role or higher: access to all read-only tools.
* Editor role or higher: access to read tools plus write tools (create, update).
* Approver role: access to all tools including activation and deactivation.
* Recommendations tools: require a Recommendations-enabled tenant with Target Premium. On non-Premium accounts, these tools are not shown in the client's tool list, and the underlying API returns a 403 error.

**Applicability:**

* The Adobe Target MCP server is available to all customers in Public Beta.
* The Adobe Target MCP server is currently supported in Claude Web, Claude Desktop, Claude Code, Cursor, and ChatGPT.
* Read and write operations have different scope. `get_activity`, `list_target_activities`, `get_activity_performance_report`, and `get_activity_orders_report` apply to A/B Test, Experience Targeting, Automated Personalization, Auto-Allocate, Multivariate Test, and Recommendations activities; `update_activity` applies to A/B Test, Experience Targeting, and Automated Personalization activities.
* `update_activity`: the structured `goal`, `audience_ids`, and `additional_metrics` parameters apply to A/B Test and Experience Targeting only; Automated Personalization activities accept plain field-merge updates.
* Create applies to A/B Test and Experience Targeting activities (`create_ab_activity` and `create_xt_activity`).
* `add_activity_variant`, `update_variant_offer`, and `remove_activity_variant` accept the `activity_type` values `ab`, `xt`, or `abt`. `update_traffic_split` accepts `ab` or `abt`; XT is not supported (audience-targeted).
* `preview_activity` works for A/B, XT, and Automated Personalization activities.
* `get_a4t_report` is only available for activities that have A4T reporting configured.

**Terminology:**

* Canonical name: Model Context Protocol — Acronym: MCP
* Canonical name: Experience Targeting — Acronym: XT
* Canonical name: Analytics for Target — Acronym: A4T
* Canonical name: Adobe Target — variants: Target
* Synonyms: "experience" = "variant" (the page writes "experience/variant" for the item that `add_activity_variant` adds and `remove_activity_variant` removes)
* Do not confuse: `list_target_criteria` and `get_target_criteria` (minimal, cross-family criteria metadata: `id`, `name`, `criteriaTitle`, `criteriaGroup`) ≠ `list_target_criteria_by_type` and `get_target_criteria_by_type` (used with a `criteria_type` to work with the full, type-specific configuration, as are `create_target_criteria` and `update_target_criteria`).
* Do not confuse: "form-based activities" (using `offer_id`, or `offer_content` for a new inline offer) ≠ "VEC activities" (using `modifications`).

**FAQ:**

* **Which activity types do `create_ab_activity`, `create_xt_activity`, and `update_activity` support?** `create_ab_activity` creates an A/B test activity and `create_xt_activity` creates an Experience Targeting (XT) activity; `update_activity` supports A/B Test, Experience Targeting, and Automated Personalization activities.
* **How many activities does `list_target_activities` return?** The server returns at most 200 activities per page; `offset` is the number of activities to skip for pagination, and `total` may exceed the returned page size.
* **What must the percentages sum to in `update_traffic_split`?** The percentages must sum to exactly 100, and `splits` must include all experiences.
* **What happens to traffic when I remove a variant?** `remove_activity_variant` removes the experience, cleans up orphaned options, and rebalances traffic evenly across remaining variants.
* **Why are the Recommendations tools not shown in the client's tool list?** Recommendations tools require a Recommendations-enabled tenant with Target Premium; on non-Premium accounts, these tools are not shown in the client's tool list, and the underlying API returns a 403 error.
* **How many tools does the Tools summary list?** The Tools summary lists a Total of 62 tools: Activity 13, Offer 5, Audience 4, Mbox 3, Property 1, Reporting 4, Preview 1, Response token 2, Revision 2, AT.js 2, Template 1, and Recommendations 24.

**Examples:**

* Example prompt for `list_target_activities`: "List all active A/B tests sorted by most recently modified."
* Example prompt for `create_ab_activity`: "Create an A/B test called 'Homepage Hero Test' with two experiences testing different hero images on the homepage-hero mbox."
* Example prompt for `update_traffic_split`: "Change the traffic split for activity 12345 to 70% Control and 30% Variant A."
* Example prompt for `get_activity_performance_report`: "Show me the performance report for activity 12345 over the last 30 days."
* Example prompt for `preview_activity`: "Generate preview URLs for activity 12345 so I can test each experience in my browser."
* Example prompt for `create_target_promotion`: "Create an external promotion that features the 'Backpacking Tents' collection through the end of August."

**Best practices:**

* Recommendation: Adobe encourages testing integrations in a sandbox environment prior to productive use and carefully reviewing and validating all MCP-initiated actions and responses before confirming or relying on them, to reduce risk.

**Related pages:**

* For full setup instructions: Get started (c-integrating-target-with-mac/mcp/target-mcp-get-started.md)
* For use cases: Use cases and walkthroughs (c-integrating-target-with-mac/mcp/target-mcp-use-cases.md)

**Personas:**

* **developer:** Can call tools such as `list_target_activities` with filters like `state`, `activity_type`, `name_contains` and ISO 8601 dates, and read the returned `activities` and `total`. Can retrieve a full activity by `activity_id` with `get_activity`. The page states that the server returns at most 200 activities per page. Where: "Activity tools".
* **marketer:** Can create A/B Test and Experience Targeting activities. Can change an activity state with `update_activity_state`, rename an activity, and set its priority from 0 to 999. The page states that the percentages in `update_traffic_split` must sum to exactly 100. Where: "Activity tools".

**Onboarding:**

* **Level:** Intermediate, Experienced
* **First minimal step:** Check your Adobe Target role in Prerequisites to see which tools are available to you.
* **Success check:** A create tool returns the created object with its assigned ID, for example `create_ab_activity` returns the created activity object.
* **Previous:** You need setup instructions for the Adobe Target MCP server: Get started (c-integrating-target-with-mac/mcp/target-mcp-get-started.md)
* **Next:** You want use cases for the Adobe Target MCP server: Use cases and walkthroughs (c-integrating-target-with-mac/mcp/target-mcp-use-cases.md)

+++

<!-- ai-section-version: 1 | source-hash: 950e0fba -->
