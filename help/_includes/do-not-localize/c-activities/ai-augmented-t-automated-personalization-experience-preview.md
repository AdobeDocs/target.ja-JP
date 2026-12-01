---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** Experience preview URLs can be generated for Target Automated Personalization activities to see experience content directly on your site before the activity is live, for preview and QA purposes.

**Intents:**

* Generate experience preview URLs for an Automated Personalization activity.
* Specify the URLs to preview when using the Visual Experience Composer (VEC) or the Form-Based Experience Composer.
* Share experiences with team members and QA experiences across browsers and environments.
* Regenerate preview links after an experience is changed.
* Find out how long preview links are valid and how many URLs can be generated automatically.

**Glossary:**

* **Experience preview URL** *(product-specific)*: a URL generated for an Automated Personalization activity that bypasses targeting to force viewing of a particular experience.

**Guardrails:**

* A maximum of 300 experience URLs per activity can be generated automatically (hard limit). After that, you must generate the URLs manually.
* The preview links generated are valid for two months. After this time, you must regenerate your preview URLs.
* You must regenerate the preview URLs any time an experience is changed.
* Depending on the number of experiences, it can take up to five minutes to generate the URLs. Do not close the dialog or the generated URLs are lost.
* You cannot preview an experience that is in Draft status.
* You must share the links from the message in the modal window to share the preview. Clicking a link and then copying the resulting URL from the page does not work, because the URL contains a parameter that only displays the page correctly when you access the page from the link in the message.

**Prerequisites and permissions:**

* Preview links open in new tabs and require that the pop-up blocker on your browser is disabled.

**Applicability:**

* Applies to Target Automated Personalization activities.
* Experience preview URLs can also be created for other types of Target activities, but the process is slightly different.

**Terminology:**

* Canonical name: Experience preview URLs
* Acronym: VEC (Visual Experience Composer)

**FAQ:**

* **Does the activity have to be live to preview an experience?** No. The experience preview URL is available whether the activity is active or inactive.
* **Do I have to be part of the targeted audience to preview an experience?** No. You can preview an experience even if you are not part of the targeted audience, because audience-level targeting does not affect the preview.
* **Is the experience preview URL impacted by traffic division between experiences?** No. The experience preview URL is not impacted by traffic division between experiences.
* **Is reporting impacted by viewing experience preview URLs?** No. Reporting is not impacted by viewing experience preview URLs.
* **Can I share experience preview URLs with colleagues who do not have access to Adobe Target?** Yes. You can share experience preview URLs with colleagues who do not have access to Adobe Target.
* **Which URLs do I specify in the Visual Experience Composer (VEC) and in the Form-Based Experience Composer?** With the VEC, the default URL you specified for the activity is entered automatically and a link is generated for each experience in your activity; you can change this URL and add others. With the Form-Based Experience Composer, no default URL is entered automatically, and you must specify all URLs you want to preview as well as a name for each URL.

**Troubleshooting:**

* **If you are not able to see the preview in the new tab**: the cause is the browser cache. Try refreshing two or three times, or copy the link and open it in a new browser, a new session, or in a private-browser mode.

**Examples:**

* Use experience preview URLs to share experiences with team members and to QA experiences across browsers and environments, without creating a separate QA activity. This is particularly useful if a site is complex, or if your security policies do not allow the site to be viewed in a simulator.
* Add multiple URLs when running a multi-page test or a template test and you want to preview the activity on more than one page.

**Related pages:**

* Creating an Automated Personalization activity before generating experience preview URLs: Automated Personalization activity (c-activities/t-automated-personalization/create-ap-activity.md)
* Creating experience preview URLs for other types of Target activities, where the process is slightly different: Activity QA (c-activities/c-activity-qa/activity-qa.md)

**Personas:**

* **marketer:** Can generate experience preview URLs for an Automated Personalization activity before it is live and share them with colleagues without Adobe Target access. The page states that you can automatically generate a maximum of 300 experience URLs per activity, and after that you must generate the URLs manually. Preview links are valid for two months. You cannot preview an experience that is in Draft status. Where: "Considerations".

**Onboarding:**

* **Level:** Intermediate
* **First minimal step:** Open the Automated Personalization activity, then on the Overview page select the three vertical dots and select View Experience URLs.

+++

<!-- ai-section-version: 1 | source-hash: a734a729 -->
