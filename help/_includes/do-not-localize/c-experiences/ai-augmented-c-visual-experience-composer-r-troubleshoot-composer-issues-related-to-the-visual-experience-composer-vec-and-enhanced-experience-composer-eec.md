---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** This page explains how to resolve the issues that affect both the Visual Experience Composer (VEC) and the Enhanced Experience Composer (EEC) in Adobe Target.

**Intents:**

* Resolve display problems and other issues that sometimes occur in the VEC and the EEC under certain conditions.
* Determine which cookies are blocked by the Google Chrome SameSite cookie enforcement policies.
* Work around Content Security Policy (CSP) headers that block the Target libraries on the website.
* Edit experiences on an iFrame-busting site or on pages without the Target implementation.
* Fix bold and italic text styles that do not display, or text that disappears, in the VEC.

**Glossary:**

* **Enhanced Experience Composer (EEC)** *(product-specific)*: A composer that uses an Adobe-managed proxy to load the page for editing.

**Guardrails:**

* Under the Google Chrome SameSite cookie policies, the VEC cannot be used on password-protected pages of the site unless the VEC Helper extension is installed and enabled. The login cookies of the site are considered third-party cookies, so they are not sent with login requests inside the VEC editor in Browse mode. The only exception is when the login cookies already have the `SameSite=None` and `Secure` attributes set. This applies to all three Chrome releases listed on the page (Chrome 94, Chrome 91 and Chrome 80).
* Locally hosted pages and pages that are not accessible outside the network are not accessible to the Adobe proxy server and cannot be opened in the EEC. These pages might include staging URLs, User Acceptance Testing (UAT) URLs, or locally hosted pages.

**Terminology:**

* Canonical name: Visual Experience Composer
* Acronym: VEC (Visual Experience Composer)
* Canonical name: Enhanced Experience Composer
* Acronym: EEC (Enhanced Experience Composer)
* Acronym: CSP (Content Security Policy)

**FAQ:**

* Why does a spinner display instead of the page when a page is edited? This situation can happen if the URL contains a # character; switching to Browse mode in the VEC or EEC, then back to Compose mode, should make the spinner go away and the page load.
* How can experiences be edited on an iFrame-busting site or on pages without the Target implementation? Enable the Enhanced Experience Composer (EEC) in Administration > Visual Experience Composer by selecting the check box that enables it.
* Can the VEC be used on password-protected pages of the site? Under the Google Chrome SameSite cookie policies, not unless the VEC Helper extension is installed and enabled; the exception is when the login cookies already have the `SameSite=None` and `Secure` attributes set.
* Does Target support multi-level iframes? No; at.js interacts with the parent iframe only, and Target libraries do not interact with the child iframe.
* Why does changing one element on the page change multiple elements? If the same DOM element ID is used on multiple elements on the page, changing one of those elements changes all elements with that ID.

**Troubleshooting:**

