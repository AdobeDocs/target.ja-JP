---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** This page lists the tasks to add users to a Target implementation, create workspaces, user groups, and properties, update the Target implementation to include the `at_property` parameter, and specify roles and permissions.

**Intents:**

* Add users in the Adobe Admin Console for Enterprise.
* Create a workspace (product profile) to assign a specific set of users to a specific set of properties.
* Create user groups in the Admin Console.
* Create properties in the Target UI and copy the implementation code.
* Update a Target implementation to include the `at_property` parameter.
* Specify the role (Approver, Editor, Observer, or Publisher) of each user in a workspace.

**Glossary:**

* **Workspace (product profile)** *(product-specific)*: lets an organization assign a specific set of users to a specific set of properties.
* **Property** *(product-specific)*: enabled by adding a specific name/value pair as a parameter with any call (Target call, api call, etc.) to Target. A property belongs to a specific channel.
* **`at_property`**: the parameter added to Target calls so that the Target user-permissions functionality can be used.
* **Default Access**: the single project called "Default Access" into which all existing activities are merged. Activities created via Adobe Experience Manager (AEM), Adobe Mobile Services, and Target Classic are also part of the "Default Access" workspace.
* **User group**: a group, such as Developers, Analysts, Marketers, or Executives, to which privileges across multiple Adobe products and workspaces are assigned.
* **Approver** role: can create, edit, and activate or stop activities.
* **Editor** role: can create and edit activities before they are live, but cannot approve the launch of an activity.
* **Observer** role: can view activities, but cannot create or edit them.
* **Publisher** role: similar to the Observer role (can view activities, but cannot create or edit them), with the additional permission to activate activities.

**Guardrails:**

* When you start using the new Properties functionality, all user management must be performed in the Adobe Admin Console for Enterprise.
* To use the Target user-permissions functionality, you must add the `at_property` parameter to any call that is hitting Target (Target call, api call, etc.).
* You will need to pass the workspace ID to leverage Enterprise Permissions in Target APIs.
* You cannot currently move projects from "Default Access" to another project.

**Applicability:**

* Properties and Permissions functionality: applies as part of the Target Premium solution.
* Properties and Permissions functionality: does not apply to Target Standard without a Target Premium license.

**Terminology:**

* Canonical name: workspace — variants: product profile, Product Profile, profile
* Canonical name: Adobe Admin Console for Enterprise — variants: Admin Console, Admin Console for Enterprise, Adobe Admin Console
* Acronym: AEM (Adobe Experience Manager)

**FAQ:**

* Where are the tasks to create properties and assign user roles and permissions performed? Adding users, creating a workspace, creating user groups, and specifying roles and permissions are performed in the Adobe Admin Console for Enterprise, creating properties is performed in the Target UI, and updating the implementation to include the `at_property` parameter is performed in the Target UI, at.js functions, or tags in Adobe Experience Platform.
* Are Properties and Permissions available in Target Standard? Properties and Permissions functionality is available as part of the Target Premium solution and is not available in Target Standard without a Target Premium license.
* Which channels can a property belong to? When creating a property, the Channel field is used to select Web, Mobile App, Email, or Other/API (for example a set-top box or PlayStation console).
* What can a user do with each role? An Approver can create, edit, and activate or stop activities, an Editor can create and edit activities before they are live, an Observer can view activities, and a Publisher can view activities and has the additional permission to activate them.
* Can a user be part of several workspaces? Users can be part of multiple workspaces and can have different roles within each workspace.

**Examples:**

* Via the `targetPageParamsAll()` function, to update a Target implementation for web pages: place a function that returns the `at_property` parameter in the `<head>` tags, above the at.js reference.

**Related pages:**

* To see which solution includes the Properties and Permissions functionality: Target Premium (c-intro/intro.md)

**Personas:**

* **admin:** Can select the permissions role (Approver, Editor, Observer, or Publisher) for each user by using the drop-down list in the Product Role column of the Users tab in the Admin Console. An Approver can create, edit, and activate or stop activities. An Editor can create and edit activities before they are live, but cannot approve the launch of an activity. An Observer can view activities, but cannot create or edit them. A Publisher is similar to the Observer role, with the additional permission to activate activities. Where: "Step 6: Specify roles and permissions".

**Onboarding:**

* **Level:** Intermediate, Experienced
* **First minimal step:** (Optional) In the Admin Console, select the Users tab at the top of the page, then select Add Users to create new users or to edit existing users.
* **Previous:** Properties and Permissions are available as part of Target Premium: Target Premium (c-intro/intro.md)

+++

<!-- ai-section-version: 1 | source-hash: 1c63d983 -->
