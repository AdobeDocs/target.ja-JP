---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** The page explains how audiences work in Adobe Target, how to use the Audiences list, and how to view audience definitions and usage.

**Intents:**

* Understand that audiences determine who sees content and experiences in a targeted activity.
* Choose how to target an activity: select a reusable audience from the Audiences list, create an activity-specific audience, or combine multiple audiences to create an ad hoc audience.
* Tell targeting audiences and reporting audiences apart.
* Find an audience in the Audiences list by filtering, searching or sorting.
* View an audience definition and the audience usage information.
* Use the Ask Coworker menu to ask a question about an audience.

**Glossary:**

* **Audience** *(product-specific)*: Determines who sees content and experiences in a targeted activity. Audiences are used anywhere targeting is available.
* **Audiences list**: Contains the audiences that can be used in activities. Use it to create, edit, duplicate, copy or combine audiences. It also shows the source where each audience was created.
* **Targeting audiences**: Deliver different content to different types of visitors.
* **Reporting audiences**: Determine how different types of visitors respond to the same content, so that test results can be analyzed.
* **Activity-only audience**: A term the page uses next to Library audiences when it states that audience usage information is available for all audiences (Library audiences and activity-only audiences).
* **Predefined audiences**: Audiences such as New Visitors and Returning Visitors.
* **Audience definition card**: A pop-up card that shows the type, source and attributes of the audience, available without opening the audience.
* **Audience usage**: Information that helps avoid accidental impact to other activities while editing audiences. It includes Live Activities, Inactive Activities, Archived Activities and Syncing Activities.
* **Ask Coworker**: A menu in the Audiences list, next to each audience created in Target, that opens Coworker with a question about that audience.

**Guardrails:**

* Reporting audiences can be configured in Target only if Target is the reporting source. If Adobe Analytics is the reporting source, the reporting audiences must be configured within Analytics.
* Predefined audiences, such as New Visitors and Returning Visitors, cannot be renamed.
* Any audience can be edited, including audiences created with the Adobe Target API or the Adobe Target MCP server.

**Prerequisites and permissions:**

* Users must have Approver or above status in Target to configure Target Destinations cards in AEP/RTCDP (Real-time Customer Data Platform).
* The organization must have access to Coworker for the Audiences list to provide the Ask Coworker menu.

**Applicability:**

* Applies: audience definition details can be viewed on a pop-up card for audiences created in Target Standard/Premium and for audiences imported from Target Classic or created with the API.
* Applies: the audience usage information is available for all audiences (Library audiences and activity-only audiences).
* Applies: the Adobe Experience Platform source is available to all Target customers using the Adobe Experience Platform Web SDK.
* Does not apply: the Ask Coworker menu is not available for imported audiences, activity-only audiences or the audience picker of an activity.
* Applies only if audiences can be edited and duplicated: the Create an improved copy item.

**Terminology:**

* Canonical name: Adobe Experience Platform — Acronym: AEP — variants: Platform.
* Sources shown in the Audiences list: Adobe Target, Adobe Target API, Adobe Target MCP server, Adobe Target Classic, Experience Cloud, Adobe Experience Platform.
* Do not confuse: "Targeting audiences" ≠ "Reporting audiences".

**FAQ:**

* **What are the two types of audiences in Target?** Targeting audiences and reporting audiences.
* **When can reporting audiences be configured in Target?** Only if Target is the reporting source. If Adobe Analytics is the reporting source (A4T), configure them within Analytics.
* **How do I access the Audiences list?** Click Audiences in the top menu bar.
* **Can I rename the New Visitors audience?** No. Predefined audiences, such as New Visitors and Returning Visitors, cannot be renamed.
* **How do I see which other activities reference an audience?** On the audience definition card, click View full details. On the Overview page of an activity, click Audience Usage instead.
* **What happens if a combined audience is used to create an activity?** The usage information for both audiences lists that newly created activity.

**Troubleshooting:**

* If the desired attribute does not display when creating an audience, the attribute has not been fired by an mbox. Other custom mbox parameters are available in the Custom Parameters drop-down list.
* A warning icon in the Audience list and the audience picker, with a tool-tip: the audience was deleted in Experience Cloud or Adobe Experience Platform while an activity still references it.
* A warning message when combining multiple audiences with a deleted audience, or when saving an activity that references a deleted audience: the audience was deleted in Experience Cloud or Adobe Experience Platform.

**Related pages:**

* To create an audience for one activity: Create an activity-specific audience (c-target/creating-activity-only-audience.md)
* To create an ad hoc audience from several audiences: Combine multiple audiences (c-target/combining-multiple-audiences.md)
* When Adobe Analytics is the reporting source: Adobe Analytics is the reporting source (c-integrating-target-with-mac/a4t/a4t.md)
* For audiences created with the MCP server: Adobe Target MCP server (c-integrating-target-with-mac/mcp/target-mcp.md)
* For more on Coworker: Coworker skills for Adobe Target (c-intro/coworker-skills.md)
* For audiences from Adobe Experience Platform: Use audiences from Adobe Experience Platform (c-integrating-target-with-mac/integrating-with-rtcdp.md)

**Personas:**

* **marketer:** Can choose how to target an activity: select a reusable audience from the Audiences list, create an activity-specific audience, or combine multiple audiences to create an ad hoc audience. Can use the Audiences list to create, edit, duplicate, copy or combine audiences, find them with Filters, Search audiences or column sorting, and view the audience definition card and Audience Usage (Live Activities, Inactive Activities, Archived Activities and Syncing Activities) to avoid accidental impact to other activities. The page states that predefined audiences, such as New Visitors and Returning Visitors, cannot be renamed. Where: "Use the Audiences list".

**Onboarding:**

* **Level:** Beginner, Intermediate
* **First minimal step:** Select Audiences in the top menu bar to open the Audiences list.
* **Success check:** The Audiences list shows the audiences that can be used in activities, together with the source where each audience was created.
* **Next:** To create an audience for one activity: Create an activity-specific audience (c-target/creating-activity-only-audience.md); To create an ad hoc audience from several audiences: Combine multiple audiences (c-target/combining-multiple-audiences.md)

+++

<!-- ai-section-version: 1 | source-hash: 7531fa7f -->
