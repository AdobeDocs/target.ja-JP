---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** Activity QA lets you test an Adobe Target activity end to end with preview links that never change, optional audience targeting, and QA reporting kept separate from live activity data, and explains how to exit QA mode.

**Intents:**

* Access and share the QA URL of each experience of an activity before the activity goes live.
* Choose whether testers must qualify for the audience (Match audience rules to see experiences).
* Choose whether other live activities appear on the page (Show default content for all other activities).
* View the QA reports of an activity by selecting QA Mode Traffic from the Environment drop-down list.
* Exit Activity QA mode, depending on whether at.js 2.x, at.js 1.x or Adobe Experience Platform Web SDK is deployed.
* Find out why a QA URL or preview link does not work as expected.

**Glossary:**

* **Activity QA** *(product-specific)*: Functionality that lets you fully test Adobe Target activities before launching them live. It includes permanent links, optional audience targeting, separate QA reporting, preview with other activities, and full user journey.
* **QA URL / activity link URL** *(product-specific)*: Link that starts the user journey from the corresponding experience (Experience A, Experience B, and so forth). You share it with members of your organization for testing.
* **Match audience rules to see experiences** *(product-specific)*: Setting that chooses whether testers must qualify for the audience. On: testers must meet the targeting requirements to see the experiences. Off: the links show the experiences regardless of whether you qualify.
* **Show default content for all other activities** *(product-specific)*: Setting that chooses whether other live activities appear on the page. On: default content is shown for all other activities and the preview is shown in isolation. Off: normal priority rules apply if there are collisions with other live activities.
* **QA Mode Traffic** *(product-specific)*: Option of the Environment drop-down list in the Reports settings of the activity, used to see the reports generated from the activity link URLs.
* **Target QA bookmarklet** *(product-specific)*: Tool used to force yourself out of Activity QA mode.
* **`at_preview_token`**: Encrypted string, mandatory with no default value. An encrypted entity that contains the list of campaign IDs that can be executed in QA mode.
* **`at_preview_index`**: String, value empty. Format is `<campaignIndex>` or `<campaignIndex>_< experienceIndex>`; both indexes start with 1.
* **`at_preview_listed_activities_only`**: Boolean (true/false), default value false. If "true," all campaigns specified in the `at_preview_index` parameters are processed. If "false," all the campaigns from the page are processed, even if they were not specified in the preview token.
* **`at_preview_evaluate_as_true_audience_ids`**: String, value empty. Underscore-separated ("_") list of segment IDs that should always (at targeting and reporting level) be evaluated as "true" in the scope of the Target request.
* **`_AT_Debug`**: String with value Window or console. Console logging or new window.
* **`adobe_mc_ref`**: Passes the referring URL of the default page to the new page. When used with `AppMeasurement.js` version 2.1 (or later), Adobe Analytics uses this parameter value as the referring URL on the new page.
* **`adobe_mc_sdid`**: Passes the Supplemental Data Id and Experience Cloud Org Id from the default page to the new page, so that Analytics for Target (A4T) can "stitch" together the Target request on the default page with the Analytics request on the new page.

**Guardrails:**

* Only one URL is generated per experience, even if the experience spans multiple pages (template testing or multi-page testing).
* If you apply a different audience from the Audience Library instead of editing the activity, a new link is generated that you must share again.
* Activity QA does not display content for archived activities or activities that are past their end dates. If you deactivate an ended activity, you must save the activity again for Activity QA to work.
* In Auto-Allocate and Recommendations activities, the model is not affected by the visits captured in Activity QA.
* Activity QA mode persists until you exit it, and you must exit before you can view your site like a typical visitor.
* The QA report data is kept separate from production reporting (for non-A4T reporting).
* With Show default content for all other activities set to Off, metrics increment for the viewed activities, but only in the QA reporting environment.

**Applicability:**

* Activity QA applies to all Target activity types: A/B Test, Auto-Allocate, Auto-Target, Automated Personalization (AP), Experience Targeting (XT), Multivariate Test (MVT) and Recommendations. The page table shows QA mode supported for each of these with at.js 1.x, at.js 2.x and Platform Web SDK.
* Activity QA applies to activities with Analytics as the reporting source (A4T).
* Activity QA does not apply to activities imported into Target Standard/Premium (from Target Classic, for example): they do not support QA URLs.

**Terminology:**

* Canonical name: Activity QA — variants: Activity QA mode, QA mode
* Synonyms: "Target QA bookmarklet" = "QA Target bookmarklet"; "Platform Web SDK" = "Adobe Experience Platform Web SDK".
* Acronyms: Analytics for Target (A4T), Experience Targeting (XT), Automated Personalization (AP), Multivariate Test (MVT), Supplemental Data Id (SDID).

**FAQ:**

