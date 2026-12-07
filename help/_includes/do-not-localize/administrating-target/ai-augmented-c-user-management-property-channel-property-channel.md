---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** This page explains how enterprise user permissions work in Target Premium: the terms, the roles the page lists (Observer, Editor, Approver, or Publisher), the permissions model in which a user's role can be assigned separately for individual pages, properties, or sites, example scenarios, caveats, and answers to common questions.

**Intents:**

* Understand what properties, workspaces (product profiles), user groups, channels, roles and permissions mean in Target Premium.
* Understand how a user's role can be assigned separately for individual pages, properties, or sites, and what each role can do with activities.
* Decide how to organize workspaces for a multi-national or a multi-brand organization.
* Find where workspaces and properties appear in the Target UI.
* Check which resources the Enterprise Permissions model can and cannot control before enabling or using it.
* Find answers about multiple roles, moving or copying activities and audiences, and click tracking across properties.

**Glossary:**

* **Enterprise user permissions** *(product-specific)*: a means of formally administering enterprise-wide user access to Adobe Target. Users are added to Target, permissions are assigned based on their roles, and workspaces are created for teams based on different departments, global locations, channels, and other logical groupings.
* **Property** *(product-specific)*: the page compares properties to properties within Adobe Experience Platform in that they use a unique snippet of code to differentiate them. A web property is a library of rules and one embed code, and it can be any grouping of one or more domains and subdomains. Properties are enabled by adding a specific name/value pair as a parameter with any call to Target, and they belong to specific channels (Web, Mobile, Email, or API/Other).
* **Workspace (Product Profile)** *(product-specific)*: lets an organization assign a specific set of users to a specific set of properties. Workspaces are known as Product Profiles in the Adobe Admin Console for Enterprise. Users can be part of multiple workspaces and can have different roles within each workspace. Workspaces can include completely different audiences, code offers, and activities.
* **Default workspace** *(product-specific)*: the single workspace called "Default Workspace" into which all existing workspaces (product profiles) within the Admin Console are merged during the migration of an organization to the new Enterprise Permissions model. Audiences and activities created before the migration, and activities created via Adobe Experience Manager (AEM), Adobe Mobile Services, and Adobe Target Classic, are part of it.
* **User groups**: groups such as Developers, Analysts, Marketers, and Executives, to which privileges can be assigned across multiple Adobe products and workspaces.
* **Roles and permissions**: determine the access levels that users have to create and manage activities in the Target implementation.
* **Approver** role: can create, edit, and activate or stop activities.
* **Editor** role: can create and edit activities before they are live, but cannot approve the launch of an activity.
* **Observer** role: can view activities, but cannot create or edit them.
* **Publisher** role: similar to the Observer role (can view activities, but cannot create or edit them), with the additional permission to activate activities.
* **Channel**: the content type of where Target activities are delivered (webpages, mobile apps, email messages, and so forth). The first dialog box of an activity offers Web, Mobile App, Email, or Other/API.
* **All My Workspaces** view: a view in which activities, audiences, and offers are visible for all the workspaces that the user has the proper roles and permissions to access. It adds a column that lists the workspace of the item and the user permission associated with it (Observer, Editor, or Approver).

**Guardrails:**

* Do not delete the Default Workspace.
* Do not delete workspaces with activities. If a workspace with activities is deleted, work with Client Care to recover those activities.
* In the All My Workspaces view, when creating or copying an activity, audience, or offer, the workspace must be selected, and only workspaces for which the user has the Editor or Approver permission can be selected.
* Any setting on the following Administration pages can be controlled by any Approver in any workspace: Visual Experience Composer, Reporting, Scene7 Configuration, Implementation, Properties, Hosts, Environments, Response Tokens, and Users.
* Activities, audiences, and code offers created within Target Standard or Target Premium are available for use after the customer is enabled for permissions.
* Properties can be added to existing activities in the Default Workspace; the page states that this approach is subject to change.
* Only new resources (such as activities, code offers, and audiences) created within Target Premium after Enterprise Permissions are enabled can be restricted by permissions.
* External resources are available only to users in the Default Workspace. The role of a user in the Default Workspace applies globally (to all Target requests and all Target resources).
* Resources outside the Enterprise Permissions model: all Recommendations resources, including Criteria Library, Design Library, Catalog, and Recommendations Setup.
* Image offers (assets stored in the image library) currently cannot be controlled by the Enterprise Permissions model.
* Activities, audiences, code offers, image offers, or any other resource created with Target Classic, AEM, Adobe Mobile Services, or via API cannot be controlled by the Enterprise Permissions model.
* The `clickTracking` and redirects work when the destination link or destination page is part of a property that is included in the activity.
* Target currently requires an `at_property` token to be present on any page where tracking occurs. If the token is not present, not detected at the time of activity setup (within the VEC), or not passed to the `clickTracking` Target call via the `targetPageParamsAll()` function, the metric is not incremented and appears as "0." The same applies to activities that use redirects: the destination page must have an `at_property` token and be recognized at the time of setup within the VEC.

