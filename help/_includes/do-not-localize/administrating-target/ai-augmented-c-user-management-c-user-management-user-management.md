---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** Explains how to add users, create user groups, and specify roles and permissions in the Adobe Admin Console for a Target Standard account.

**Intents:**
* Find out whether your organization has a Target Standard or a Target Premium license.
* View the list of current users, their roles per workspace and their email addresses in the Target UI.
* Access the Adobe Admin Console from Target.
* Add users and create user groups in the Adobe Admin Console.
* Specify the permissions role (Approver, Editor, Observer or Publisher) of a user in a workspace.

**Glossary:**
* **Approver** *(product-specific)*: role that can create, edit, and activate or stop activities.
* **Editor** *(product-specific)*: role that can create and edit activities before they are live, but cannot approve the launch of an activity.
* **Observer** *(product-specific)*: role that can view activities, but cannot create or edit them.
* **Publisher** *(product-specific)*: role similar to the Observer role (can view activities, but cannot create or edit them), with the additional permission to activate activities.
* **Product Role:** the column of the Users tab of a workspace in the Adobe Admin Console where the permissions role of each user is selected from a drop-down list.
* **User groups:** groups, such as Developers, Analysts, Marketers, Executives, to which privileges are assigned across multiple Adobe products and workspaces.

**Guardrails:**
* All user management must be performed in the Adobe Admin Console for Enterprise.
* New users are not listed on the Users page until they log in using their Adobe Experience Cloud account and then log in to Target.
* Users are not automatically added. They are invited by email from the Experience Cloud and must confirm their email addresses before their accounts are registered.
* By default all Target users start with Observer permissions.
* To view activities in Target, users must be directly assigned to a workspace with at least the Observer role. Assignment through user groups alone is insufficient.

**Prerequisites and permissions:**
* Only system admins can set user roles in Target. For example, a Standard approver user cannot change an observer to an approver without also having Experience Cloud Admin rights.

**Applicability:**
* Applies to Target Standard customers: if you see the Users tab (Administration > Users) and not the Properties tab, your organization has a Target Standard license and should follow this page.
* Does not apply to Target Premium customers: if you see the Users tab and the Properties tab (Administration > Properties), your organization has a Target Premium license and should follow the pages listed under Related pages.
* Properties and Permissions functionality is available as part of the Target Premium solution. It is not available in Target Standard without a Target Premium license.

**Terminology:**
* Canonical name: Adobe Admin Console — variants: Admin Console, Admin Console for Enterprise

**FAQ:**
* **How can I tell whether my organization has a Target Standard or a Target Premium license?** Click the Administration link at the top of the Target UI. If you see the Users tab and not the Properties tab, you have a Target Standard license; if you see the Users tab and the Properties tab, you have a Target Premium license.
* **Where can I view the list of current users in Target?** Click Administration > Users to view the Users page, which shows the roles per workspace and the email addresses of the current users.
* **Can I add new users from the Target UI?** No. To manage existing users or to add new users, you must use the Adobe Admin Console.
* **Who can set user roles in Target?** Only system admins can set user roles in Target.
* **Which permissions do new Target users have?** By default all Target users start with Observer permissions.
* **Who do I contact if I need my access level changed?** Contact one of the system admin users, who are identified in the Users list.

**Best practices:**
* It is generally recommended to grant users access to the default workspace.

**Related pages:**
* Target Premium customers adding users and assigning permissions in the Adobe Admin Console: Enterprise user permissions (administrating-target/c-user-management/property-channel/property-channel.md)
* Target Premium customers adding users and assigning permissions in the Adobe Admin Console: Configure enterprise permissions (administrating-target/c-user-management/property-channel/properties-overview.md)

**Personas:**

* **admin:** Can specify the permissions role of a user in a workspace in the Adobe Admin Console. The role is Approver, Editor, Observer or Publisher, selected from the drop-down list in the Product Role column. The page states that only system admins can set user roles in Target. Where: "Specify roles and permissions".

**Onboarding:**

* **Level:** Beginner, Intermediate
* **First minimal step:** In the Adobe Admin Console, select Products, then select the name of the desired product.

+++

<!-- ai-section-version: 1 | source-hash: 155348c0 -->
