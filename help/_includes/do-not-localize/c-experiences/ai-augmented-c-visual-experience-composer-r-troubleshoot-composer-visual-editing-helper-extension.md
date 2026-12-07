---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** The Adobe Experience Cloud Visual Editing Helper browser extension for Google Chrome loads websites reliably in the Adobe Target Visual Experience Composer (VEC), and the page explains why it is needed, what it does, and how to install and use it.

**Intents:**

* Understand why some websites do not open reliably in the VEC
* Understand what the Visual Editing Helper extension does and who benefits from it
* Install the extension from the Chrome Web Store and use it in the VEC or QA Mode
* Know when the extension injects at.js and when it does not
* Know what to do when the old extension is used again and Target fails to load the website
* Understand when the extension is active and what it does in Adobe products

**Glossary:**

* **Visual Editing Helper** *(product-specific)*: the Adobe Experience Cloud browser extension for Google Chrome that loads websites reliably in the Target VEC, which makes it faster to author and check web experiences
* **Visual Experience Composer (VEC)** *(product-specific)*: the Adobe Target tool in which web experiences are authored visually
* **Enhanced Experience Composer (EEC)** *(product-specific)*: one of the tools on which customers otherwise rely for site-loading issues, in place of the extension (the other being third-party extensions such as Requestly)
* **at.js**: the Target library that the extension can inject when a web page does not yet contain it; the extension loads the latest version available under Administration > Implementation in the Target UI, and at.js downloads the authoring libraries
* **QA Mode**: a mode in which the extension can be used to inject at.js; see Prerequisites and permissions for the condition
* **Iframe-busting headers**: headers such as `X-Frame-Options` and `Content-Security-Policy`, which the extension removes from the website implicitly
* **Startup cookie cleanup** *(experimental feature)*: a feature added in the January 17, 2026 changes that cleans unpartitioned cookies once per tab when authoring begins, instead of continuously
* **Target VEC Helper browser extension** *(product-specific)*: the previous extension, which the Visual Editing Helper replaces

**Guardrails:**

* With the Enhanced Experience Composer (EEC), the extension does not inject at.js; to inject at.js on the web page, turn off the EEC
* The extension activates only when the website is loaded inside an iFrame in Adobe products (Target, AJO); outside of this flow, it does not try to add, remove, or modify any headers, and it does not try to inject any code inside the website
* The extension has no conditional settings and handles all settings automatically, including the SameSite cookie settings

**Prerequisites and permissions:**

* Google Chrome, with the extension added from the Chrome Web Store (Add to Chrome > Add Extension)
* To inject at.js in QA Mode, another Chrome tab must be open and authenticated to the same Adobe Experience Cloud organization in which the activity was created
* Adobe requires downloading this new extension to continue authoring websites visually in Target, because Manifest V3 introduces security enhancements

**Terminology:**

* Canonical name: Visual Editing Helper — also written "Adobe Experience Cloud Visual Editing Helper browser extension" — variants: "the extension"
* Canonical name: Visual Experience Composer — Acronym: VEC
* Canonical name: Enhanced Experience Composer — Acronym: EEC
* Canonical name: Adobe Journey Optimizer — Acronym: AJO
* Do not confuse: "Visual Editing Helper" (the new extension) ≠ "Target VEC Helper browser extension" (the previous extension that it replaces)

**FAQ:**

* Q: Why do some websites not open reliably in the VEC?
  A: The website has strict security policies, the website is in an iframe, or the QA or staging site of the customer is internal and not available outside the network.
* Q: What does the extension do in the VEC?
  A: It removes iframe-busting headers, can inject at.js when the web page does not yet contain it, and supports mobile viewports even without the EEC. When a website is loaded inside an iFrame in Adobe products, it injects code bundled with the extension into the website and downloads helper files from the Adobe CDN to enable visual authoring.
* Q: Does the extension do anything outside of Target or AJO?
  A: No. It activates only when the website is loaded inside an iFrame in Adobe products (Target, AJO), and outside of this flow it does not try to add, remove, or modify any headers or inject any code.
* Q: Does the extension inject at.js when the EEC is used?
  A: No. The SameSite cookie functionality remains; to inject at.js on the web page, turn off the EEC.
* Q: Who benefits from the extension?
  A: New Target customers can experiment with Target before their IT developers implement it on the website, and partners who service the websites and Target accounts of multiple customers get one mechanism to support VEC loading, in place of multiple rules in third-party tools.
* Q: When does the VEC suggest installing the extension?
  A: When a website fails to load in the VEC, or when at.js or alloy.js is not yet implemented on the website.

**Troubleshooting:**

* The new extension was tried, the old extension is used again, and Target fails to load the website: the page says to clear all browser data and disable the new extension

**Related pages:**

* For the previous extension that the Visual Editing Helper replaces: Target VEC Helper browser extension (c-experiences/c-visual-experience-composer/r-troubleshoot-composer/vec-helper-browser-extension.md)
* For the alternative to the extension for site-loading issues, and the setting that controls whether at.js is injected: Enhanced Experience Composer (administrating-target/visual-experience-composer-set-up.md)
* For mobile viewports, which are supported even without the EEC: mobile viewports (c-experiences/c-visual-experience-composer/mobile-viewports.md)
* For injecting at.js in QA Mode: QA Mode (c-activities/c-activity-qa/activity-qa.md)
* For the `SameSite=None` attribute browser fix: Google Chrome SameSite cookie policies (c-experiences/c-visual-experience-composer/r-troubleshoot-composer/issues-related-to-the-visual-experience-composer-vec-and-enhanced-experience-composer-eec.md)

**Personas:**

* **marketer:** Can install the Visual Editing Helper extension from the Chrome Web Store by selecting Add to Chrome > Add Extension. The marketer can then open the VEC in Target and select the extension icon in the Chrome toolbar while in the VEC or QA Mode. The extension is enabled automatically and handles all settings, including the SameSite cookie settings. The page states that, to inject at.js in QA Mode, another Chrome tab must be open and authenticated to the same Adobe Experience Cloud organization in which the activity was created. Where: "Obtain and install the extension".

**Onboarding:**

* **Level:** Intermediate
* **First minimal step:** Go to the Adobe Experience Cloud Visual Editing Helper browser extension in the Chrome Web Store and select Add to Chrome > Add Extension.
* **Success check:** The extension is enabled automatically when a website is opened in the Target VEC to power authoring. Websites then load reliably in the VEC, including websites that block iframes or do not yet have at.js implemented.
* **Previous:** The previous Target VEC Helper browser extension is replaced by this extension: Target VEC Helper browser extension (c-experiences/c-visual-experience-composer/r-troubleshoot-composer/vec-helper-browser-extension.md)
* **Next:** Mobile viewports are supported even without the Enhanced Experience Composer (EEC): mobile viewports (c-experiences/c-visual-experience-composer/mobile-viewports.md); To use the extension to inject at.js in QA Mode: QA Mode (c-activities/c-activity-qa/activity-qa.md)

+++

<!-- ai-section-version: 1 | source-hash: 8a9a3f86 -->
