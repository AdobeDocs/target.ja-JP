---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** This page explains how the legacy Adobe Target Visual Experience Composer (VEC) Helper browser extension for Google Chrome loads websites reliably in the VEC, and how to install and use it.

**Intents:**

* Understand why a website might not open reliably in the VEC.
* Understand why a service worker can stop a page from loading inside the VEC.
* Install the VEC Helper browser extension from the Chrome Web Store.
* Turn on the Inject Target Libraries toggle when a page does not yet contain at.js.
* Turn on the Cookies toggle to add the `SameSite=None` attribute browser fix.
* Find out how Manifest V2 affects the legacy extension.

**Glossary:**

* **VEC Helper browser extension:** a Google Chrome extension that loads websites reliably in the VEC. It removes iframe-busting headers such as `X-Frame-Options` and `Content-Security-Policy`, and it can inject at.js. *(product-specific)*
* **Inject Target Libraries:** a toggle in the extension that injects the Target at.js library when the web page does not yet contain it. It is off by default. *(product-specific)*
* **Cookies:** a toggle in the extension that adds the `SameSite=None` attribute browser fix automatically. *(product-specific)*
* **Service worker (SW):** a web technology that a web page installs to intercept the requests for its domain. It survives the page visit, activates itself on subsequent visits, and decides which requests go through and which are served from a cache.

**Guardrails:**

* The extension is not necessary in Mozilla Firefox.
* The VEC currently supports websites that use Service Workers only with limitations.
* The Chrome extension APIs that intercept web requests do not receive the requests that a SW has intercepted and handled, so the extension cannot fix the headers and the cookies when a SW serves the page request from a cache.
* The legacy Target VEC Helper extension was created with Manifest V2. Google announced that it would stop allowing extensions created with Manifest V2 starting in June 2024, and starting in June 2024 Google disables such extensions, including this one.
* The Inject Target Libraries flag is a global setting. With the flag on, opening a website that already has at.js implemented displays a message that at.js is already loaded.

**Prerequisites and permissions:**

* To use the extension to inject at.js in QA Mode, another Chrome tab must be open. This tab must be authenticated to the same Adobe Experience Cloud organization in which the activity was created.

**Terminology:**

* Canonical name: Visual Experience Composer — Acronym: VEC
* Canonical name: VEC Helper browser extension — variants: VEC Helper, VEC Helper extension, Target VEC Helper extension, legacy Target VEC Helper extension
* Canonical name: Enhanced Experience Composer — Acronym: EEC
* Canonical name: service worker — Acronym: SW
* Do not confuse: "legacy Target VEC Helper extension" ≠ "Visual Editing Helper extension"
* Do not confuse: "Inject Target Libraries" toggle ≠ "Cookies" toggle (the first injects at.js, the second adds the `SameSite=None` attribute browser fix)

**FAQ:**

* **Which browser needs the VEC Helper extension?** The extension is for Google Chrome. It is not necessary in Mozilla Firefox.
* **Why might a website not open reliably in the VEC?** The page lists these reasons: strict security policies, the website is in an iframe, at.js is not yet implemented, the QA or staging site is internal and not available outside the network, the website uses Service Workers, or the website is opened in Chrome 80 or later, which enforces the SameSite cookie policies.
* **Is the Inject Target Libraries flag on by default?** No. It is off by default. Turn it on to use the VEC on a site on which Target is not yet implemented.
* **Which version of at.js does the extension load?** The latest version of at.js that is available in the Target UI under Administration > Implementation.
* **Does the extension inject at.js with the Enhanced Experience Composer?** No. With the EEC, the extension does not inject at.js, but the SameSite cookie functionality remains. To inject at.js on the web page, turn off the EEC.
* **Is the legacy extension still supported by Chrome?** Starting in June 2024, Google disables extensions created with Manifest V2, including the extension documented on this page. Adobe recommends moving to the newer Visual Editing Helper extension as soon as feasible.

**Troubleshooting:**

* A website does not open reliably in the VEC: the page lists the possible reasons (see the FAQ), and states that the VEC displays a message that suggests installing the VEC Helper browser extension when a website fails to load in the VEC or when at.js is not yet implemented on the website.
* A page does not load inside the VEC because of the cached `X-Frame-Options` or CSP headers: a SW served the web page request from a cache, so the extension cannot fix the headers and the cookies. As a potential workaround, disable the Service Workers in the Chrome Developer Tools > Application tab, then enable the "Bypass for network" check box in the Service Workers section.

**Best practices:**

* Adobe recommends moving to the newer Visual Editing Helper extension as soon as feasible (recommendation).

**Related pages:**

* Newer extension: Visual Editing Helper extension (c-experiences/c-visual-experience-composer/r-troubleshoot-composer/visual-editing-helper-extension.md)
* SameSite cookie policies enforced by Chrome 80 or later, and the `SameSite=None` attribute browser fix: Google Chrome SameSite cookie policies (c-experiences/c-visual-experience-composer/r-troubleshoot-composer/issues-related-to-the-visual-experience-composer-vec-and-enhanced-experience-composer-eec.md)
* Customers who otherwise rely on the Enhanced Experience Composer for site-loading issues: Enhanced Experience Composer (administrating-target/visual-experience-composer-set-up.md)
* Mobile viewports, supported even without the Enhanced Experience Composer: mobile viewports (c-experiences/c-visual-experience-composer/mobile-viewports.md)
* Using the extension icon while in QA Mode: QA Mode (c-activities/c-activity-qa/activity-qa.md)

**Personas:**

* **marketer:** Can install the VEC Helper browser extension from the Chrome Web Store by selecting Add to Chrome > Add Extension, then select its icon in the Chrome toolbar while in the VEC or QA Mode. Can switch on the Inject Target Libraries toggle when the web page does not yet contain at.js, and the Cookies toggle to add the `SameSite=None` attribute browser fix automatically. The page states that starting in June 2024 Google disables extensions created with Manifest V2, including this one. Where: "Obtain and install the VEC Helper browser extension".

**Onboarding:**

* **Level:** Intermediate
* **First minimal step:** Go to the Adobe Target VEC Helper browser extension in the Chrome Web Store, then select Add to Chrome > Add Extension.
* **Success check:** The VEC displays messages when the extension is enabled and powers the loading, for example when it injects the at.js library or helps open the website reliably in the VEC.
* **Next:** Adobe recommends moving to this newer extension as soon as feasible, because the legacy extension was created with Manifest V2: Visual Editing Helper extension (c-experiences/c-visual-experience-composer/r-troubleshoot-composer/visual-editing-helper-extension.md)

+++

<!-- ai-section-version: 1 | source-hash: 44255e3f -->
