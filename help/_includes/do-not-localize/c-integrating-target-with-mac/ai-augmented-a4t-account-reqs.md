---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** This page describes how Adobe Analytics and Adobe Target user accounts must be configured before a report suite can be selected when defining an Analytics-based activity (A4T) in Target.

**Intents:**

* Identify which user accounts are needed before a report suite can be selected when defining an Analytics activity.
* Link Analytics and Target user accounts to an Adobe ID.
* Configure Experience Cloud group membership for access to Analytics and Target.
* Check which report suites an Analytics product profile has access to.
* Configure access to the Web Services Access group so that Analytics can be used as the reporting source for Target.

**Glossary:**

* **Web Services Access group** *(product-specific)*: A group in Analytics. Access to it is required to be able to use Analytics as the reporting source for Target.
* **Product profile:** An Analytics product profile in Admin Console. Its **Permissions** tab shows which report suites the profile has access to.
* **Report suite:** The Analytics report suite that must be selected when defining an Analytics activity in Target.

**Prerequisites and permissions:**

* An Analytics user account and a Target user account, both needed before a report suite can be selected when defining an Analytics activity.
* Analytics and Target user accounts linked to your Adobe ID (Adobe Experience Cloud Admin Console).
* Membership in one or more Experience Cloud groups that have access to Analytics and Target (Adobe Experience Cloud Admin Console).
* To use A4T on a given report suite: access to that report suite, and access granted to the Web Services Access group (Adobe Analytics).
* Adobe Target: no additional privileges are required.

**Terminology:**

* Canonical names: Adobe Analytics, Adobe Target, Adobe Experience Cloud, Admin Console.
* Acronym: A4T (used on the page).
* Variants: "Analytics" = "Adobe Analytics"; "Target" = "Adobe Target".

**FAQ:**

* **Which user accounts are needed before a report suite can be selected when defining an Analytics activity?** Both an Analytics user account and a Target user account.
* **What must be done in Admin Console for Experience Cloud?** Link the Analytics and Target user accounts to your Adobe ID, and be a member of one or more Experience Cloud groups that have access to Analytics and Target.
* **What is required in Analytics to use A4T on a given report suite?** Access to that report suite, and access granted to the Web Services Access group.
* **How can you see which report suites a profile has access to?** In Admin Console, click an Analytics product profile, then click the **Permissions** tab.
* **Are additional privileges required in Target?** No additional privileges are required.

**Personas:**

* **admin:** Can check which report suites an Analytics product profile has access to by selecting the profile in Admin Console and then the Permissions tab. Can configure access to the Web Services Access group. The page states that access to the Web Services Access group in Analytics is required to be able to use Analytics as the reporting source for Target. Where: "Adobe Analytics".

**Onboarding:**

* **Level:** Intermediate
* **First minimal step:** In Admin Console, select an Analytics product profile, then select the Permissions tab.
* **Success check:** You can see which report suites the product profile has access to, and the report suite you want to use in Target is one of them.

+++

<!-- ai-section-version: 1 | source-hash: ca0c34ae -->
