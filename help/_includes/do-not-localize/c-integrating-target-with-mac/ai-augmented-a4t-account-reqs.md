---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** Explains the Adobe Experience Cloud and Adobe Analytics user account requirements for creating an Adobe Analytics-based activity in Adobe Target (A4T), and the Admin Console tasks that meet them.

**Intents:**

* Identify the user accounts required to create an Analytics-based activity in Target.
* Link the Analytics and Target user accounts to the Adobe ID.
* Configure Experience Cloud group membership for a user.
* Check that a report suite is listed in the product profile of the user.
* Configure access to the Web Services Access group so that Analytics can be the reporting source for Target.

**Glossary:**

* **Product profile:** An Analytics product profile in the Admin Console. Its Permissions tab lists the report suites that the profile has access to.
* **Web Services Access group:** The group to which access must be granted to use Analytics as the reporting source for Target.
* **Experience Cloud groups:** Groups of which the user must be a member, and which must have access to Analytics and Target.

**Prerequisites and permissions:**

* An Analytics user account and a Target user account: both are required to create an Analytics-based activity in Target, and both must be configured before a report suite can be selected when an Analytics activity is defined.
* Adobe Experience Cloud: the Analytics and Target user accounts are linked to the Adobe ID, and the user is a member of one or more Experience Cloud groups that have access to Analytics and Target.
* Adobe Analytics: the user has access to the report suite, and access is granted to the Web Services Access group.
* Adobe Target: no additional privileges are required.

**Terminology:**

* Canonical name: Adobe Analytics-based activity in Adobe Target — Acronym: A4T — variants: Analytics activity.

**FAQ:**

* **Which user accounts are needed to create an Analytics-based activity in Target?** Both an Analytics user account and a Target user account are required.
* **Does the Target account need extra privileges?** No. No additional privileges are required for Adobe Target.
* **Where are the accounts linked and the group membership set up?** In the Adobe Experience Cloud Admin Console.
* **How do I check that the user has access to the report suite to be used in Target?** In the Admin Console, click an Analytics product profile, click the Permissions tab, and make sure that the report suite to be used in Target is one of the report suites listed in the product profile of the user.
* **Why do I need access to the Web Services Access group?** This access is required to use Analytics as the reporting source for Target.

**Personas:**

* **admin:** Can link the Analytics and Target user accounts to the Adobe ID and configure Experience Cloud group membership in the Admin Console, so a user can create an Analytics-based activity in Target. Can check that the report suite to be used in Target is listed in the Analytics product profile on the Permissions tab, and configure access to the Web Services Access group. The page states that Adobe Target requires no additional privileges. Where: "User permission requirements".

**Onboarding:**

* **Level:** Intermediate
* **First minimal step:** In the Admin Console, select an Analytics product profile, then select the Permissions tab to see the report suites that the profile has access to.
* **Success check:** The report suite to be used in Target is one of the report suites listed in the product profile of the user.

+++

<!-- ai-section-version: 1 | source-hash: 7237026f -->
