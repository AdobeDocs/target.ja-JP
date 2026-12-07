---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** Experience preview URLs let you view the experiences of an Automated Personalization activity directly on your site, before the activity is live, for preview and QA purposes.

**Intents:**

* Generate experience preview URLs for an Automated Personalization activity.
* View an experience on your site before the activity is live.
* Share experiences with team members, including colleagues who do not have access to Adobe Target.
* QA experiences across browsers and environments without creating a separate QA activity.
* Generate new preview links after an experience is changed.

**Glossary:**

* **Experience preview URL** *(product-specific)*: A link that displays a particular experience of an activity on your site. It bypasses targeting to force viewing of that experience.
* **View Experience URLs** *(product-specific)*: The option, available from the three vertical dots on the activity Overview page, that opens the experience preview URLs.
* **Generate All** *(product-specific)*: The button that generates the preview links for the experiences.
* **Renew Links** *(product-specific)*: The option in the modal window that returns new links after you change an experience.
* **Visual Experience Composer (VEC)** *(product-specific)*: One of the two composers. The default URL specified for the activity is entered automatically and a link is generated for each experience.
* **Form-Based Experience Composer** *(product-specific)*: The other composer. No default URL is entered automatically, so you specify all URLs you want to preview as well as a name for each URL.

**Guardrails:**

* You can automatically generate a maximum of 300 experience URLs per activity (hard limit). After that, you must generate the URLs manually.
* Depending on the number of experiences, it can take up to five minutes to generate the URLs. If you close the dialog, the generated URLs are lost.
* The preview links are valid for two months. After this time, you must regenerate your preview URLs.
* You must regenerate the preview URLs any time an experience is changed.
* You cannot preview an experience that is in Draft status.
* Preview links open in new tabs and require that the pop-up blocker on your browser is disabled.
* You must share the links from the message in the modal window. Clicking a link and then copying the resulting URL from the page does not work, because that URL contains a parameter that only displays the page correctly when you access it from the link in the message.

**Terminology:**

* Canonical name: Experience preview URLs — variants: experience URLs, preview links
* Canonical name: Visual Experience Composer — Acronym: VEC

**FAQ:**

* **Does the activity have to be live to preview an experience?** No. The activity does not have to be live, and the experience preview URL is available whether the activity is active or inactive.
* **Are targeting and traffic division applied to the preview?** No. Experience preview URLs bypass targeting, the preview is not impacted by traffic division between experiences, and audience-level targeting does not affect the preview.
* **How do I share the preview with my team?** Copy the text in the modal window and email the whole text to your team.
* **Does viewing an experience with a preview URL affect reporting?** No. Reporting is not impacted by viewing experience preview URLs.
* **How long are the preview links valid?** The preview links are valid for two months, after which you must regenerate them.

**Troubleshooting:**

* You are not able to see the preview in the new tab (due to browser cache): try refreshing two or three times, or copy the link and open it in a new browser, a new session, or a private-browser mode.

**Related pages:**

* To create an Automated Personalization activity before generating preview URLs: Automated Personalization activity (c-activities/t-automated-personalization/create-ap-activity.md)
* To create experience preview URLs for other types of Target activities: Activity QA (c-activities/c-activity-qa/activity-qa.md)

**Personas:**

* **marketer:** Can generate experience preview URLs for an Automated Personalization activity, using View Experience URLs and Generate All, to view each experience on the site before the activity is live. Can share the links with team members, including colleagues who do not have access to Adobe Target, by copying the text in the modal window and emailing the whole text. Can select Renew Links to get new links after an experience changes. The page states that you can automatically generate a maximum of 300 experience URLs per activity and that the preview links are valid for two months. Where: "Considerations".

**Onboarding:**

* **Level:** Intermediate
* **First minimal step:** Create an Automated Personalization activity or open an existing one, then on the activity Overview page select the three vertical dots and select View Experience URLs.
* **Success check:** After you select Generate All and then an experience name, the page opens on your site and displays the activity.
* **Previous:** To create an Automated Personalization activity before generating preview URLs: Automated Personalization activity (c-activities/t-automated-personalization/create-ap-activity.md)
* **Next:** To create experience preview URLs for other types of Target activities, where the process is slightly different: Activity QA (c-activities/c-activity-qa/activity-qa.md)

+++

<!-- ai-section-version: 1 | source-hash: 48900e58 -->
