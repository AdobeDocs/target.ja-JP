---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** Activity QA lets you fully test your Adobe Target activities before launching them live, with preview links that never change, optional audience targeting, and QA reporting that stays separate from live activity data.

**Intents:**

* Share permanent Activity QA links with team members to test each experience of an activity before it goes live.
* Choose whether testers must match the audience rules to see the experiences, or only check the look and feel of the activity.
* Choose whether default content is shown for all other activities on the page.
* Review the QA reports of an activity by selecting QA Mode Traffic in the Environment list.
* Exit Activity QA mode to view your site like a typical visitor.

**Glossary:**

* **Activity QA** *(product-specific)*: The Adobe Target functionality that lets you fully test activities before launching them live. It includes permanent links, optional audience targeting, separate QA reporting, preview with other activities, and full user journey.
* **Match audience rules to see experiences** *(product-specific)*: A setting. On, testers must meet the targeting requirements to see the experiences. Off, the links show the experiences regardless of whether you qualify.
* **Show default content for all other activities** *(product-specific)*: A setting. On, default content is shown for all other activities and the preview is shown in isolation, without considering the other live activities on the same page/Target request. Off, normal priority rules apply if there are collisions between the activity you are testing and other live activities.
* **QA Mode Traffic** *(product-specific)*: The option of the Environment drop-down list in the Reports settings of an activity that shows the reports generated from the activity link URLs.
* **`at_preview_token`**: Encrypted string, mandatory, no default value. An encrypted entity that contains the list of campaign IDs that can be executed in QA mode.
* **`at_preview_index`**: String, value: Empty. Its format is `<campaignIndex>` or `<campaignIndex>_<experienceIndex>`, and both indexes start with 1.
* **`at_preview_listed_activities_only`**: Boolean (true/false), default value: false. If true, all campaigns specified in the `at_preview_index` parameters are processed. If false, all the campaigns from the page are processed, even if they were not specified in the preview token.
* **`at_preview_evaluate_as_true_audience_ids`**: String, value: Empty. Underscore-separated list of segment IDs that should always (at targeting and reporting level) be evaluated as "true" in the scope of the Target request.
* **`_AT_Debug`**: Type String, value: Window or console. Description: console logging or new window.
* **`adobe_mc_ref`**: Passes the referring URL of the default page to the new page. When used with `AppMeasurement.js` version 2.1 (or later), Adobe Analytics uses this parameter value as the referring URL on the new page.
* **`adobe_mc_sdid`**: Passes the Supplemental Data Id (SDID) and Experience Cloud Org Id from the default page to the new page, so that Analytics for Target (A4T) can "stitch" together the Target request on the default page with the Analytics request on the new page.

**Guardrails:**

* Only one URL is generated per experience, even if the experience spans multiple pages (template testing or multi-page testing).
* If you apply a different audience from the Audience Library instead of editing the activity, a new link is generated that you must share again.
* If an activity uses multiple experience audiences (for example, a US and UK site included in the same activity), QA links are not generated for the combinations (Experience A/US Site, Experience A/UK Site, Experience B/US Site, Experience B/UK Site). Only two QA links (Experience A and Experience B) are created, and users must qualify for the appropriate audience to see the page. A UK QA person cannot see the US site.
* The Target QA Mode UI shows only the first URL of an experience in a multi-page activity. To go to URL2 independently, copy all the URL parameters provided for URL1 and apply them to URL2 after placing a "?" as you see in URL1.
* You must exit Activity QA mode before you can view your site like a typical visitor.
* In Auto-Allocate and Recommendations activities, the model is not affected by the visits captured in Activity QA.
* The QA report data is kept separate from production reporting (for non-A4T reporting).

**Applicability:**

* Applies: Activity QA is available for all Target activity types. Activity QA mode is supported with at.js 1.x, at.js 2.x, and Adobe Experience Platform Web SDK for A/B Test, Auto-Allocate, Auto-Target, Automated Personalization (AP), Experience Targeting (XT), Multivariate Test (MVT), and Recommendations.
* Applies: Activity QA URLs are available with activities with Analytics as the reporting source (A4T). Hits generated while performing QA flow to the same report suite where the activity data flows, even after the activity goes live.
* Applies: Activity QA mode persists across pages for at.js 2.x or later implementations.
* Does not apply: With at.js 1.x, Activity QA mode does not persist across pages if you use Safari or another browser that blocks third-party cookies, and the same is true if you have implemented CNAME. In these cases, you must add the preview parameters to each URL you navigate to.
* Does not apply: Activity QA does not display content for archived activities or activities that are past their end dates. If you deactivate an ended activity, you must save the activity again for Activity QA to work.
* Does not apply: Activities imported into Target Standard/Premium (from Target Classic, for example) do not support QA URLs.

