---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** This FAQ answers frequently asked questions about provisioning Adobe Analytics as the reporting source for Adobe Target (A4T), including multi-page activities and report suites that do not load.

**Intents:**

* Set up a multi-page A4T activity.
* Tell whether A4T is enabled on a Target account.
* Find out why report suites are not loading.
* Find out why Analytics options or A4T reports are missing, or why reports in Target are empty.

**Prerequisites and permissions:**

* To select a report suite when defining an Analytics activity, you need both an Analytics user account and a Target user account, configured as described in the documentation.

**Terminology:**

* Acronym: A4T (Adobe Analytics as the reporting source for Adobe Target)

**FAQ:**

* **How can I set up a multi-page A4T activity?** Implement the JavaScript libraries for both Target and Analytics on the activity landing URL/page, which stitches the Target data with the Analytics data for each visitor. On the remaining pages where just the Analytics metrics are to be tracked, implement Analytics. It is not necessary to implement Target on those pages. The Analytics metrics captured across those pages are automatically stitched to the Target activity the user initially qualified for.
* **How long does the stitched data remain in Analytics?** The data remains in Analytics until it expires, with the default expiration set to 90 days.
* **How can I tell whether A4T is enabled on my Target account?** After you are a member of one or more Experience Cloud groups that have access to Analytics and Target and you have access to all report suites, you should see the option to create an A/B test using Analytics under Create Activity. If provisioning issues occur, check whether A4T is provisioned correctly.
* **Why are my report suites not loading?** Make sure that your Analytics and Target accounts are linked in the Experience Cloud. If you use multiple Analytics company logins in the same Experience Cloud company, make sure that the last Analytics company you logged in to is the one that is tied to the Target account for the integration. If you have been logged in to the Experience Cloud for several hours, the Analytics session can expire: log out and log back in to try again.
* **Why do I not see Analytics options in Target, why do I not see A4T reports in Analytics, or why are my reports in Target empty?** The root cause is the same as for report suites not loading, so use the checks listed for "Why are my report suites not loading?".

**Related pages:**

* To configure the Analytics and Target user accounts: User Permission Requirements (c-integrating-target-with-mac/a4t/account-reqs.md)

**Personas:**

* **admin:** Can check why report suites are not loading by making sure that the Analytics and Target accounts are linked in the Experience Cloud. With multiple Analytics company logins in the same Experience Cloud company, an admin can make sure that the last Analytics company logged in to is the one tied to the Target account for the integration. If an admin has been logged in to the Experience Cloud for several hours, the Analytics session can sometimes expire, in which case the admin can log out and log back in to try again. Where: "Why are my report suites not loading?".
* **developer:** Can set up a multi-page A4T activity by implementing the JavaScript libraries for both Target and Analytics on the activity landing URL/page, and implementing Analytics on the remaining pages where just the Analytics metrics are tracked. The page states that it is not necessary to implement Target on those pages, and that the data remains in Analytics until it expires, with the default expiration set to 90 days. Where: "How can I set up a multi-page A4T activity?".

**Onboarding:**

* **Level:** Intermediate
* **First minimal step:** Implement the JavaScript libraries for both Target and Analytics on the activity landing URL/page.
* **Previous:** Configure the Analytics and Target user accounts before selecting a report suite: User Permission Requirements (c-integrating-target-with-mac/a4t/account-reqs.md)

+++

<!-- ai-section-version: 1 | source-hash: 80965024 -->
