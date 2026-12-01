---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** Audiences in Adobe Target determine who sees content and experiences in a targeted activity, and this page explains how to use the Audiences list, view audience definitions and audience usage, and use audiences from Adobe Experience Platform.

**Intents:**

* Target an activity by selecting a reusable audience from the Audiences list, creating an activity-specific audience, or combining multiple audiences to create an ad hoc audience.
* Tell targeting audiences from reporting audiences.
* Create, edit, duplicate, copy, or combine audiences from the Audiences list.
* Filter, search and sort the Audiences list.
* View an audience definition and the audience usage to avoid accidental impact to other activities while editing audiences.
* Use audiences from Adobe Experience Platform.

**Glossary:**

* **Targeting audiences:** audiences used to deliver different content to different types of visitors.
* **Reporting audiences:** audiences used to determine how different types of visitors respond to the same content so you can analyze your test results.
* **Audiences list:** the list that contains the audiences that you can use in your activities.
* **Source:** the place where an audience was created, shown in the Audiences list. The sources are Adobe Target, Adobe Target API, Adobe Target MCP server, Adobe Target Classic, Experience Cloud and Adobe Experience Platform.
* **Audience definition card:** a pop-up card that shows the audience's type, source, and attributes.
* **Audience usage:** information that includes Live Activities, Inactive Activities, Archived Activities, and Syncing Activities.

**Guardrails:**

* Predefined audiences, such as "New Visitors" and "Returning Visitors," cannot be renamed.
* In Target, you can configure reporting audiences only if you use Target as your reporting source. If you use Adobe Analytics as your reporting source (A4T), you must configure your reporting audiences within Analytics.

**Prerequisites and permissions:**

* Users must have Approver or above status in Target to configure Target Destinations cards in AEP/RTCDP (Real-time Customer Data Platform).

**Applicability:**

* The Adobe Experience Platform source is available to all Target customers using the Adobe Experience Platform Web SDK.
* The audience definition card functionality applies to audiences created in Target Standard/Premium and audiences imported from Target Classic or created via API.
* The audience usage feature is available for all audiences (Library audiences and activity-only audiences).

**Terminology:**

* Acronym: A4T (Adobe Analytics as your reporting source)
* Acronym: AEP (Adobe Experience Platform)
* Acronym: RTCDP (Real-time Customer Data Platform)

**FAQ:**

* Which audiences can be edited? Any audience can be edited, including audiences created via the Adobe Target API or the Adobe Target MCP server.
* How do I filter the Audiences list? Use the Filters button to filter the Audiences list by source: Adobe Target, Adobe Target Classic, Experience Cloud, and Adobe Experience Platform.
* How do I search the Audiences list? Use the Search audiences box. You can search for any part of an audience name, or you can enclose a specific string in quotes.
* How do I sort the Audiences list? You can sort the Audiences list by audience name or by the date when it was last modified: click the column header, then select to display audiences in ascending or descending order.
* How do I see the other activities that reference an audience? On the audience definition card, click View full details. If you are viewing the card from an activity's Overview page, click Audience Usage.
* What happens when an audience is combined with another audience and the combined audience is used to create an activity? The usage information for both audiences lists that newly created activity.

**Troubleshooting:**

* The desired attribute does not display when you drag attributes into the audience builder window: the attribute has not been fired by an mbox.
* A warning icon displays in the Audience list and the audience picker, with a tool-tip indicating that the audience was deleted in Experience Cloud or Adobe Experience Platform: the audience was deleted in Experience Cloud or Adobe Experience Platform.
* A warning message displays when you attempt to combine multiple audiences with a deleted audience, or to save an activity that references a deleted audience: the audience was deleted in Experience Cloud or Adobe Experience Platform.

**Related pages:**

* Targeting an activity with an audience specific to that activity: Create an activity-specific audience (c-target/creating-activity-only-audience.md)
* Creating an ad hoc audience, or using audiences available from Adobe Experience Platform together with existing audiences: Combine multiple audiences (c-target/combining-multiple-audiences.md)
* Configuring reporting audiences when Adobe Analytics is the reporting source: Adobe Analytics as your reporting source (c-integrating-target-with-mac/a4t/a4t.md)
* Audiences created via the Adobe Target MCP server: Adobe Target MCP server (c-integrating-target-with-mac/mcp/target-mcp.md)
* Using audiences created in Adobe Experience Platform: Use audiences from Adobe Experience Platform (c-integrating-target-with-mac/integrating-with-rtcdp.md)

**Personas:**

* **marketer:** Can edit any audience, including audiences created via the Adobe Target API or the Adobe Target MCP server. Can use the Filters button to filter the Audiences list by source, and the Search audiences box to search for any part of an audience name or for a string enclosed in quotes. Can sort the Audiences list by audience name or by the date when it was last modified. Can select View full details on the audience definition card to see other activities that reference that audience, if applicable. When viewing an audience definition card from an activity's Overview page, can select Audience Usage. Where: "FAQ".

**Onboarding:**

* **Level:** Beginner, Intermediate
* **First minimal step:** Select Audiences in the top menu bar to access the Audiences list.
* **Next:** Target an activity with an audience specific to that activity: Create an activity-specific audience (c-target/creating-activity-only-audience.md); Create an ad hoc audience by combining multiple audiences: Combine multiple audiences (c-target/combining-multiple-audiences.md)

+++

<!-- ai-section-version: 1 | source-hash: 306a5d57 -->