* Google Chrome SameSite cookie policies, Chrome 80 and later: Target libraries cannot be downloaded while an activity is edited if they are not already on the site, because the download call is made from the customer domain to a secured Adobe domain and is rejected as unauthenticated.
* Google Chrome SameSite cookie policies, Chrome 80 and later: The EEC does not function, because it cannot set the SameSite attribute for cookies on the `adobemc.com` domain. Without this attribute, the browser rejects these cookies, causing the EEC to fail.
* Google Chrome SameSite cookie policies, Chrome 91 and later: the flags `#same-site-by-default-cookies` and `#cookies-without-same-site-must-be-secure` have been removed from `chrome://flags`. This behavior is now enabled by default. Chrome 94 and later: the command-line flag `--disable-features=SameSiteByDefaultCookies,CookiesWithoutSameSiteMustBeSecure` has been removed. To determine which cookies are blocked, use the Developer Tools in Chrome, open the Network tab and look for blocked cookies; the Has blocked cookies check box makes them easier to find.
* Content Security Policy (CSP) headers block the Target libraries on the website: The website loads but editing is prevented. Make sure that the Target libraries are not blocked. As a workaround, configure a Requestly rule to remove the CSP headers. A similar Requestly rule can be configured for any header that causes a resource to not load inside the VEC. Whenever headers need to be removed with Requestly, either add URL rules for the URL to open in the VEC, so that headers are removed for those URLs only, or enable the rule while editing in the VEC and disable the rule when the VEC is not in use.
* Multi-level iframes are not supported: Target does not support multi-level iframes. If the website loads an iframe that has a child iframe, at.js interacts with the parent iframe only, and Target libraries do not interact with the child iframe. As a workaround, add a page in the experience with the URL of the child iframe.
* Experiences cannot be edited on an iFrame-busting site or on pages without the Target implementation: Enable the Enhanced Experience Composer (EEC) by clicking Administration > Visual Experience Composer, then selecting the check box that enables it. The EEC uses an Adobe-managed proxy to load the page for editing. This proxy allows editing on iFrame-busting sites and on sites and pages where Adobe Target code has not yet been added; the activities do not deliver to the site until the code has been added. Some sites might not load through the EEC, in which case clearing the check box that enables the EEC loads the page through an iFrame.
* A spinner displays instead of the page when a page is edited: This situation can happen if the URL contains a # character. Switch to Browse mode in the VEC or EEC, then switch back to Compose mode; the spinner should go away and the page should load.
* The VEC or EEC appears broken or does not initialize when a saved activity is edited again: If the website has changed outside of the VEC after the experience was defined, the selectors on which actions were taken earlier cannot be found when the activity is opened for re-editing. The page appears broken, and no warning displays.
* Rotating banners and other content that contains JavaScript do not display in the VEC or EEC: By default, the VEC blocks JavaScript elements. Disabling JavaScript makes it possible to work with these elements. Depending on how the site is set up, some items might continue to display incorrectly or to remain unavailable.
* For Automated Personalization activities, image swapping appears broken in the VEC or EEC: Adding an image offer to a location takes the full dimension of the original image space in the VEC or EEC. On delivery, the image is not expanded and is shown as it is, so there is no impact on delivery.
* Changing one element on the page changes multiple elements: If the same DOM element ID is used on multiple elements on the page, changing one of those elements changes all elements with that ID. To prevent this, use an ID only once on each page, which is a standard HTML best practice.
* Bold and italic text styles do not display, or the text disappears, after applying Edit Text/Edit HTML or Change Text/Change HTML: When Edit Text/Edit HTML is used in the VEC for A/B Test or Experience Targeting activities, or Change Text/Change HTML is used for Automated Personalization or Multivariate Test activities, to make text bold or italic, the styles might not be applied on the page, or the text might disappear from the page in the VEC. This happens because the way that the rich-text editor applies these styles might interfere with the website markup. If this issue occurs, click the HTML button in the rich-text editor to enter source editing mode, find the styled text elements, and change `<strong>` elements to `<b>` for bold text and `<em>` elements to `<i>` for italic text.

**Related pages:**

* VEC cannot be used on password-protected pages unless the extension is installed and enabled: VEC Helper extension (c-experiences/c-visual-experience-composer/r-troubleshoot-composer/visual-editing-helper-extension.md)
* Content Security Policy (CSP) headers block the Target libraries, in addition to the information on the page: Adobe Target VEC Helper browser extension (c-experiences/c-visual-experience-composer/r-troubleshoot-composer/vec-helper-browser-extension.md)
* Changing one element on the page changes multiple elements: Page modification scenarios (c-experiences/c-visual-experience-composer/r-troubleshoot-composer/vec-scenarios.md)

**Personas:**

* **marketer:** Can enable the Enhanced Experience Composer by selecting Administration > Visual Experience Composer and then the check box that enables it, to edit experiences on an iFrame-busting site or on pages without the Target implementation. Can switch to Browse mode and back to Compose mode when a spinner displays instead of the page. Can select the HTML button in the rich-text editor and change `<strong>` elements to `<b>` and `<em>` elements to `<i>` when bold or italic styles do not display. Where: "Troubleshooting".
* **developer:** Can configure a Requestly rule to remove the CSP headers when Content Security Policy headers block the Target libraries, and can use the Network tab of the Developer Tools in Chrome to look for blocked cookies. Can use an ID only once on each page, so that changing one element does not change all elements with that ID. The page states that Target does not support multi-level iframes, and that, if the website loads an iframe that has a child iframe, at.js interacts with the parent iframe only. Where: "Troubleshooting".

**Onboarding:**

* **Level:** Intermediate, Experienced
* **First minimal step:** Select Administration > Visual Experience Composer, then select the check box that enables the Enhanced Experience Composer, to edit experiences on an iFrame-busting site or on pages without the Target implementation.
* **Next:** CSP headers block the libraries; the Chrome extension can be used in addition: Adobe Target VEC Helper browser extension (c-experiences/c-visual-experience-composer/r-troubleshoot-composer/vec-helper-browser-extension.md); Changing one element changes multiple elements on the page: Page modification scenarios (c-experiences/c-visual-experience-composer/r-troubleshoot-composer/vec-scenarios.md)

+++

<!-- ai-section-version: 1 | source-hash: f10e50fe -->
