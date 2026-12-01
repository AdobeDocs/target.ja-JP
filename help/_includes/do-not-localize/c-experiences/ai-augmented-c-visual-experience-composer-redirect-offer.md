---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** This page explains how to use the Redirect to URL option in Adobe Target to send visitors to a different page instead of showing content on the same page, including its limitations and a known issue.

**Intents:**

* Decide whether to use the Redirect to URL option to send visitors to a different page.
* Create an experience that redirects visitors to the URL of page B.
* Include the current query parameters in the redirect URL.
* Identify the limitations of redirect offers.
* Preview and test a redirect activity in at.js implementations with QA Mode.

**Glossary:**

* **Redirect to URL** *(product-specific)*: option in Adobe Target that sends a visitor to a different page instead of showing content on the same page.
* **Redirect offer** *(product-specific)*: offer that runs JavaScript code that redirects the browser, using the `window.location.replace();` method.
* **QA Mode** *(product-specific)*: the mode to use instead of the preview URL to preview and test a redirect activity in at.js implementations.

**Guardrails:**

* A4T: a redirect offer in an activity that uses A4T requires an implementation that meets certain minimum requirements, and other important information applies.
* Form-Based Experience Composer: do not use a redirect offer in mboxes that are part of the page. Use a redirect offer only from a script tag that is part of the HTML `<head>`, and always use auto-create and set the redirect offer for the global mbox.
* To pass the referrer value of the landing page, use an HTML offer instead of a redirect offer.

**Terminology:**

* Canonical name: redirect offer (created with the Redirect to URL option)

**FAQ:**

* **When is the Redirect to URL option suitable?** It suits the comparison of two completely different pages, as opposed to changes to pieces of content within one page.
* **What does a redirect offer run?** A redirect offer runs JavaScript code that redirects the browser, using the `window.location.replace();` method, so the page that the visitor is redirected from is not stored in the browser history.
* **How are the current query parameters handled in a redirect offer?** When the option to include the current query parameters is selected, everything after the `?` in the URL of the visitor is appended to the redirect URL at the time of the redirect.
* **Where do I find the Redirect to URL option?** In the Experiences frame, click the More Actions icon for the experience that redirects, then click Redirect to URL.
* **What should I use to preview and test a redirect activity in at.js implementations?** Use QA Mode.

**Troubleshooting:**

* **Redirect activities in at.js implementations might cause the preview URL to enter a loop, with the offer delivered repeatedly (TGT-23019).** This issue does not affect the actual delivery of the offer. Use QA Mode to preview and test the activity instead.

**Examples:**

* A/B test that compares page A with page B: one experience points to the default page A, and the other redirects to page B.

**Related pages:**

* For a redirect offer in an activity that uses A4T: Redirect offers - A4T FAQ (c-integrating-target-with-mac/a4t/r-a4t-faq/a4t-faq-redirect-offers.md)
* To preview and test a redirect activity in at.js implementations: QA Mode (c-activities/c-activity-qa/activity-qa.md)

**Personas:**

* **marketer:** Can create a redirect offer by creating an experience, selecting the More Actions icon in the Experiences frame for the experience that redirects, and selecting Redirect to URL. Can enter the URL of page B in the Redirect to URL dialog box. Can optionally select the option to include the current query parameters, so that everything after the ? in the URL of the visitor is appended to the redirect URL at the time of the redirect. Where: "Create a redirect offer".

**Onboarding:**

* **Level:** Intermediate
* **First minimal step:** Create an experience, then select the More Actions icon in the Experiences frame for the experience that redirects.
* **Next:** Preview and test a redirect activity in at.js implementations: QA Mode (c-activities/c-activity-qa/activity-qa.md); Redirect offer in an activity that uses A4T: Redirect offers - A4T FAQ (c-integrating-target-with-mac/a4t/r-a4t-faq/a4t-faq-redirect-offers.md)

+++

<!-- ai-section-version: 1 | source-hash: 91500d4b -->
