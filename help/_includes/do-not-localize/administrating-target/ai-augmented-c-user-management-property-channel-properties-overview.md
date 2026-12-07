---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** This page lists, in the order in which they are performed, the tasks in the Adobe Admin Console for Enterprise and in the Target UI that add users, create workspaces, user groups, and properties, update the implementation with the `at_property` parameter, and specify roles and permissions for Target Premium.

**Intents:**
* Add or edit users in the Adobe Admin Console for Enterprise.
* Create a workspace (product profile) and assign Target properties to it.
* Obtain the workspace ID needed for Enterprise Permissions in Target APIs.
* Create user groups to assign privileges across multiple Adobe products and workspaces.
* Create a property in the Target UI and update the implementation with the `at_property` parameter.
* Specify a permissions role (Approver, Editor, Observer, or Publisher) for each user of a workspace.

**Glossary:**
* **Workspace (product profile)** *(product-specific)*: lets an organization assign a specific set of users to a specific set of properties. The page compares it to a report suite in Analytics.
* **Property** *(product-specific)*: enabled by adding a specific name/value pair as a parameter with any call to Target. A property belongs to a specific channel.
* **`at_property`** *(product-specific)*: the parameter that must be added to any call that hits Target (Target call, API call, and so on) to use the Target user-permissions functionality.
* **Default Access** *(product-specific)*: the single project into which all existing activities are merged. Activities created through Adobe Experience Manager (AEM), Adobe Mobile Services, and Target Classic are also part of the "Default Access" workspace.
* **User group**: a group, such as Developers, Analysts, Marketers, or Executives, to which privileges are assigned across multiple Adobe products and workspaces.
* **Product Role**: the column of the Users tab in which a permissions role is selected for each user.

**Guardrails:**
* Projects cannot currently be moved from "Default Access" to another project.
* When the new Properties functionality is used, all user management must be performed in the Adobe Admin Console for Enterprise.

**Prerequisites and permissions:**
* Access to the Adobe Admin Console for Enterprise is required for the tasks performed in it.
* The workspace ID must be passed to leverage Enterprise Permissions in Target APIs.

**Applicability:**
* Applies: Properties and Permissions functionality is available as part of the Target Premium solution.
* Does not apply: Target Standard without a Target Premium license.

**Terminology:**
* Canonical name: Workspace (product profile) — variants: "Product Profile", "PLC (workspace)", "profile".
* Canonical name: Adobe Admin Console for Enterprise — variants: "Admin Console", "Admin Console for Enterprise".
* Do not confuse: "Target Premium" ≠ "Target Standard".
* Do not confuse: "Workspace (product profile)" ≠ "Property" (a workspace assigns a set of users to a set of properties).
* Do not confuse: "Default Access" ≠ new workspaces (Product Profiles) created in the Admin Console for Enterprise.

**FAQ:**
* **Where is each task performed?** Steps 1, 2, 3, and 6 are performed in the Adobe Admin Console for Enterprise, and step 4 is performed in the Target UI. Step 5 is performed in the Target UI, with at.js functions, or with tags in Adobe Experience Platform.
* **Are all steps required?** Step 1 (Add users) and Step 3 (Create user groups) are marked optional.
* **Which channels can a property belong to?** Properties belong to specific channels (Web, Mobile, Email, and API/Other).
* **Is this functionality available in Target Standard?** No. Properties and Permissions functionality is available as part of the Target Premium solution, and it is not available in Target Standard without a Target Premium license.
* **Which roles can be selected for a user?** Approver, Editor, Observer, or Publisher, in the Product Role column.
* **Can a user belong to more than one workspace?** Yes. Users can be part of multiple workspaces and can even have different roles within each workspace.

**Examples:**
* Workspaces can separate access for different teams by region, by business unit, by site section, or by any other method.

**Related pages:**
* Properties and Permissions availability: Target Premium (c-intro/intro.md)
* Description of each permissions role: Terms and definitions (administrating-target/c-user-management/property-channel/property-channel.md)

**Personas:**

* **admin:** Can add users, create a workspace (product profile) and user groups in the Adobe Admin Console for Enterprise, and create properties in the Target UI. Can add the `at_property` parameter to any call that hits Target and select the role Approver, Editor, Observer, or Publisher for each user in the Product Role column. The page states that projects cannot currently be moved from Default Access to another project. Where: "Configure enterprise permissions".

**Onboarding:**

* **Level:** Intermediate, Experienced
* **First minimal step:** In the Admin Console, select Products, then select the name of the desired product to create a workspace (product profile).
* **Next:** To read the description of each permissions role (Approver, Editor, Observer, or Publisher) selected for a user: Terms and definitions (administrating-target/c-user-management/property-channel/property-channel.md)

+++

<!-- ai-section-version: 1 | source-hash: a8117cd9 -->
