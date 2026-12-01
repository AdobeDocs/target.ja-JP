---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** This page explains how to find the Analytics tracking server, with the Adobe Experience Platform Debugger or the browser's Developer Tools, and how to specify it for activities that use Adobe Analytics for Adobe Target (A4T).

**Intents:**

* Determine whether a tracking server must be specified for an A4T activity.
* Get the Analytics tracking server with the Adobe Experience Platform Debugger.
* Get the Analytics tracking server with the browser's Developer Tools.
* Identify whether a tracking server is first-party or third-party, including CNAME first-party implementations.
* Paste the tracking server in the Tracking Server field of an activity.

**Glossary:**

* **Analytics tracking server** *(product-specific)*: the hostname of the Analytics request, which A4T requires to be sent in all calls to Modstats from Target so that data from Target goes to the correct location in Analytics.
* **First-party tracking server**: a tracking server for which the hostname of the request matches the domain you are on. For example, if you are on `adobe.com`, `adobe.com` is the first-party tracking server.
* **Third-party tracking server**: typically `[company].sc.omtrdc.net`, where the company is the name of your company, but it always ends in `sc.omtrdc.net`.
* **CNAME implementations**: `sstats.adobe.com` is an example of a CNAME first-party tracking server for an https (secure) request. `stats.adobe.com` is an example of a CNAME first-party request for an http (non-secure) page.

**Prerequisites and permissions:**

* Select Analytics as the Reporting Source for the activity for the Tracking Server field to be available.

**Applicability:**

* Applies: the requirement to specify an Analytics tracking server applies to activities that use Adobe Analytics for Adobe Target (A4T) when you are using an older version of at.js.
* Does not apply: the requirement to specify a tracking server when you are using at.js version 0.9.1 (or later), because the at.js library automatically sends tracking server values to Target and you can leave the Tracking Server field empty on the Goals & Settings page during activity creation.

**Terminology:**

* Canonical name: Analytics tracking server — variants: tracking server.
* Acronym: A4T (Adobe Analytics for Adobe Target).
* Do not confuse: "First-party tracking server" ≠ "Third-party tracking server" (the hostname of the request matches the domain you are on versus a hostname that always ends in `sc.omtrdc.net`).

**FAQ:**

* **Do I need to specify a tracking server?** If you are using an older version of at.js, you must specify an Analytics tracking server for activities that use A4T. You do not need to if you are using at.js version 0.9.1 (or later).
* **Why does A4T need a tracking server?** A4T requires an Analytics tracking server to be sent in all calls to Modstats from Target, to ensure that data from Target goes to the correct location in Analytics.
* **What can I use when an implementation has multiple tracking servers?** Use the Adobe Experience Platform Debugger or your browser's Developer Tools to determine the correct tracking server for your activity.
* **Where do I see the tracking server in the Developer Tools?** On the Network tab, filter for `/ss,` to display the Analytics requests. The tracking server is the hostname of the request.
* **Where do I see the tracking server in the debugger?** Click Analytics in the left navigation menu. The tracking server is found in the Hostname section of the debugger.
* **Can I specify a default tracking server?** You can specify a default tracking server for each account. Contact Customer Care to specify or modify the default.

**Personas:**

* **marketer:** Can leave the Tracking Server field empty on the Goals & Settings page during activity creation when using at.js version 0.9.1 (or later). The page states that the at.js library then automatically sends tracking server values to Target. Where: "Applicability".
* **developer:** Can find the Analytics tracking server with the Adobe Experience Platform Debugger or the browser's Developer Tools. On the Network tab, filter for `/ss,` to display the Analytics requests. The tracking server is the hostname of the request. Where: "FAQ".

**Onboarding:**

* **Level:** Intermediate
* **First minimal step:** From the page on which you are creating your activity, open the Adobe Experience Platform Debugger and select Analytics in the left navigation menu.
* **Success check:** The Analytics tracking server is found in the Hostname section of the debugger, or as the hostname of the request on the Network tab.

+++

<!-- ai-section-version: 1 | source-hash: 0b71cf0e -->
