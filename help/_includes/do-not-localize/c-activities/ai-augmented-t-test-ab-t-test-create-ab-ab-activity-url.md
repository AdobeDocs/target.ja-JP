---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** The Activity URL of an A/B, Experience Targeting (XT), or Multivariate Test (MVT) activity determines the page used in the activity, and the page explains how to specify it, how to display a different page, and how to add rules for more pages or sections.

**Intents:**

* Specify the activity URL when creating an A/B, Experience Targeting (XT), or Multivariate Test (MVT) activity.
* Display a different page than the one specified in the Visual Experience Composer settings.
* Display a different page after the VEC opens, using the Page Delivery settings.
* Add rules for more pages or sections to an activity.
* Alter elements that contain JavaScript, such as rotating banners, in the VEC.

**Glossary:**

* **Activity URL** *(product-specific)*: The page that is used in the activity. This is the page that opens in the Visual Experience Composer (VEC) or in the Form-Based Experience Composer when the activity is designed in Adobe Target.
* **Additional rules** *(product-specific)*: Rules added in the Page Delivery settings for more pages or sections. They can be based on URL, Domain, Path, Hash (#) Fragment, Query, mbox Parameter, or Custom. They can be joined to the activity URL with AND or OR, and all rules you add are evaluated against each other with AND.

**Guardrails:**

* If you specify a URL for a site that does not include the Target at.js JavaScript library or Adobe Experience Platform Web SDK, you cannot select page elements.
* If you change the URL after making changes to a page for one or more experiences, the experience is reset using the new page and the changes you made are lost.

**Terminology:**

* Canonical name: Activity URL
* Acronym: XT (Experience Targeting)
* Acronym: MVT (Multivariate Test)
* Acronym: VEC (Visual Experience Composer)

**FAQ:**

* **How do I specify the activity URL?** When prompted during activity creation, type the complete URL (including `https://`), then click Create.
* **Does Target differentiate between the http and https URL protocols?** No. Target does not differentiate between URL protocols (http and https), so `http://www.adobe.com` and `https://www.adobe.com` both match.
* **Which page does the VEC open by default?** By default, the VEC or the Form-Based Experience Composer opens the page that is specified in your Visual Experience Composer settings, and you can specify a different page during activity creation.
* **How do I display a different page after the VEC opens?** On the Experiences page, click Configure at the top of the page, select Page Delivery, specify the URL in the URL field, then click Save when you have finished.
* **Can I alter elements that contain JavaScript, such as rotating banners, in the VEC?** By default, the VEC does not allow changes to elements containing JavaScript, but you can toggle off Render using JavaScript if you want to be able to alter those elements using the VEC.
* **How do I add more pages or sections to the activity?** Click Add Rule in the Page Delivery settings, then click Save when you have finished.

**Related pages:**

* Default page opened by the VEC or the Form-Based Experience Composer: Visual Experience Composer settings (administrating-target/visual-experience-composer-set-up.md)
* The composer in which the activity URL opens, alongside the VEC: Form-Based Experience Composer (c-experiences/form-experience-composer.md)

**Personas:**

* **marketer:** Can specify the activity URL when prompted during activity creation by typing the complete URL (including `https://`) and selecting Create. Can display a different page after the VEC opens by selecting Configure on the Experiences page, selecting Page Delivery, specifying the URL in the URL field and selecting Save. Can toggle off Render using JavaScript to alter elements containing JavaScript in the VEC. Can select Add Rule in the Page Delivery settings to add more pages or sections to the activity. Where: "FAQ".

**Onboarding:**

* **Level:** Beginner, Intermediate
* **First minimal step:** Type the complete URL (including `https://`) when prompted during activity creation, then select Create.

+++

<!-- ai-section-version: 1 | source-hash: 356c772f -->
