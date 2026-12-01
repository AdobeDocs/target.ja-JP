---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** This page shows what you can accomplish with the Adobe Target MCP server using natural-language prompts, from quick lookups to multi-step analysis and reporting tasks, with example prompts and use case walkthroughs.

**Intents:**

* Use natural-language prompts for the goals "Experiment status audit", "Performance review", "Revenue analysis", "A4T reporting" and "Activity insights".
* Use example prompts for the goals "Audience management", "QA and preview", "Implementation audit" and "Change audit".
* Create an A/B test, create an offer, build an audience or create an XT activity with a natural-language prompt.
* Schedule an activity, activate or pause an activity, update the traffic split or add a variant with a natural-language prompt.
* Follow a use case walkthrough to see the prompt and the tool that the AI assistant uses for a task.

**Glossary:**

* **Model Context Protocol (MCP):** an emerging open-source standard.
* **Preview URLs** *(product-specific)*: clickable URLs that bypass audience targeting and let you view each experience directly in your browser.

**Guardrails:**

* MCP may present security or reliability risks.
* Adobe MCP server integrations and related documentation are provided "as is," without warranties of any kind.
* Connecting MCP clients or servers to Adobe products is a customer-elected configuration, and customers are responsible for evaluating the security and suitability of any MCP integration.
* Adobe is not responsible for issues arising from misconfiguration, misuse of the MCP, vulnerabilities in third-party implementations, or unintended actions performed through MCP-enabled workflows.

**Applicability:**

* Applies (availability): the Adobe Target MCP server is available to all customers in Public Beta.
* Applies (support): the Adobe Target MCP server is currently supported in Claude Web, Claude Desktop, Claude Code, Cursor, and ChatGPT.

**Terminology:**

* Canonical name: Adobe Target MCP server
* Canonical name: Model Context Protocol — Acronym: MCP
* Synonyms: "A/B test" = "A/B activity"; "XT activity" = "Experience Targeting activity"; "preview URLs" = "QA preview URLs" = "QA preview links"

**FAQ:**

* **Q:** What can I accomplish with the Adobe Target MCP server using natural-language prompts? **A:** You can accomplish tasks from quick lookups to multi-step analysis and reporting tasks. The Use cases section gives an example prompt for each goal, and the Use case walkthroughs section shows how to complete common tasks.
* **Q:** Is the Adobe Target MCP server available to all customers, and where is it currently supported? **A:** It is available to all customers in Public Beta. It is currently supported in Claude Web, Claude Desktop, Claude Code, Cursor, and ChatGPT.
* **Q:** Which tool does the AI assistant use to check activity performance? **A:** The AI assistant uses `get_ab_performance_report` or `get_xt_performance_report`, depending on activity type, to retrieve conversion rates, visitor counts, and other metrics for the specified time window.
* **Q:** How are Adobe MCP server integrations and related documentation provided? **A:** They are provided "as is," without warranties of any kind.
* **Q:** Who is responsible for evaluating the security and suitability of an MCP integration? **A:** Customers are responsible for evaluating the security and suitability of any MCP integration.
* **Q:** What does Adobe encourage to reduce risk? **A:** Adobe encourages testing integrations in a sandbox environment prior to productive use and carefully reviewing and validating all MCP-initiated actions and responses before confirming or relying on them.

**Examples:**

* Walkthrough "Creating an A/B test": the prompt is "Create an A/B test called 'Homepage Hero Image Test' with two experiences: 'Control' showing the current hero and 'Variant' showing a new summer-themed hero image. Target the homepage mbox." The AI assistant uses the `create_ab_activity` tool to create the activity with the configuration you described. The tool returns the new activity ID and a confirmation of the created experiences.
* Walkthrough "Checking activity performance": the prompt is "Show me the performance metrics for my 'Checkout Flow Optimization' activity over the last 30 days." The AI assistant uses `get_ab_performance_report` or `get_xt_performance_report` (depending on activity type) to retrieve conversion rates, visitor counts, and other metrics for the specified time window.
* Walkthrough "Managing offers": the prompt is "Create an HTML offer called 'Summer Sale Banner' with a promotional banner that says '20% off all summer items'." The AI assistant uses the `create_target_offer` tool to create the offer with your specified HTML content and returns a confirmation with the new offer ID.
* Walkthrough "Building an audience": the prompt is "Create an audience called 'Mobile Visitors from California' that targets users on mobile devices located in California." The AI assistant uses the `create_target_audience` tool with the appropriate targeting rules derived from your description.
* Walkthrough "Generating QA preview links": the prompt is "Generate preview URLs for activity 12345 so I can test each experience." The AI assistant uses the `preview_activity` tool to generate the preview URLs.
* Walkthrough "Creating an Experience Targeting activity": the prompt is "Create an Experience Targeting activity called 'Geo Personalization' that shows different hero banners to visitors from different regions." The AI assistant uses `create_xt_activity` to build the activity with audience-based experience mapping according to the regions you describe.
* Walkthrough "Scheduling an activity": the prompt is "Update the schedule for activity 12345 to start on May 1st and end on May 31st." The AI assistant uses the `update_activity_schedule` tool to apply the new start and end dates to the activity.

**Best practices:**

* Recommendation, to reduce risk: Adobe encourages testing integrations in a sandbox environment prior to productive use.
* Recommendation, to reduce risk: Adobe encourages carefully reviewing and validating all MCP-initiated actions and responses before confirming or relying on them.

**Personas:**

* **marketer:** Can use natural-language prompts to create an A/B test, offer or XT activity, build an audience, and schedule, activate or pause an activity. The page states that Adobe encourages carefully reviewing and validating all MCP-initiated actions and responses before confirming or relying on them. Where: "Use cases".
* **developer:** Can see which tools the AI assistant uses: `create_ab_activity`, `create_target_offer`, `create_target_audience`, `preview_activity`, `create_xt_activity`, `update_activity_schedule`, and `get_ab_performance_report` or `get_xt_performance_report` depending on activity type. The page states that Adobe encourages testing integrations in a sandbox environment prior to productive use. Where: "Use case walkthroughs".

**Onboarding:**

* **Level:** Beginner, Intermediate
* **First minimal step:** Use a natural-language prompt to create an A/B test called "Homepage Hero Image Test" with "Control" and "Variant" experiences, targeting the homepage mbox.
* **Success check:** The AI assistant uses the `create_ab_activity` tool, which returns the new activity ID and a confirmation of the created experiences.

+++

<!-- ai-section-version: 1 | source-hash: 8b7661cc -->
