---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** This page explains how to enable mixed content in Google Chrome, Mozilla Firefox, and Microsoft Edge so that the Visual Experience Composer (VEC) can open HTTP sites and sites that contain mixed content.

**Intents:**

* Understand why a warning message displays when the VEC tries to open a page that contains mixed content.
* Enable mixed content in Google Chrome so that the VEC can open the page.
* Enable mixed content in Mozilla Firefox so that the VEC can open the page.
* Enable mixed content in Microsoft Edge so that the VEC can open the page.

**Glossary:**

* **Mixed content:** A page that is requested securely over HTTPS but loads both HTTPS and HTTP content. HTTPS content is secure, whereas HTTP content is not.

**Guardrails:**

* Adobe Target now blocks all actions in Step 1 of the three-step guided workflow when mixed content is not allowed, so mixed content must be enabled before the activity creation can continue.
* If the website runs on an insecure (HTTP) domain, the VEC must be allowed to load active mixed content.
* Allowing mixed content affects the VEC only and not the live website.
* Visitors to the site do not need to complete the browser steps for Google Chrome, Mozilla Firefox, or Microsoft Edge.

**Terminology:**

* Canonical name: Visual Experience Composer
* Acronym: VEC (Visual Experience Composer)

**FAQ:**

* **What is mixed content?** A page contains mixed content when it is requested securely over HTTPS but loads both HTTPS and HTTP content.
* **What happens when the VEC tries to open a page that contains mixed content?** A warning message displays with instructions to disable the blocking in the browser.
* **Does allowing mixed content affect the live website?** No. Allowing mixed content affects the VEC only and not the live website.
* **What is the alternative to changing the browser security settings?** The alternative is an HTTPS website.
* **Do visitors to the site need to change their browser settings?** No. Visitors to the site do not need to complete the browser steps for Google Chrome, Mozilla Firefox, or Microsoft Edge.

**Troubleshooting:**

* **A warning message displays with instructions to disable the blocking in the browser when the VEC tries to open a page that contains mixed content.** The browser security settings might block insecure (HTTP) content that is loaded into a secure (HTTPS) page or frame, such as the VEC. Disabling the blocking in the browser makes it possible to open an HTTP site or a site that has mixed content (HTTPS and HTTP).

**Personas:**

* **marketer:** Can enable mixed content in Google Chrome, Mozilla Firefox, and Microsoft Edge so that the VEC can open HTTP sites and sites that contain mixed content. Where: "TL;DR".

**Onboarding:**

* **Level:** Beginner
* **First minimal step:** In the latest version of Google Chrome (version 79.0.3945.117 or later), select the lock (caution) icon, then select Site settings.

+++

<!-- ai-section-version: 1 | source-hash: 85794354 -->
