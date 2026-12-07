---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** The page explains how to tell which user management instructions apply to the organization, and how to add users, create user groups, and assign roles and permissions for Target Standard in the Adobe Admin Console.

**Intents:**

* Tell whether the organization has a Standard or Premium license by using the Administration link at the top of the Target UI.
* View the current users, including their roles per workspace and email addresses, in the Users page.
* Access the Adobe Admin Console from Target or from the Admin Console address.
* Add users and create user groups in the Admin Console.
* Assign the Approver, Editor, Observer or Publisher role to a user in a workspace.
* Understand why an invited user does not display in the Users list.

**Glossary:**

* **Adobe Admin Console** *(product-specific)*: the place where users are added and their permissions managed. The page also names it Admin Console for Enterprise.
* **Target Standard** *(product-specific)*: the license under which the Admin Console manages users.
* **Target Premium** *(product-specific)*: the license under which the Admin Console manages enterprise Properties and Permissions.
* **Approver** *(product-specific)*: can create, edit, and activate or stop activities.
* **Editor** *(product-specific)*: can create and edit activities before they are live, but cannot approve the launch of an activity.
* **Observer** *(product-specific)*: can view activities, but cannot create or edit them. By default, all Target users start with Observer permissions.
* **Publisher** *(product-specific)*: similar to the Observer role, with the additional permission to activate activities.
* **User groups:** groups, such as Developers, Analysts, Marketers and Executives, to which privileges can be assigned across multiple Adobe products and workspaces.
* **Product Role:** the column that holds the drop-down list used to select the permissions role of each user.

**Guardrails:**

* All user management must be performed in the Adobe Admin Console for Enterprise.
* Users are not automatically added. They are invited by email from the Experience Cloud and must confirm their email addresses before their accounts are registered.
* To view activities in Target, users must be directly assigned to a workspace with at least the Observer role. Assignment through user groups alone is insufficient.

**Prerequisites and permissions:**

* Only system admins can set user roles in Target.
* System admin users must add users to the system.
* To change an access level, contact one of the system admin users, who are identified in the Users list.
* Changing an observer to an approver also requires Experience Cloud Admin rights.

**Applicability:**

* Target Standard: applies to the instructions in the sections of this page. The Users tab appears and the Properties tab does not appear.
* Target Premium: does not apply to the instructions in the sections of this page. The Properties tab appears and the Users tab does not appear.
* Properties and Permissions functionality: applies as part of the Target Premium solution. It is not available in Target Standard without a Target Premium license.

**Terminology:**

* Canonical name: Adobe Admin Console — variants: Admin Console, Admin Console for Enterprise.
* Canonical name: Adobe Experience Cloud — variants: Experience Cloud.
* Canonical name: Adobe Target — Acronym: AT — variants: Target.
* Do not confuse: "Users" tab (Administration > Users, Target Standard) ≠ "Properties" tab (Administration > Properties, Target Premium).

**FAQ:**

* **How do I know whether the organization has a Standard or Premium license?** Select the Administration link at the top of the Target UI. The Users tab appears for Target Standard and the Properties tab appears for Target Premium.
* **Where do I add users and manage their permissions?** In the Adobe Admin Console. The Target UI lists the current users, but users are added and managed in the Admin Console.
* **What permissions do Target users have by default?** By default, all Target users start with Observer permissions.
* **Who can set user roles in Target?** Only system admins.
* **Which roles can I select for a user?** Approver, Editor, Observer or Publisher.
* **Why does an invited user not display in the Users list?** The user does not display until the user logs in with their Adobe Experience Cloud account and then logs in to Target Standard or Target Premium.

**Troubleshooting:**

* An invited user does not display in the Users list: a user who has been invited to Target does not display in the Users list (Administration > Users) until the user logs in with their Adobe Experience Cloud account and then logs in to Target Standard or Target Premium.

**Best practices:**

* It is generally recommended to grant users access to the default workspace.

**Related pages:**

* Premium license, to add users and assign permissions in the Adobe Admin Console: Enterprise user permissions (administrating-target/c-user-management/property-channel/property-channel.md)
* Premium license, to add users and assign permissions in the Adobe Admin Console: Configure enterprise permissions (administrating-target/c-user-management/property-channel/properties-overview.md)
* More information about the advanced Target Premium features: Target Premium (c-intro/intro.md)

**Personas:**

* **admin:** Can add users and create user groups in the Adobe Admin Console, and select the Approver, Editor, Observer or Publisher role for each user in the Product Role column of a workspace. The page states that users are not automatically added, and that they are invited by email and must confirm their email addresses before their accounts are registered. Where: "Specify roles and permissions".

**Onboarding:**

* **Level:** Beginner, Intermediate
* **First minimal step:** Select the Administration link at the top of the Target UI to tell whether the organization has a Standard or Premium license.
* **Success check:** The Users page in the Target UI lists the current users, including their roles per workspace and email addresses. An invited user displays there after logging in with the Adobe Experience Cloud account and then logging in to Target.
* **Next:** Target Premium license: Enterprise user permissions (administrating-target/c-user-management/property-channel/property-channel.md); Target Premium license, to add users and assign permissions in the Adobe Admin Console: Configure enterprise permissions (administrating-target/c-user-management/property-channel/properties-overview.md)

+++

<!-- ai-section-version: 1 | source-hash: 82f6bec3 -->
