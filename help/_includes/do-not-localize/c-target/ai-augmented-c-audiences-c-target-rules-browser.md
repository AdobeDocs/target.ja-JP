---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** The Browser category of the audience builder lets you target or exclude visitors by browser type, language or version, and the page explains how the iPad and iPhone attributes were updated.

**Intents:**

* Target only visitors who use a specific browser by using the pre-built audience.
* Create a customized browser audience rule that targets or excludes browser types, languages or versions.
* Exclude older versions of a browser, for example Internet Explorer version 11 or earlier.
* Target or exclude browsers set to specific languages.
* Replace `user.browserType` conditions for iPhone and iPad in legacy Target Classic audiences or in profile scripts.

**Glossary:**

* **Browser (audience builder category)** *(product-specific)*: The category that targets users who use a specific browser or specific browser options when they visit a page.
* **Pre-built audience** *(product-specific)*: Targets only visitors who use a specific browser; you select the browser from the drop-down list when setting up the activity.
* **Customized browser audience rule** *(product-specific)*: A customized audience that targets multiple browsers, or sets up rules or exclusions for specific browsers, browser versions or browser languages.
* **Type:** Option to target or exclude a certain browser; you select one or more browsers.
* **Language:** Option to target or exclude certain browsers that are set to use specific languages; you select one or more languages.
* **Version:** Option to target or exclude certain browser versions.
* **Operators:** Equals and Does not equal for Type and Language. Equals, Does not equal, Is greater than, Is greater than or equal to, Is less than and Is less than or equal to for Version.

**Guardrails:**

* Multiple browser options are connected with an OR.
* Only major versions can be entered in the Version text field. The specified version includes any minor version of that release.
* The browsers that can be targeted are Chrome, Firefox, Safari, Internet Explorer, Microsoft Edge, Opera, iPad and iPhone.
* The browser languages that can be targeted or excluded are English, French, German, Japanese, Korean, Portuguese, Russian, Spanish and Traditional Chinese.

**Terminology:**

* Canonical name: Browser category of the audience builder. Option names: Type, Language, Version.
* Do not confuse: "Pre-built audience" (targets only visitors who use a specific browser) ≠ "Customized browser audience rule" (targets multiple browsers, or sets up rules or exclusions for browsers, versions or languages).
* Do not confuse: "Equals" (targets the selected values) ≠ "Does not equal" (excludes the selected values).

**FAQ:**

* **Which browsers can be targeted?** Chrome, Firefox, Safari, Internet Explorer, Microsoft Edge, Opera, iPad and iPhone.
* **How do I target only one browser?** Use the pre-built audience and select the browser from the drop-down list when setting up the activity.
* **Can I enter a minor version?** Only major versions can be entered in the text field. The specified version includes any minor version of that release, so version 10 also includes visitors on version 10.1.
* **How are multiple browser options combined?** Multiple options are connected with an OR.
* **When is browser language more useful than geography?** The page states that including or excluding browser language can provide more accurate visitor targeting than targeting based on geography in cases where language is more important than location.
* **What replaces `user.browserType` for iPhone and iPad?** In legacy Target Classic audiences or in profile scripts, replace the `user.browserType` conditions with `profile.mobile.deviceVendor` and `profile.mobile.isMobilePhone` or `profile.mobile.isTablet` conditions, as listed on the page.

**Examples:**

* An audience that includes Microsoft Edge users on versions 91 or 92.
* If a page does not appear correctly in Internet Explorer version 11 or earlier, set up a rule where the browser type equals Internet Explorer and add a second rule where the version is less than or equal to 11.
* If an offer is available only in English, target browsers with their language set to English. If a page is not double-byte enabled, exclude browsers set to East Asian languages.
* For a Chrome extension, target only Chrome users with the pre-built audience.
* Profile script replacement for iPhone: replace `user.browserType=="iphone"` with `profile.mobile.deviceVendor == "Apple" && profile.mobile.isMobilePhone`.
* Profile script replacement for iPad: replace `user.browserType=="ipad"` with `profile.mobile.deviceVendor == "Apple" && profile.mobile.isTablet`.

**Personas:**

* **marketer:** Can use the pre-built audience to target only visitors who use a specific browser by selecting the browser from the drop-down list. Can also create a customized browser audience rule with the Type, Language or Version option and the Equals or Does not equal operators. Where: "Choose how to target browsers".
* **developer:** Can apply the changes the page lists when `user.browserType` is used in legacy Target Classic audiences or in profile scripts: for iPhone, `profile.mobile.deviceVendor == "Apple" && profile.mobile.isMobilePhone` replaces `user.browserType=="iphone"`. For iPad, `profile.mobile.deviceVendor == "Apple" && profile.mobile.isTablet` replaces `user.browserType=="ipad"`. Where: "Audiences created using profile scripts".

**Onboarding:**

* **Level:** Intermediate
* **First minimal step:** In the Target interface, select Audiences > Create Audience, name the audience and drag Browser into the audience builder pane.
* **Success check:** The page states that the pre-built audience targets the activity only to visitors who use the specified browser.

+++

<!-- ai-section-version: 1 | source-hash: b04eb0e1 -->