**Terminology:**

* Canonical name: Activity QA — variants: Activity QA mode, QA mode
* Related terms: Activity QA links, QA URLs, activity link URLs (the links generated for each experience)
* Acronym: A4T (Analytics for Target)
* Acronym: XT (Experience Targeting)
* Acronym: AP (Automated Personalization)
* Acronym: MVT (Multivariate Test)

**FAQ:**

* **Do Activity QA links expire?** Links never expire, and changes to an activity or experience do not require you to resend them. However, if you apply a different audience from the Audience Library instead of editing the activity, a new link is generated that you must share again.
* **Can I test an activity without meeting its audience conditions?** Yes. Turn off Match audience rules to see experiences, and the links show the experiences regardless of whether you qualify. You can switch between the two settings at any time during QA.
* **Where do I see the reports generated from the activity link URLs?** On the Reports page of the activity, click the Settings icon, then select QA Mode Traffic from the Environment drop-down list.
* **How long do I remain in Activity QA mode?** After you browse a website in Activity QA, you remain in QA mode until your Target session expires or you force yourself out.
* **Is Activity QA mode supported for all activity types?** Activity QA is available for all Target activity types, and Activity QA mode is supported with at.js 1.x, at.js 2.x, and Adobe Experience Platform Web SDK. Activities imported into Target Standard/Premium (from Target Classic, for example) do not support QA URLs.

**Troubleshooting:**

* **Activity QA preview links for saved activities might not load if there are too many saved activities in your account.** Retry the preview links. To prevent this issue from recurring, archive saved activities that are no longer actively used.
* **The preview does not work (double-encoded preview parameters).** All `at_preview` parameters and values are already URL encoded, but some customers use load balancers or web servers that try to encode the query string parameters again. With this double encoding, Target cannot extract the correct token value when it tries to decode `at_preview_token`. Adobe recommends that you talk to your IT team to ensure that all preview parameters are allowlisted so that these values are not transformed in any way.
* **The QA URL does not work for activities with a "URL is" condition.** If you specified "URL is" while creating the activity in the refinements in the Form-based Composer or the page delivery options in the Visual Experience Composer, the QA URL does not work, because Activity QA appends URL parameters. To solve this issue, click the QA URL to go to your site, remove the appended parameters from the URL, then load the new URL.

**Examples:**

* With at.js 1.x, to manually force yourself out of Activity QA mode, load a page on your site with the `at_preview_token` parameter set to an empty value, for example `https://www.mysite.com/?at_preview_token=`.
* With Adobe Experience Platform Web SDK, to manually force yourself out of Activity QA mode, load a page on your site with the `at_qa_mode` parameter set to an empty value, for example `https://www.mysite.com/?at_qa_mode=`.

**Related pages:**

* To force yourself out of Activity QA mode: QA Target bookmarklet (c-activities/c-activity-qa/activity-qa-bookmark.md)
* When there are collisions between the activity you are testing and other live activities: normal priority rules (c-activities/priority.md)
* For activities with Analytics as the reporting source: Analytics as the reporting source (c-integrating-target-with-mac/a4t/a4t.md)
* When you specified "URL is" in the refinements while creating the activity in the Form-based Composer: refinements in the Form-based Composer (c-experiences/form-experience-composer.md)
* When you specified "URL is" in the page delivery options while creating the activity in the Visual Experience Composer: page delivery options in the Visual Experience Composer (c-experiences/c-visual-experience-composer/viztarget-options.md)

**Personas:**

* **marketer:** Can open Activity QA from the Overview page of an activity, set Match audience rules to see experiences and Show default content for all other activities, and share the activity link URLs with members of the organization. Can then select the Settings icon on the Reports page, then select QA Mode Traffic from the Environment drop-down list to see the reports generated from those URLs. The page states that only one URL is generated per experience, even if the experience spans multiple pages. Where: "Access and share a QA URL".
* **developer:** Can manually force yourself out of Activity QA mode by loading a page on the site with the at_preview_token parameter set to an empty value with at.js 1.x, or the at_qa_mode parameter set to an empty value with the Platform Web SDK. The page states that loading a page with an empty value does not remove the QA cookie when at.js 2.x is deployed. Where: "Exit Activity QA mode".

**Onboarding:**

* **Level:** Intermediate
* **First minimal step:** From the Overview page of the activity, select Activity QA.
* **Success check:** On the Reports page of the activity, select the Settings icon, then select QA Mode Traffic from the Environment drop-down list to see the reports generated from the activity link URLs.
* **Next:** To force yourself out of Activity QA mode: Target QA bookmarklet (c-activities/c-activity-qa/activity-qa-bookmark.md)

+++

<!-- ai-section-version: 1 | source-hash: 0bdf0745 -->
