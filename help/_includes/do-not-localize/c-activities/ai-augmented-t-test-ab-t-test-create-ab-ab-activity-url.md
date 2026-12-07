---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** The Activity URL determines the page used in an A/B, Experience Targeting (XT), or Multivariate Test (MVT) activity, and the page explains how to specify it, display a different page, and add rules for more pages or sections.

**Intents:**

* Specify the activity URL when prompted during activity creation.
* Display a different page after the VEC opens.
* Add rules for more pages or sections to the activity.
* See what an additional rule can be based on.

**Glossary:**

* **Activity URL** *(product-specific)*: the page that is used in the activity. It is the page that opens in the Visual Experience Composer (VEC) or in the Form-Based Experience Composer when the activity is designed in Adobe Target.
* **Visual Experience Composer (VEC)** *(product-specific)*: a composer in which the activity URL page opens.
* **Form-Based Experience Composer** *(product-specific)*: a composer in which the activity URL page opens.
* **Page Delivery** *(product-specific)*: the settings, reached from Configure on the Experiences page, where you specify a different URL in the URL field and where you add rules.
* **Render using JavaScript** *(product-specific)*: a setting that you can toggle off to be able to alter elements containing JavaScript, such as rotating banners, using the VEC.
* **Add Rule** *(product-specific)*: the option in the Page Delivery settings that adds more pages or sections to the activity.

**Guardrails:**

* If you specify a URL for a site that does not include the Target at.js JavaScript library or Adobe Experience Platform Web SDK, you cannot select page elements.
* If you change the URL after making changes to a page for one or more experiences, the experience is reset using the new page and the changes you made are lost.

**Terminology:**

* Canonical name: Activity URL (the page also uses "activity URL").
* Canonical name: Adobe Target — Acronym: AT — variant: Target.
* Canonical name: Visual Experience Composer — Acronym: VEC.
* Canonical name: Experience Targeting — Acronym: XT.
* Canonical name: Multivariate Test — Acronym: MVT.

**FAQ:**

* **How do I specify the activity URL?** When prompted during activity creation, type the complete URL, including `https://`, then select Create.
* **Does Target differentiate between http and https?** No. Target does not differentiate between URL protocols, so `http://www.adobe.com` and `https://www.adobe.com` both match.
* **Which page does the VEC open by default?** By default, the VEC or the Form-Based Experience Composer opens the page that is specified in your Visual Experience Composer settings. You can specify a different page during activity creation.
* **Can I display a different page after the VEC opens?** Yes. On the Experiences page, select Configure at the top of the page, then select Page Delivery, specify the URL in the URL field, and select Save.
* **What happens to my changes if I change the URL?** If you change the URL after making changes to a page for one or more experiences, the experience is reset using the new page and the changes you made are lost.
* **What can additional rules be based on?** URL, Domain, Path, Hash (#) Fragment, Query, mbox Parameter, or Custom.

**Related pages:**

* Default page opened by the VEC or the Form-Based Experience Composer, set in your settings: Visual Experience Composer settings (administrating-target/visual-experience-composer-set-up.md)

**Personas:**

* **marketer:** Can specify the activity URL during activity creation by typing the complete URL, including `https://`, and selecting Create. Can display a different page by selecting Configure, then Page Delivery, and specifying the URL in the URL field. Can select Add Rule in the Page Delivery settings to add more pages or sections. The page states that if you change the URL after making changes to a page for one or more experiences, the experience is reset and the changes are lost. Where: "Display a different page".

**Onboarding:**

* **Level:** Beginner, Intermediate
* **First minimal step:** When prompted during activity creation, type the complete activity URL, including `https://`, then select Create.

+++

<!-- ai-section-version: 1 | source-hash: 93a86eac -->
