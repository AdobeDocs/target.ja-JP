---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** The Visual Editing Helper browser extension for Google Chrome loads websites reliably in the Adobe Target Visual Experience Composer (VEC), and this page explains why some websites do not open reliably, what the extension does, and how to obtain and install it.

**Intents:**

* Understand why a website might not open reliably in the VEC.
* Understand the benefits of the Visual Editing Helper extension.
* Obtain and install the extension in Chrome.
* Use the extension to inject at.js on a web page that does not yet contain it.
* Use mobile viewports without the Enhanced Experience Composer (EEC).
* Understand what the extension does when it is used inside or outside Adobe Target and Adobe Journey Optimizer (AJO).

**Glossary:**

* **Visual Editing Helper** *(product-specific)*: the Adobe Experience Cloud browser extension for Google Chrome that loads websites reliably in the Adobe Target VEC.
* **Iframe-busting headers** *(product-specific)*: headers such as `X-Frame-Options` and `Content-Security-Policy`, which the extension removes from the website implicitly.
* **Startup cookie cleanup** *(product-specific)*: an experimental feature that the extension adds and that cleans unpartitioned cookies once per tab when authoring begins, instead of continuously.

**Prerequisites and permissions:**

* To inject at.js in QA Mode with the extension, another Chrome tab must be open. This tab must be authenticated to the same Adobe Experience Cloud organization in which the activity was created.
* Manifest V3 introduces security enhancements, so Adobe requires downloading this new extension to continue authoring websites visually in Target.

**Applicability:**

* Applies to Google Chrome.
* Applies only when the website is loaded inside an iFrame in Adobe products (Target, AJO).
* With the Enhanced Experience Composer (EEC), the extension does not inject at.js, but the SameSite cookie functionality remains. To inject at.js on the web page, turn off the EEC.

**Terminology:**

* Canonical name: Visual Experience Composer
* Acronym: VEC (Visual Experience Composer)
* Acronym: EEC (Enhanced Experience Composer)
* Acronym: AJO (Adobe Journey Optimizer)
* Do not confuse: "Visual Editing Helper" extension ≠ "Target VEC Helper browser extension" (the new extension replaces the previous one)

**FAQ:**

* **Does the extension do anything when it is used outside of Adobe Target or Adobe Journey Optimizer (AJO)?** The extension activates only when the website is loaded inside an iFrame in Adobe products (Target, AJO). Outside of this flow, the extension does not try to add, remove, or modify any headers, and it does not try to inject any code inside the website.
* **What does the extension do when it is active in the Adobe Target VEC?** When a website is loaded inside an iFrame in Adobe products (Target, AJO), the extension injects code that is bundled with the extension into the website and downloads helper files from the Adobe CDN to enable visual authoring.
* **Which version of at.js does the extension load?** The extension loads the latest version of at.js that is available in the Target UI under Administration > Implementation, and at.js downloads the authoring libraries.
* **When does the VEC display messages that suggest installing the extension?** The VEC displays these messages when a website fails to load in the VEC, or when at.js or alloy.js is not yet implemented on the website.
* **Does the extension require conditional settings?** The extension has no conditional settings and handles all settings automatically, including the SameSite cookie settings.

**Troubleshooting:**

* A website might not open reliably in the VEC: the website has strict security policies, the website is in an iframe, or the QA or staging site of the customer is internal and not available outside the network. The extension solves these site-loading issues.
* The new extension was tried and the old extension is used again, but Target fails to load the website: clear all browser data and disable the new extension.

**Related pages:**

* Previous extension replaced by the Visual Editing Helper extension: Target VEC Helper browser extension (c-experiences/c-visual-experience-composer/r-troubleshoot-composer/vec-helper-browser-extension.md)
* Alternative to the extension for site-loading issues: Enhanced Experience Composer (administrating-target/visual-experience-composer-set-up.md)
* Mobile viewports supported even without the EEC: mobile viewports (c-experiences/c-visual-experience-composer/mobile-viewports.md)
* For more information on the `SameSite=None` attribute browser fix: Google Chrome SameSite cookie policies (c-experiences/c-visual-experience-composer/r-troubleshoot-composer/issues-related-to-the-visual-experience-composer-vec-and-enhanced-experience-composer-eec.md)
* Injecting at.js with the extension: QA Mode (c-activities/c-activity-qa/activity-qa.md)

**Personas:**

* **marketer:** Can obtain and install the Visual Editing Helper extension in Chrome to load websites reliably in the VEC, including websites that block iframes or do not yet have at.js implemented. The steps are to go to the Chrome Web Store, select Add to Chrome > Add Extension, open the VEC in Target, and, while in the VEC or QA Mode, select the extension icon in the Chrome toolbar. The page states that the extension is enabled automatically when a website is opened in the Target VEC and that it has no conditional settings. Where: "Obtain and install the extension".

**Onboarding:**

* **Level:** Intermediate
* **First minimal step:** Go to the Adobe Experience Cloud Visual Editing Helper browser extension in the Chrome Web Store.
* **Success check:** The extension is enabled automatically when a website is opened in the Target VEC to power authoring.
* **Previous:** The new extension replaces the previous extension: Target VEC Helper browser extension (c-experiences/c-visual-experience-composer/r-troubleshoot-composer/vec-helper-browser-extension.md)

+++

<!-- ai-section-version: 1 | source-hash: a61f9658 -->
