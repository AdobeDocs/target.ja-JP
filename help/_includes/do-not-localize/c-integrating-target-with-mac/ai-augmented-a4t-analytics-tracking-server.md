---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** Explains when an Analytics tracking server must be specified for A4T activities, how to identify it with the Adobe Experience Platform Debugger or the Developer Tools of the browser, and where to enter it in the activity.

**Intents:**

* Determine when an Analytics tracking server must be specified for an activity that uses Adobe Analytics for Adobe Target (A4T).
* Recognize a first-party tracking server, a third-party tracking server and a CNAME implementation from the hostname of a request.
* Find the tracking server with the Adobe Experience Platform Debugger.
* Find the tracking server with the Developer Tools of the browser.
* Enter the tracking server in the Tracking Server field of the Goals & Settings page of the activity.

**Glossary:**

* **Analytics tracking server** *(product-specific)*: The server identified by the hostname of a request. A4T requires it to be sent in all calls to Modstats from Target so that data from Target goes to the correct location in Analytics.
* **First-party tracking server:** A tracking server whose request hostname matches the domain of the page. Example from the page: on `adobe.com`, `adobe.com` is the first-party tracking server.
* **Third-party tracking server:** A tracking server whose hostname is typically `[company].sc.omtrdc.net`, where company is the name of the company, and always ends in `sc.omtrdc.net`.
* **CNAME implementation:** A CNAME first-party tracking server. Examples from the page: `sstats.adobe.com` for an https (secure) request and `stats.adobe.com` for an http (non-secure) page.

**Prerequisites and permissions:**

* Select Analytics as the Reporting Source of the activity so that the Tracking Server field is available.

**Applicability:**

* Applies: activities that use A4T with an older version of at.js.
* Does not need to be specified during activity creation: activities with at.js version 0.9.1 (or later). The at.js library automatically sends tracking server values to Target, so the Tracking Server field on the Goals & Settings page can be left empty during activity creation.

**Terminology:**

* Canonical name: Adobe Analytics for Adobe Target — Acronym: A4T.

**FAQ:**

* **Why does an A4T activity need a tracking server?** A4T requires an Analytics tracking server to be sent in all calls to Modstats from Target, so that data from Target goes to the correct location in Analytics.
* **Do I need to specify a tracking server with at.js version 0.9.1 or later?** No. The tracking server does not need to be specified during activity creation, and the Tracking Server field can be left empty.
* **How do I find the correct tracking server when I use multiple tracking servers?** Use the Adobe Experience Platform Debugger or the Developer Tools of the browser. The hostname of the request identifies the tracking server.
* **Where do I find the tracking server in the debugger?** In the Hostname section of the debugger, after you select Analytics in the left navigation menu.
* **How do I find the tracking server in the Developer Tools of the browser?** Filter for `/ss,` on the Network tab to display the Analytics requests. The tracking server is the hostname of the request.
* **Where do I enter the tracking server?** In the Tracking Server field, in the Reporting Settings section of the Goals & Settings page of the activity.

**Personas:**

* **marketer:** Can enter the tracking server in the Tracking Server field, in the Reporting Settings section of the Goals & Settings page of the activity, after selecting Analytics as the Reporting Source. Can leave the field empty during activity creation with at.js version 0.9.1 (or later). Where: "Enter the tracking server".
* **developer:** Can find the tracking server with the Adobe Experience Platform Debugger (Hostname section) or by filtering for `/ss,` on the Network tab of the browser Developer Tools. Can recognize a first-party, third-party (ends in `sc.omtrdc.net`) or CNAME tracking server from the request hostname. Where: "Tracking server types".

**Onboarding:**

* **Level:** Intermediate
* **First minimal step:** Open the Adobe Experience Platform Debugger from the page on which the activity is created, then select Analytics in the left navigation menu.
* **Success check:** The Analytics tracking server appears in the Hostname section of the debugger, or as the hostname of the request when you filter for `/ss,` on the Network tab.

+++

<!-- ai-section-version: 1 | source-hash: cf36b8e2 -->