**Prerequisites and permissions:**

* To move an audience between workspaces, the user must have the appropriate rights to edit an audience.
* To move an audience between workspaces, the audience must not be used in other activities. If it is used in other activities and still needs to be moved, remove it from the other activities where it is used.

**Applicability:**

* Applies: Target Premium. Properties and Permissions functionality is available as part of the Target Premium solution.
* Does not apply: Target Standard without a Target Premium license.
* Applies: a Target implementation that uses any version of at.js or Adobe Experience Platform Web SDK.
* Does not apply: Adobe Developer API calls (the functionality is not supported there).

**Terminology:**

* Canonical name: Enterprise user permissions — variants: Enterprise Permissions, Enterprise Permissions model.
* Canonical name: Adobe Experience Manager — Acronym: AEM.
* Canonical name: Adobe Experience Platform — Acronym: AEP.
* Synonyms: "Workspace" = "Product Profile" (Admin Console name).
* Do not confuse: "Observer" ≠ "Publisher". The Publisher role is similar to Observer but has the additional permission to activate activities.

**FAQ:**

* **What happens if a user has multiple roles and permissions?** The role with the higher permission is applied. For example, with the Observer and Approver roles, the Approver role is applied.
* **Can I move an activity from one workspace to another?** No. Activities cannot be moved, but an activity can be copied to any workspace; reporting data does not carry over.
* **Can I move an audience from one workspace to another?** Yes, by using the More Actions option on the Audiences page (More Actions > Move), subject to the conditions listed under Prerequisites and permissions.
* **Are click-track conversions recorded if a redirected page and the activity URL belong to different properties?** No. Click tracking is not recorded in that case. If they belong to the same property, clicktracks work as expected.

**Troubleshooting:**

* Error message indicating that no property is associated with this activity, even though there is a property assigned: this applies when Target was implemented with tags in Adobe Experience Platform. The page says to pass the `at_property` parameter with the `targetPageParams` function.
* Known issue: when viewing audiences from the Audiences page, the page loads slower than expected. Interacting with the search bar in any way makes audiences display faster. The page states the issue will be fixed in an upcoming update and that it does not affect selecting audiences during the activity-creation workflow.

**Examples:**

* Multi-national organization: a workspace for European web pages, properties, or sites and another for American ones. Jan (Head of Optimization, United States) has Approver permissions for the US Homepage and the US Site and Observer permissions for the France Site, and cannot see activities for the Product Pages, Russia Site, or Careers Site. Ernie (Marketing Manager, United States) has Editor permissions for the US Homepage, US Site, and Product Pages, so someone with Approval permission, such as Jan, must approve his activity before it goes into production. Diana (Analyst) has Observer permissions for the US Homepage, US Site, Product Pages, Russia Site, and the France Site, and cannot see activities for the Careers Site.
* Multi-brand organization: a separate workspace for the web pages, properties, or sites of each brand. In the page's scenario, Jan works at a health-care organization that operates in the hospital-product and consumer-product spaces; she has Approver permissions for the Hospital Site and Observer permissions for the site in the consumer-products space. Ernie has Editor permission for the Consumer Site and cannot see activities for the Hospital Site; someone with Approval permissions for the Consumer Site, but not Jan in this scenario, must approve his activity. Diana has Observer permissions for the Hospital Site and the Consumer Site.
* Role scope: a specific user might have "approval" access on the Americas websites but only "view" access on the European mobile app, and no access to even view the activities offered on web and mobile properties in the APAC region.

**Best practices:**

* Recommendation: use the `targetPageParamsAll()` function for click tracking, because `clickTracking` might not work when using the `targetPageParams()` function.

**Related pages:**

* Instructions that Target Premium customers follow together with this page: Configure enterprise permissions (administrating-target/c-user-management/property-channel/properties-overview.md)
* To tell which license applies to the organization: Manage users (administrating-target/c-user-management/c-user-management/user-management.md)
* To learn about copying an activity when using workspaces: Copying/Editing an Activity When Using Workspaces (c-activities/edit-activity.md)
* For more information on click tracking when the redirect page and the activity URL belong to the same property: Click tracking (c-activities/r-success-metrics/click-tracking.md)

**Personas:**

* **admin:** Can assign the Observer, Editor, or Approver role to users separately for individual pages, properties, or sites. Where: "Now".

**Onboarding:**

* **Level:** Intermediate, Experienced
* **First minimal step:** Read the Caveats section before proceeding with enterprise permissions.
* **Previous:** To tell which license applies to the organization: Manage users (administrating-target/c-user-management/c-user-management/user-management.md)
* **Next:** Target Premium customers follow its instructions together with this page: Configure enterprise permissions (administrating-target/c-user-management/property-channel/properties-overview.md)

+++

<!-- ai-section-version: 1 | source-hash: 2c3ecefe -->