* **Where do I get the QA URLs of an activity?** From the Overview page of the activity, select Activity QA, then share the activity link URLs with members of your organization for testing.
* **Do QA links expire or need to be sent again after a change?** Links never expire, and changes to an activity or experience do not require you to resend them. If you apply a different audience from the Audience Library instead of editing the activity, a new link is generated that you must share again.
* **How do I exit Activity QA mode?** With at.js 2.x, use the Target QA bookmarklet. With at.js 1.x, use the bookmarklet or load a page with the `at_preview_token` parameter set to an empty value. With Platform Web SDK, load a page with the `at_qa_mode` parameter set to an empty value.
* **How long do I remain in Activity QA mode?** You remain in QA mode until your Target session expires or you force yourself out.
* **Can I test an activity without meeting its audience conditions?** Yes. Set Match audience rules to see experiences to off, and the links show the experiences regardless of whether you qualify. You can switch between the two settings at any time during QA.

**Troubleshooting:**

* **The QA URL does not work for an activity with a "URL is" condition.** If you specified "URL is" in the refinements in the Form-based Composer or the page delivery options in the Visual Experience Composer, the QA URL does not work, because Activity QA appends URL parameters. Click the QA URL to go to your site, remove the appended parameters from the URL, then load the new URL.
* **Activity QA mode does not persist across pages (at.js 1.x).** This happens if you use Safari or another browser that blocks third-party cookies, and the same is true if you have implemented CNAME. You must add the preview parameters to each URL you navigate to.
* **QA links are not generated for each combination of experience and audience.** If an activity uses multiple experience audiences (for example, a US and UK site in the same activity), only two QA links (Experience A and Experience B) are created, and users must qualify for the appropriate audience to see the page. A UK QA person cannot see the US site.
* **The Target QA Mode UI shows only the first URL of a multi-page activity.** To go to URL2 independently, copy all the URL parameters provided for URL1 and apply them to URL2 after placing a "?" as you see in URL1.
* **Preview links for saved activities do not load.** This might happen if there are too many saved activities in your account. Retry the preview links, and archive saved activities that are no longer actively used to prevent the issue from recurring.
* **The preview does not work (double-encoded preview parameters).** All `at_preview` parameters and values are already URL encoded, but some load balancers or web servers encode the query string parameters again, so Target cannot extract the correct token value when it decodes `at_preview_token`. Adobe recommends that you talk to your IT team to ensure that all preview parameters are allowlisted so that these values are not transformed in any way.

**Examples:**

* Exit with at.js 1.x: load `https://www.mysite.com/?at_preview_token=`.
* Exit with Adobe Experience Platform Web SDK: load `https://www.mysite.com/?at_qa_mode=`.

**Related pages:**

* Force yourself out of Activity QA mode (at.js 2.x, and at.js 1.x in addition to the parameter): Target QA bookmarklet (c-activities/c-activity-qa/activity-qa-bookmark.md)
* Collisions between the tested activity and other live activities with Show default content for all other activities set to Off: normal priority rules (c-activities/priority.md)
* Activities with Analytics as the reporting source: Analytics as the reporting source (c-integrating-target-with-mac/a4t/a4t.md)
* Activities with "URL is" specified in the refinements: refinements in the Form-based Composer (c-experiences/form-experience-composer.md)
* Activities with "URL is" specified in the page delivery options: page delivery options in the Visual Experience Composer (c-experiences/c-visual-experience-composer/viztarget-options.md)

**Personas:**

* **marketer:** Can open the Overview page of an activity, select Activity QA, and set Match audience rules to see experiences and Show default content for all other activities. Can select Done, share the QA URL of each experience, and view QA reports by selecting QA Mode Traffic from the Environment drop-down list. The page states that only one URL is generated per experience, even if the experience spans multiple pages. Where: "Access and share a QA URL".
* **developer:** Can use the URL parameters `at_preview_token`, `at_preview_index`, `at_preview_listed_activities_only`, `at_preview_evaluate_as_true_audience_ids`, `_AT_Debug`, `adobe_mc_ref` and `adobe_mc_sdid`, and can load a page with `at_preview_token` or `at_qa_mode` set to an empty value to exit QA mode. The page states that all `at_preview` parameters and values are already URL encoded, but some load balancers or web servers encode them again. Where: "Preview links that do not load".

**Onboarding:**

* **Level:** Intermediate
* **First minimal step:** From the Overview page of the activity, select Activity QA.
* **Success check:** Reports generated from the activity link URLs appear on the Reports page of the activity when QA Mode Traffic is selected from the Environment drop-down list.
* **Next:** To force yourself out of Activity QA mode: Target QA bookmarklet (c-activities/c-activity-qa/activity-qa-bookmark.md); For collisions with other live activities when Show default content for all other activities is set to Off: normal priority rules (c-activities/priority.md)

+++

<!-- ai-section-version: 1 | source-hash: 71afb22c -->
