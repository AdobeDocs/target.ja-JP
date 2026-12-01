---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** The page explains how to target or exclude visitors in Adobe Target based on their browser type, language, or version, either with a pre-built audience or with a customized Browser audience rule, and how the iPad and iPhone built-in audiences were updated and how to change profile scripts that use `user.browserType` to check for iPad or iPhone.

**Intents:**

* Target only visitors who use a specific browser with a pre-built audience.
* Create a customized audience that targets or excludes browsers by Type, Language, or Version.
* Exclude older versions of a browser with a rule on the browser type and a rule on the version.
* Find the UI settings that can be used going forward for the `Browser:iPad` and `Browser:iPhone` built-in audiences.
* Update profile scripts that use `user.browserType` to check for iPhone or iPad.

**Glossary:**

* **Pre-built Audience:** an audience used to target only visitors who use a specific browser to visit your site; the browser is selected from the drop-down list when setting up the activity. *(product-specific)*
* **Customized Browser Audience Rule:** a customized audience that lets you target multiple browsers, or set up rules or exclusions for specific browsers, browser versions, or browser languages. *(product-specific)*
* **Type, Language, Version:** the three options available after selecting Browser in the Audience Builder. *(product-specific)*
* **Built-in audiences:** audiences created using the Target UI, such as `Browser:iPad` and `Browser:iPhone`. *(product-specific)*
* **JavaScript audiences:** legacy audiences using Target expressions that were deprecated with the Target Classic UI; these audiences can be modified via API only. *(product-specific)*

**Guardrails:**

* Browsers that can be targeted: Chrome, Firefox, Safari, Internet Explorer, Microsoft Edge, Opera, iPad, iPhone.
* Browser languages that can be targeted or excluded: English, French, German, Japanese, Korean, Portuguese, Russian, Spanish, Traditional Chinese.
* Version: only major versions can be entered in the text field. The specified version includes any minor version of that release (for example, specifying version 10 also includes visitors on version 10.1).
* Type and Language: you can select one or more browsers or languages. For Type, Language, and Version, multiple options are connected with an OR.
* JavaScript audiences: customers must update these audiences only if continuing to use legacy audiences in activities.

**Applicability:**

* Starting with Target Standard/Premium 24.3.1 (March 4-6, 2024), this applies to the built-in audiences created using the Target UI, such as `Browser:iPad` and `Browser:iPhone`: they are updated to perform proper targeting for iPad and iPhone using `profile.mobile.deviceVendor`, `profile.mobile.isMobilePhone`, and `profile.mobile.isTablet`.

**Terminology:**

* Canonical name: Browser (the rule dragged into the Audience Builder to target on browser attributes).

**FAQ:**

* **How do I target only visitors who use a specific browser?** Use the pre-built audience and select the browser from the drop-down list when setting up your activity.
* **How do I target multiple browsers, or set up rules or exclusions for browser versions or languages?** Create a customized audience: click Audiences > Create Audience, drag and drop Browser into the Audience Builder, click Select, then select Type, Language, or Version.
* **How do I exclude browsers with Type or Language?** Choose does not equal, which excludes the selected browsers or browser languages. Equals targets them.
* **Which operators are available for Version?** Equals, Does not equal, Is greater than, Is greater than or equal to, Is less than, and Is less than or equal to.
* **Can I enter a minor version?** No, only major versions can be entered in the text field, and the specified version includes any minor version of that release.
* **Do I need to take action for the Browser:iPad and Browser:iPhone built-in audiences?** No, they are automatically moved over to the new Audience definition and require no action on the customers' side.

**Examples:**

* Audience that includes Microsoft Edge users on versions 91 or 92 (customized Browser audience rule).
* Language: if an offer is available only in English, you might target browsers with their language set to English; if your page is not double-byte enabled, you might exclude browsers set to East Asian languages.
* Version: if your page does not appear correctly in Internet Explorer version 11 or earlier, create an audience with a rule where the browser type equals Internet Explorer and a second rule where the version is less than or equal to 11, to exclude those versions.
* Pre-built audience: if you are offering a Chrome extension, you would target only Chrome users.
* UI settings that can be used going forward for built-in audiences:
  * Browser matches Apple: Mobile > Device Vendor matches Apple.
  * Browser matches tablet: Mobile > is Tablet > true.
  * Browser matches iPad: Mobile > Device Marketing Name matches iPad with an And container with Mobile > Is Tablet is true.
  * Browser matches iPhone: Mobile > Device Marketing Name matches iPhone with an And container with Mobile > Is Mobile Phone is true.
  * Browser does not match iPhone: Mobile > Device Vendor does not match Apple with an Or container with Mobile > Is Mobile Phone is false.
  * Browser does not match iPad: Mobile > Device Vendor does not match Apple with an Or container with Mobile > Is Tablet is false.
* Replacements in profile scripts or legacy Target Classic audiences that use `user.browserType`:
  * BrowserType is iPhone: replace `user.browserType=="iphone"` with `profile.mobile.deviceVendor == "Apple" && profile.mobile.isMobilePhone`.
  * BrowserType is not iPhone: replace `user.browserType!="iphone"` with `profile.mobile.deviceVendor != "Apple" || !profile.mobile.isMobilePhone`.
  * BrowserType is iPad: replace `user.browserType=="ipad"` with `profile.mobile.deviceVendor == "Apple" && profile.mobile.isTablet`.
  * BrowserType is not iPad: replace `user.browserType!="ipad"` with `profile.mobile.deviceVendor != "Apple" || !profile.mobile.isTablet`.

**Best practices:**

* Going forward, you should use the UI settings described on the page for the iPad and iPhone built-in audiences.
* If you use `user.browserType` in any profile scripts to check if it is an iPhone or iPad (for example, `user.browserType == 'iphone'` or `user.browserType != 'ipad'`), those profile scripts should be changed before April 30, 2024 to ensure that these audiences continue to function as expected.

**Related pages:**

* For the labels in the Target UI that will be changed in the future: Target release notes (current) (r-release-notes/release-notes.md)
* For targeting on any of several category attributes, including browser: target on any of several category attributes (c-target/c-audiences/c-target-rules/target-rules.md)

**Personas:**

* **marketer:** Can create a customized audience by selecting Audiences > Create Audience, dragging Browser into the Audience Builder, and selecting Type, Language, or Version. Can choose does not equal to exclude the selected browsers or browser languages, and equals to target them. Can use the Version operators Equals, Does not equal, Is greater than, Is greater than or equal to, Is less than, and Is less than or equal to. The page states that only major versions can be entered, and the specified version includes any minor version of that release. Where: "FAQ".
* **developer:** Can replace `user.browserType=="iphone"` with `profile.mobile.deviceVendor == "Apple" && profile.mobile.isMobilePhone` in profile scripts or legacy Target Classic audiences. Can replace `user.browserType!="iphone"` with `profile.mobile.deviceVendor != "Apple" || !profile.mobile.isMobilePhone`. Can replace `user.browserType=="ipad"` with `profile.mobile.deviceVendor == "Apple" && profile.mobile.isTablet`, and `user.browserType!="ipad"` with `profile.mobile.deviceVendor != "Apple" || !profile.mobile.isTablet`. Where: "Examples".

**Onboarding:**

* **Level:** Intermediate
* **First minimal step:** Select Audiences > Create Audience in the Target interface, name the audience, and drag Browser into the Audience Builder.
* **Next:** Target on other category attributes: target on any of several category attributes (c-target/c-audiences/c-target-rules/target-rules.md)

+++

<!-- ai-section-version: 1 | source-hash: 3797e096 -->
