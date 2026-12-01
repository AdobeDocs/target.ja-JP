---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** Explains enterprise user permissions in Adobe Target Premium: workspaces (product profiles), properties, and channels, and the Observer, Editor, Approver, and Publisher roles that control which activities, audiences, and offers each user can see and change.

**Intents:**

* Determine whether your organization has a Target Standard or a Target Premium license, and so whether enterprise user permissions are available.
* Understand what properties, workspaces (product profiles), user groups, channels, and roles are.
* Understand what the Observer, Editor, Approver, and Publisher roles can do.
* Plan workspaces and role assignments for a multi-national or a multi-brand organization.
* Find where workspaces and properties appear in the Target UI.
* Check the caveats before using or configuring properties and permissions in Target Premium.

**Glossary:**

* **Property** *(product-specific)*: Similar to properties within Adobe Experience Platform, a property uses a unique snippet of code to differentiate it. A web property is a library of rules and one embed code, and can be any grouping of one or more domains and subdomains. Properties belong to specific channels (Web, Mobile, Email, or API/Other).
* **Workspace (Product Profile)** *(product-specific)*: Lets an organization assign a specific set of users to a specific set of properties. Users can be part of multiple workspaces and can have different roles within each workspace.
* **Default Workspace** *(product-specific)*: The single workspace into which all existing workspaces (product profiles) within Admin Console are merged during the organization's migration to the new Enterprise Permissions model.
* **User groups**: Groups, such as Developers, Analysts, Marketers, and Executives, to which you can assign privileges across multiple Adobe products and workspaces.
* **Channel**: The content type of where Target activities are delivered: webpages, mobile apps, email messages, and so forth. The channel options in the first dialog box when you create an activity are Web, Mobile App, Email, or Other/API.
* **Approver**: Can create, edit, and activate or stop activities.
* **Editor**: Can create and edit activities before they are live, but cannot approve the launch of an activity.
* **Observer**: Can view activities, but cannot create or edit them.
* **Publisher**: Similar to the Observer role (can view activities, but cannot create or edit them), with the additional permission to activate activities.

**Guardrails:**

* Do not delete the Default Workspace.
* Do not delete workspaces with activities. If you delete a workspace with activities, work with Client Care to recover those activities.
* Activities cannot be moved from one workspace to another; they can be copied to any workspace.
* To move an audience to another workspace, you must have the appropriate rights to edit the audience, and the audience must not be used in other activities.
* In the All My Workspaces view, when you create or copy an activity, audience, or offer, you must select the workspace; only workspaces for which you have the Editor or Approver permission can be selected.
* Any setting on the following Administration pages can be controlled by any Approver in any workspace: Visual Experience Composer, Reporting, Scene7 Configuration, Implementation, Properties, Hosts, Environments, Response Tokens, and Users.
* Only new resources (such as activities, code offers, and audiences) created within Target Premium after Enterprise Permissions are enabled are available to restrict by permissions.
* External resources are available only to users in the Default Workspace. A user's role in the Default Workspace applies globally (to all Target requests and all Target resources).
* Not part of the Enterprise Permissions model: image offers; all Recommendations resources, including Criteria Library, Design Library, Catalog, and Recommendations Setup.
* Existing resources (such as activities, code offers, and audiences) created within Target Premium before enabling Enterprise Permissions can be copied but cannot be moved to other workspaces.
* Activities, audiences, code offers, image offers, or any other resource created using Target Classic, Adobe Experience Manager (AEM), Adobe Mobile Services, or the API cannot be controlled by the Enterprise Permissions model, but are part of the Default Workspace.
* The Enterprise User Permissions functionality is not supported in Adobe Developer API calls.
* Target currently requires an `at_property` token to be present on any page where tracking occurs.
* Click tracking is not recorded on pages where the page and activity URL belong to different properties.

**Applicability:**

* Applies: Properties and Permissions functionality is available as part of the Target Premium solution.
* Does not apply: Target Standard without a Target Premium license.
* Applies: a Target implementation that uses any version of at.js or Adobe Experience Platform Web SDK.

**Terminology:**

* Canonical name: Workspace — variants: Product Profile (called "Product Profiles" in the Adobe Admin Console for Enterprise), project (the page calls the projects created with the Permissions functionality "Product Profiles" in the Adobe Admin Console for Enterprise)
* Canonical name: Enterprise user permissions — variants: Enterprise Permissions, Properties and Permissions

**FAQ:**

