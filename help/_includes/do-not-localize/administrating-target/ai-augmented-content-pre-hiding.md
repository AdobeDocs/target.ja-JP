---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** Content pre-hiding reduces flicker by hiding only the parts of the page that the activities personalize during page loading, and it is enabled for the account and then controlled for each activity.

**Intents:**

* Understand how content pre-hiding reduces flicker and empty screen time.
* Enable content pre-hiding for the account and set the Pre-hiding timeout.
* Download the Content pre-hiding library and add it to the page `<head>`.
* Opt an individual activity in or out of content pre-hiding in Goals & Settings.
* Identify which activity types content pre-hiding supports.

**Glossary:**

* **Flicker:** the visible switch when default content appears briefly and is then replaced by personalized content from Adobe Target.
* **Content pre-hiding** *(product-specific)*: the feature that manages flicker by hiding only the parts of the page that the activities personalize during page loading.
* **Rule set** *(product-specific)*: the list of the selectors and regions that delivery may change, built by Adobe Target from live activities.
* **Content pre-hiding library** *(product-specific)*: the library added to the page `<head>`; it fetches the rule set from the Adobe CDN on each page load and pre-hides the matching elements only while personalized content is still loading.
* **Pre-hiding timeout** *(product-specific)*: a setting in Administration > Implementation, expressed in seconds.
* **Visual Experience Composer (VEC)** and **Enhanced Experience Composer**: the activity types from which the rule set is built.

**Guardrails:**

* Content pre-hiding is off by default for the account and for the instance until it is enabled.
* The rule set is built from live Visual Experience Composer and Enhanced Experience Composer activities. Form-Based Composer activities, custom code, and redirect experiences are not supported.
* In Goals & Settings, Content pre-hiding can be disabled for an individual activity only if it is enabled at the account level.

**Prerequisites and permissions:**

* Only an Administrator can enable content pre-hiding for the instance.

**Terminology:**

* Canonical name: Content pre-hiding
* Acronym: VEC (Visual Experience Composer)
* Synonyms: "account" = "instance" (the page uses both words for the level at which content pre-hiding is enabled)
* Do not confuse: the account-level setting (Administration > Implementation, Content pre-hiding menu) ≠ the activity-level setting (Goals & Settings, Enable content pre-hiding option)

**FAQ:**

* **What does content pre-hiding do?** It hides only the parts of the page that the activities personalize during page loading, so customers see less flicker and less empty screen time.
* **Is content pre-hiding on by default?** No. It is off by default and is off for the instance until it is enabled.
* **Who can enable it for the account?** Only an Administrator can enable content pre-hiding for the instance.
* **Where do I place the downloaded file?** Add it to the page `<head>` so that it loads before at.js or the Web SDK.
* **Which activities are supported?** Live Visual Experience Composer and Enhanced Experience Composer activities. Form-Based Composer activities, custom code, and redirect experiences are not supported.
* **Do I need to edit the page code for each launch?** No. As activities go live or are deactivated, the rule set is updated without edits to the page code for each launch.

**Personas:**

* **admin:** Can enable content pre-hiding for the account in Administration > Implementation, update the Pre-hiding timeout in seconds, and select Save to apply the settings to the instance. Can select Download and add the file to the page `<head>` so that it loads before at.js or the Web SDK. The page states that only an Administrator can enable content pre-hiding for the instance. Where: "Enable content pre-hiding for the account".

**Onboarding:**

* **Level:** Intermediate
* **First minimal step:** In Target, select Administration > Implementation, and enable the Content pre-hiding option from the Content pre-hiding menu.
* **Success check:** The instance uses the saved content pre-hiding and timeout settings as the default for the activities that opt in.

+++

<!-- ai-section-version: 1 | source-hash: 7cf3afc5 -->
