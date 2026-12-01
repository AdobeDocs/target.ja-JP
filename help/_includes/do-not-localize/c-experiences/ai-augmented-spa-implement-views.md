---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** Install at.js 2.x and call `triggerView()` on the Views of a single page application so that marketers can use them in the Adobe Target Visual Experience Composer (VEC).

**Intents:**

* Install at.js 2.x by downloading it from the Target interface, in Administration > Implementation.
* Call the `triggerView()` function of at.js 2.x for each View, with the View name passed in as a parameter.
* Name a View so that it meets the rules for the `viewName` parameter.
* Control with the `page` option whether the call counts as an impression.
* Make the Views available to marketers, who then use them to run A/B and XT tests in the VEC.

**Glossary:**

* **View** *(product-specific)*: a View of the single page application, defined in the code of the SPA. The VEC detects only the Views that are defined in the code of the SPA.
* **at.js 2.x** *(product-specific)*: the version of at.js that was developed with SPAs in mind.
* **`triggerView()`** *(product-specific)*: the function of at.js 2.x called for each View, with the View name passed in as a parameter. The call allows marketers to design and run tests for those Views in the VEC. Its signature is `adobe.target.triggerView(viewName, options)`.
* **`viewName`** (String, required): any string that represents the View. This name displays in the Modifications panel of the VEC, where marketers create actions and run their A/B and XT activities.
* **`options`** (Object, optional): contains the `page` option.
* **`page`** (Boolean, optional): controls whether the call counts as an impression. TRUE (default): notifications are sent to the Edge servers to increment the impression count. FALSE: notifications are not sent to increment the impression count; use this value to re-render only a component of a page with an offer.

**Guardrails:**

* Earlier versions of at.js do not support Views and the VEC for SPAs.
* When `triggerView()` is not called for a View, the VEC does not detect that View, so marketers cannot use it in an A/B or XT test.
* The `viewName` must meet the following rules: it has no trailing spaces and is not empty; it is unique for all pages; it does not start or end with `/`; the same View is not triggered consecutively multiple times with the `{page: true}` option.
* The View name is generally extracted from the URL path, and "home" and "/home" are different View names.
* The Adobe Target extension for tags is not currently up to date or supported.

**Terminology:**

* Canonical name: Visual Experience Composer — Acronym: VEC.
* Canonical name: single page application — Acronym: SPA.

**FAQ:**

* **What does the VEC detect?** The VEC detects only the Views that are defined in the code of the SPA.
* **Which at.js version supports Views and the VEC for SPAs?** at.js 2.x. Earlier versions of at.js do not support them.
* **Where do I download at.js 2.x?** From the Target interface, in Administration > Implementation.
* **What happens when `triggerView()` is not called for a View?** The VEC does not detect that View, so marketers cannot use it in an A/B or XT test.
* **When is the impression count not incremented?** When the `page` option is FALSE, notifications are not sent to increment the impression count.
* **Who uses the Views after the setup?** Marketers, who use them to run A/B and XT tests in the VEC.

**Examples:**

* Home site (React, hypothetical e-commerce SPA): to run A/B tests on the whole home site, the View can be named "home", which is extracted from the URL.
* Product site (React, hypothetical e-commerce SPA): to personalize the second row of the product site, for example by changing the price label color to red after a visitor clicks Load more, the View is triggered when that button is clicked. The View name in the sample is 'PRODUCTS-PAGE-' followed by the page number.
* Checkout (React, hypothetical e-commerce SPA): to personalize content depending on the selected delivery preference, a View is created for each preference: "Normal Delivery" when Normal Delivery is selected, and "Express Delivery" when Express Delivery is selected.

**Related pages:**

* After the Views are implemented, to create activities for them as a marketer: Create activities in the VEC (c-experiences/spa-visual-experience-composer.md)

**Personas:**

* **developer:** Can download at.js 2.x from the Target interface, in Administration > Implementation, and call `adobe.target.triggerView(viewName, options)` for each View of the single page application. Can pass `viewName` (String, required) and the optional `page` option (Boolean, default TRUE) to control whether the call increments the impression count. Can set `page` to FALSE to re-render only a component of a page with an offer. The page states that earlier versions of at.js do not support Views, and that the VEC does not detect a View when `triggerView()` is not called for it. Where: "Call triggerView() on each View".

**Onboarding:**

* **Level:** Experienced
* **First minimal step:** Download at.js 2.x from the Target interface, in Administration > Implementation.
* **Success check:** After the Views are implemented, the View names display in the Modifications panel of the VEC, where marketers create actions and run their A/B and XT activities.
* **Next:** After the Views are implemented, to create activities for them as a marketer: Create activities in the VEC (c-experiences/spa-visual-experience-composer.md)

+++

<!-- ai-section-version: 1 | source-hash: 48614ddf -->