* **What happens if a user has multiple roles and permissions?** The role with the higher permissions is applied. For example, if a user has Observer and Approver roles, the Approver role is applied.
* **Can I move an activity from one workspace to another?** No, you cannot move activities from one workspace to another. You can copy an activity to any workspace, and reporting data does not carry over.
* **Can I move an audience from one workspace to another?** Yes, you can move audiences between workspaces by using the More Actions option on the Audiences page, then Move, and then selecting the workspace from the Workspace drop-down list.
* **What happens to activities created before the migration?** They continue to run the same way in the Default Workspace unless they are edited and assigned properties. Activities under a specific workspace honor the property assigned to that workspace, so behavior might not remain the same as before the migration.
* **Are click-track conversions recorded if a redirected page and the activity URL belong to different properties?** No. Click tracking is not recorded on pages where the page and activity URL belong to different properties. If the redirect page and the activity URL belong to the same property, clicktracks work as expected.
* **Which workspace do I see items from in the Target UI?** The Workspace drop-down list at the top of the Activities, Audiences, and Offers pages filters the list to display only items in the selected workspace.

**Troubleshooting:**

* **An error message indicating that no property is associated with this activity, even though there is a property assigned:** If you implemented Target with tags in Adobe Experience Platform, pass the `at_property` parameter with the `targetPageParams` function.
* **The click-tracking metric is not incremented and appears as "0":** The `at_property` token is (1) not present, (2) not detected at the time of activity setup (within the VEC), or (3) not passed to the clickTracking Target call via the `targetPageParamsAll()` function. The same applies for activities using redirects: the destination page must have an `at_property` token and be recognized at the time of setup within the VEC.

**Examples:**

* Multi-national organization: a workspace for European web pages, properties, or sites and another workspace for American web pages, properties, or sites. Jan has Approver permissions for the US Homepage and the US Site and Observer permissions for the France Site, and cannot see activities for the Product Pages, Russia Site, or Careers Site. Ernie has Editor permissions for the US Homepage, US Site, and Product Pages, so someone with Approval permission, such as Jan, must approve an activity before it can be put into production. Diana has Observer permissions for the US Homepage, US Site, Product Pages, Russia Site, and France Site.
* Multi-brand organization: a separate workspace for each brand's web pages, properties, or sites. Jan has Approver permissions for the Hospital Site and Observer permissions for the consumer-products site, Ernie has Editor permission for the Consumer Site, and Diana has Observer permissions for the Hospital Site and the Consumer Site.

**Best practices:**

* Ensure that you read the Caveats section before proceeding with enterprise permissions.
* clickTracking might not work when using the `targetPageParams()` function; `targetPageParamsAll()` is the recommended function.

**Related pages:**

* Target Standard customers adding users and assigning permissions in the Adobe Admin Console: Users (administrating-target/c-user-management/c-user-management/user-management.md)
* Target Premium customers following the instructions for enterprise permissions: Configure enterprise permissions (administrating-target/c-user-management/property-channel/properties-overview.md)
* Copying an activity to another workspace: Copying/Editing an Activity When Using Workspaces (c-activities/edit-activity.md)
* Click tracking when the redirect page and the activity URL belong to the same property: Click tracking (c-activities/r-success-metrics/click-tracking.md)

**Personas:**

* **admin:** Can use the All My Workspaces view to see activities, audiences, and offers for all workspaces for which the admin has the proper roles and permissions. Can select the workspace when creating or copying an activity, audience, or offer in that view, choosing only workspaces with the Editor or Approver permission. Can copy resources between workspaces, although users cannot move resources from one workspace to another. The page states that any Approver in any workspace can control settings on the Administration pages for Visual Experience Composer, Reporting, Scene7 Configuration, Implementation, Properties, Hosts, Environments, Response Tokens, and Users. Where: "Caveats".

**Onboarding:**

* **Level:** Intermediate, Experienced
* **First minimal step:** Select the Administration link at the top of the Target UI to see whether the Users tab and the Properties tab are displayed.
* **Success check:** If you see the Properties tab and the Users tab, your organization has a Target Premium license.
* **Next:** Your organization has a Target Premium license and needs the enterprise permissions instructions: Configure enterprise permissions (administrating-target/c-user-management/property-channel/properties-overview.md); Your organization has a Target Standard license and adds users: Users (administrating-target/c-user-management/c-user-management/user-management.md)

+++

<!-- ai-section-version: 1 | source-hash: d959bc94 -->
