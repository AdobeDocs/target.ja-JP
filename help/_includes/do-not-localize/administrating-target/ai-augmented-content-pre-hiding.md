---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** Explains how content pre-hiding reduces flicker by hiding only the parts of the page that your Adobe Target activities personalize during page loading, using an account-level setting, the Content pre-hiding library on the page, and a per-activity option.

**Intents:**
* Enable content pre-hiding for the instance in Administration > Implementation.
* Update the Pre-hiding timeout in seconds.
* Download the Content pre-hiding library and add it to the page `<head>`.
* Enable or disable content pre-hiding for an individual activity in Goals & Settings.
* Understand how the rule set is built and kept aligned with the activities that are live.

**Glossary:**
* **Flicker:** the brief appearance of default content that is then replaced by personalized content from Adobe Target when a visitor loads a page.
* **Content pre-hiding** *(product-specific)*: hiding only the parts of the page that your activities personalize during page loading.
* **Rule set** *(product-specific)*: the list of selectors and regions that delivery may change, which Target builds from live activities.
* **Content pre-hiding library** *(product-specific)*: the file that you download and add to the page `<head>`; it fetches the rule set from the Adobe CDN and pre-hides matching elements only while personalized content is still loading.

**Prerequisites and permissions:**
* To enable content pre-hiding for the instance, you must be an **Administrator**.
* The Content pre-hiding library must be added to the `<head>` of all the pages where you run personalization activities, so that it loads before at.js or the Web SDK.
* Content pre-hiding must be enabled at the account level before you can disable it for individual activities.

**Applicability:**
* Does not apply: Form-Based Composer activities (not supported).

**Terminology:**
* Canonical name: Content pre-hiding — variants: pre-hiding
* Acronym: VEC (Visual Experience Composer)

**FAQ:**
* Is content pre-hiding on by default? No. It is off by default, and it is off for your instance until you enable it.
* Who can enable content pre-hiding for the instance? An Administrator.
* Where do I enable content pre-hiding for the instance? In Administration > Implementation, from the Content pre-hiding menu; then click Save.
* Where do I add the downloaded file? Add it to the page `<head>` so it loads before at.js or the Web SDK.
* Can I disable content pre-hiding for an individual activity? Yes, in Goals & Settings, but only if it is enabled at the account level.
* Do I need to edit my page code each time an activity goes live? No. After you save and as activities go live or are deactivated, the rule set is updated so pre-hiding stays aligned with what is actually delivering, without edits to your page code for each launch.

**Personas:**

* **admin:** Can enable content pre-hiding for the instance in Administration > Implementation, from the Content pre-hiding menu, then select Save. Can add the downloaded file to the page `<head>` so it loads before at.js or the Web SDK. Can disable content pre-hiding for an individual activity in Goals & Settings, but only if it is enabled at the account level. Where: "FAQ".

**Onboarding:**

* **Level:** Intermediate
* **First minimal step:** To enable content pre-hiding for the instance, you must be an Administrator. Select Administration > Implementation, then enable content pre-hiding from the Content pre-hiding menu and select Save.

+++

<!-- ai-section-version: 1 | source-hash: 04dab723 -->
