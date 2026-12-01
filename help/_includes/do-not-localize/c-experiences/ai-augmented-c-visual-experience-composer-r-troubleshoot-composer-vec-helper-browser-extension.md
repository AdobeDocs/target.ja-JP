---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** The legacy Adobe Target VEC Helper browser extension for Google Chrome loads websites reliably in the Visual Experience Composer (VEC), and this page explains why some websites do not open reliably in the VEC and how to install and use the extension.

**Intents:**

* Understand why a website might not open reliably in the VEC.
* Understand how service workers affect the loading of a website in the VEC.
* Install the VEC Helper browser extension in Chrome.
* Use the Inject Target Libraries and Cookies toggles of the extension.
* Understand that the extension removes iframe-busting headers, supports mobile viewports even without the Enhanced Experience Composer (EEC), and lets new Target customers experiment with Target before their IT developers implement it on the website.
* Understand that partners who service the websites and Target accounts of multiple customers get one mechanism to support VEC loading, in place of multiple rules in third-party tools.

**Glossary:**

* **VEC Helper browser extension** *(product-specific)*: the legacy Adobe Target extension for Google Chrome that loads websites reliably in the VEC.
* **Service worker (SW)**: a web technology that a web page installs to intercept the requests for its domain.
* **Iframe-busting headers**: headers such as `X-Frame-Options` and `Content-Security-Policy`, which the extension removes from the website.

**Guardrails:**

* The legacy Target VEC Helper extension was created with Manifest V2. Google announced that it would stop allowing extensions created with Manifest V2 starting in June 2024, and starting in June 2024 Google disables extensions created with Manifest V2, including this extension.
* The VEC currently supports service workers only with limitations.
* The Inject Target Libraries flag in the extension is off by default and is a global setting, so it is enabled or disabled for all websites opened in the VEC.

**Prerequisites and permissions:**

* To use the extension to inject at.js in QA Mode, another Chrome tab must be open. This tab must be authenticated to the same Adobe Experience Cloud organization in which the activity was created.

**Applicability:**

* Applies: Google Chrome.
* Does not apply: the extension is not necessary in Mozilla Firefox.
* With the Enhanced Experience Composer (EEC), the extension does not inject at.js, but the SameSite cookie functionality remains. To inject at.js on the web page, turn off the EEC.

**Terminology:**

* Canonical name: VEC Helper browser extension
* Variants: "Target VEC Helper extension", "VEC Helper extension", "VEC Helper"
* Acronym: VEC (Visual Experience Composer)
* Acronym: SW (Service Worker)
* Acronym: EEC (Enhanced Experience Composer)

**FAQ:**

* Why might a website not open reliably in the VEC? The website has strict security policies, is in an iframe, does not yet have the at.js library implemented, is an internal QA or staging site that is not available outside the network, uses service workers, or is opened in Chrome 80 or later, which enforces the SameSite cookie policies.
* Is the VEC Helper browser extension necessary in Mozilla Firefox? No, the extension is not necessary in Mozilla Firefox.
* Which version of at.js does the extension load? The extension loads the latest version of at.js that is available in the Target UI under Administration > Implementation.
* What does the Cookies toggle do? Switching the Cookies toggle on adds the `SameSite=None` attribute browser fix automatically.
* In which cases does the VEC display messages about the extension? The VEC displays messages when a website fails to load in the VEC, when at.js is not yet implemented on the website (both messages suggest installing the extension), and when the extension is enabled and powers the loading.

**Troubleshooting:**

* A website might not open reliably in the VEC. Documented reasons: the website has strict security policies, the website is in an iframe, the at.js library is not yet implemented on the website, the QA or staging site of the customer is internal and not available outside the network, the website uses service workers, or the website is opened in Chrome 80 or later, which enforces the SameSite cookie policies. The VEC Helper browser extension for Chrome solves the site-loading issues for which customers otherwise rely on the Target Enhanced Experience Composer or on third-party extensions such as Requestly.
* The page does not load inside the VEC because of the cached `X-Frame-Options` or CSP headers. Cause: the Chrome extension APIs that intercept web requests do not receive the requests that a service worker has intercepted and handled, so when a service worker serves the web page request from a cache, the extension cannot fix the headers and the cookies. As a potential workaround, disable the Service Workers in the Chrome Developer Tools > Application tab, then enable the "Bypass for network" check box in the Service Workers section.
* With the Inject Target Libraries flag on, opening a website that already has at.js implemented displays a message that at.js is already loaded.

**Best practices:**

* Adobe recommends moving to the newer Visual Editing Helper extension as soon as feasible.

**Related pages:**

* Moving to the newer extension that Adobe recommends: Visual Editing Helper extension (c-experiences/c-visual-experience-composer/r-troubleshoot-composer/visual-editing-helper-extension.md)
* Chrome 80 or later enforcing the SameSite cookie policies, and the `SameSite=None` attribute browser fix: Google Chrome SameSite cookie policies (c-experiences/c-visual-experience-composer/r-troubleshoot-composer/issues-related-to-the-visual-experience-composer-vec-and-enhanced-experience-composer-eec.md)
* Site-loading issues for which customers otherwise rely on the Target Enhanced Experience Composer: Enhanced Experience Composer (administrating-target/visual-experience-composer-set-up.md)
* Mobile viewports supported even without the Enhanced Experience Composer (EEC): mobile viewports (c-experiences/c-visual-experience-composer/mobile-viewports.md)
* Using the extension while in the VEC or QA Mode: QA Mode (c-activities/c-activity-qa/activity-qa.md)

**Personas:**

* **marketer:** Can install the VEC Helper browser extension in Chrome from the Chrome Web Store with Add to Chrome > Add Extension. Can then open the VEC in Target and, while in the VEC or QA Mode, select the extension icon in the Chrome toolbar. Can switch the Inject Target Libraries toggle on if the web page does not yet contain the Target at.js library. Can switch the Cookies toggle on to add the SameSite=None attribute browser fix automatically. Where: "Obtain and install the VEC Helper browser extension".

**Onboarding:**

* **Level:** Intermediate
* **First minimal step:** Go to the Adobe Target VEC Helper browser extension in the Chrome Web Store, then select Add to Chrome > Add Extension.
* **Success check:** After the Inject Target Libraries toggle is switched on for a web page that does not yet contain the Target at.js library, the VEC Helper asks whether it should inject the Target libraries in the page to enable authoring.
* **Next:** Move to the newer extension that Adobe recommends: Visual Editing Helper extension (c-experiences/c-visual-experience-composer/r-troubleshoot-composer/visual-editing-helper-extension.md); More on the SameSite=None attribute browser fix: Google Chrome SameSite cookie policies (c-experiences/c-visual-experience-composer/r-troubleshoot-composer/issues-related-to-the-visual-experience-composer-vec-and-enhanced-experience-composer-eec.md)

+++

<!-- ai-section-version: 1 | source-hash: 5773aaf1 -->
