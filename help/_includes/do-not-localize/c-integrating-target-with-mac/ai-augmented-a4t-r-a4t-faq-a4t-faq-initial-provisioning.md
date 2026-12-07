---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** This page answers frequently asked questions about provisioning Adobe Analytics as the reporting source for Adobe Target (A4T): how to set up a multi-page A4T activity, how to check whether A4T is enabled, and what to check when report suites, Analytics options or reports do not appear.

**Intents:**

* Set up a basic multi-page A4T activity.
* Check whether A4T is enabled on a Target account.
* Identify the accounts and groups needed before a report suite can be selected for an Analytics activity.
* Resolve the issues that share one root cause: report suites that do not load, missing Analytics options in Target, missing A4T reports in Analytics, and empty reports in Target.

**Glossary:**

* **A4T:** Adobe Analytics as the reporting source for Adobe Target. *(product-specific)*
* **Multi-page A4T activity:** An A4T use case where the Target and Analytics JavaScript libraries are implemented on the activity landing URL or page, and only Analytics is implemented on the remaining pages of the site. *(product-specific)*

**Guardrails:**

* Target data stitched with Analytics data remains in Analytics until it expires; the default expiration is set to 90 days (default).

**Prerequisites and permissions:**

* An Analytics user account and a Target user account are both required before a report suite can be selected when an Analytics activity is defined.
* The user accounts must be configured as described in the Permissions for A4T section.

**Terminology:**

* Canonical name: Adobe Analytics as the reporting source for Adobe Target — Acronym: A4T

**FAQ:**

* **How is a basic multi-page A4T use case implemented?** Implement the JavaScript libraries for both Target and Analytics on the activity landing URL or page. For the remaining pages of the site, where only the Analytics metrics are to be tracked, implement Analytics.
* **Is Target required on the remaining pages?** No. It is not necessary to implement Target on those pages.
* **How are the Analytics metrics on the remaining pages tied to the Target activity?** They are automatically stitched to the Target activity that the visitor initially qualified for, based on the Target information attached to that visitor from the landing page.
* **How long does the stitched data remain in Analytics?** Until it expires, with the default expiration set to 90 days.
* **How can I check whether A4T is enabled on a Target account?** After the user is a member of one or more Experience Cloud groups that have access to Analytics and Target, and has access to all report suites, the option to create an A/B test that uses Analytics should appear under Create Activity.
* **What should I do if provisioning issues occur?** Check whether A4T is provisioned correctly.

**Troubleshooting:**

* The report suites do not load; the Analytics options do not appear in Target; the A4T reports do not appear in Analytics; the reports in Target are empty: the page states that these issues have the same root cause. Check the following when any of them occurs.
  * Make sure that the Analytics and Target accounts are linked in the Experience Cloud.
  * With multiple Analytics company logins in the same Experience Cloud company, make sure that the last Analytics company logged in to is the one that is tied to the Target account for the integration.
  * After several hours of being logged in to the Experience Cloud, the Analytics session can sometimes expire. Log out and log back in to try again.

**Related pages:**

* Configuring the user accounts for A4T: Permissions for A4T (c-integrating-target-with-mac/a4t/account-reqs.md)

**Personas:**

* **admin:** Can check whether A4T is enabled on a Target account. Can then look for the option to create an A/B test that uses Analytics under Create Activity. The page states that both an Analytics user account and a Target user account are required before a report suite can be selected. Where: "Check whether A4T is enabled on a Target account".
* **developer:** Can implement the JavaScript libraries for both Target and Analytics on the activity landing URL or page of a multi-page A4T activity. Can implement only Analytics on the remaining pages of the site. The page states that Target data stitched with Analytics data remains in Analytics until it expires, with the default expiration set to 90 days. Where: "Set up a multi-page A4T activity".

**Onboarding:**

* **Level:** Intermediate
* **First minimal step:** Implement the JavaScript libraries for both Target and Analytics on the activity landing URL or page.
* **Success check:** The option to create an A/B test that uses Analytics should appear under Create Activity. This applies once the user is in the Experience Cloud groups and has access to all report suites.

+++

<!-- ai-section-version: 1 | source-hash: bdb77a01 -->
