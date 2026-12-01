---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** This FAQ answers questions about using redirect offers when using Adobe Analytics as the reporting source for Adobe Target, known as Analytics for Adobe Target (A4T), including support, minimum requirements, the `adobe_mc_sdid` and `adobe_mc_ref` parameters, and discrepancies.

**Intents:**

* Find out whether A4T supports redirect offers with at.js and with the Platform Web SDK.
* Check the minimum requirements to use redirect offers with A4T.
* Understand the `adobe_mc_sdid` and `adobe_mc_ref` query string parameters added to redirect URLs.
* Reduce discrepancies in traffic distribution when using redirect offers in A4T activities.
* Resolve parameters that are stripped or double URL encoded.

**Glossary:**

* **`adobe_mc_sdid`** *(product-specific)*: the parameter that passes the Supplemental Data Id (SDID) and Experience Cloud Org Id from the default page to the new page. These IDs allow A4T to "stitch" together the Target request on the default page with the Analytic request on the new page.
* **`adobe_mc_ref`** *(product-specific)*: the parameter that passes the referring URL of the default page to the new page. When used with AppMeasurement.js version 2.1 (or later), Analytics uses this parameter value as the referring URL on the new page.

**Guardrails:**

* Custom/HTML redirect offers cannot be used for activities that use Analytics as the reporting source (A4T): a built-in redirect offer must be used. From the Target perspective, HTML offers are opaque, so Target cannot know that a particular piece of HTML contains JavaScript that instantiates a redirect. This applies to the Platform Web SDK as well.

**Prerequisites and permissions:**

* To use redirect offers in activities that use Analytics as the reporting source with at.js, the implementation must meet these minimum requirements:
  * Experience Cloud Visitor ID Service: visitorAPI.js version 2.3.0 or later.
  * Adobe Analytics: appMeasurement.js version 2.1.
  * Adobe Target: at.js version 1.6.2 or later.
* The three libraries must be included on both the page with the redirect offer and the page to which the visitor is redirected.

**Applicability:**

* Applies: A4T redirect offers when the implementation uses at.js.
* Applies: A4T redirect offers via the Platform Web SDK.
* Applies: the Visual Experience Composer (VEC) and the Form-Based Experience Composer, if built-in redirect offers are used.

**Terminology:**

* Canonical name: Analytics for Adobe Target (A4T) — variants: Analytics for Target, Adobe Analytics as the reporting source for Adobe Target
* Acronym: A4T (Analytics for Adobe Target)
* Acronym: VEC (Visual Experience Composer)
* Acronym: SDID (Supplemental Data Id)
* Platform Web SDK = Adobe Experience Platform Web SDK
* Visitor Id service = Experience Cloud Visitor ID Service

**FAQ:**

* **Does Analytics for Adobe Target (A4T) support redirect offers?** Yes, if your implementation uses at.js, and your implementation must meet the minimum requirements. A4T via the Platform Web SDK also supports redirect offers.
* **Are the Visual Experience Composer (VEC) and the Form-Based Experience Composer supported?** Yes, both composers are supported as long as you use the built-in redirect offers.
* **Can I use custom/HTML redirect offers?** No, you must use a built-in redirect offer for activities that use Analytics as the reporting source (A4T), and this is also the case with the Platform Web SDK.
* **Why must the referring URL be passed to the new page?** Previously, the Analytics request on the new page reported the first page as the referring URL, which caused inaccurate reporting in Analytics associated with the referring URLs (Marketing Channel reports, for example). With at.js version 0.9.6 (or later) and AppMeasurement.js 2.1 (or later), the Analytics request on the new page reports the original referring URL.
* **My web servers are stripping these parameters from my URLs, what should I do?** Work with your IT team to have the `adobe_mc_sdid` and `adobe_mc_ref` parameters allowlisted.

**Troubleshooting:**

* Higher degrees of variance in traffic distribution when using redirect offers in A4T activities: a limited number of customers have reported it. An incorrect order of Target and Analytics calls might be responsible. The Target call must precede the Analytics call on the source page (where redirect occurs) and on the destination page (where redirect ends). Ensure that you use redirect offers in A4T redirect activities.
* Page views on the original page and on the redirect page are sometimes counted: counting page views on both pages is not an issue when using at.js version 1.6.3 or later. A race condition affects only customers using earlier versions, where the Analytics call might fire before the redirect executes on the first page, which results in an extra page view on the first page. Upgrade at.js as necessary to ensure that you are running a supported version.
* The `adobe_mc_ref` and `adobe_mc_sdid` parameters are double URL encoded in my implementation: Target appends these parameters to the URL with values that are already URL encoded, and some customers might have load balancers or WEB servers that encode the query string parameters one more time. When the Visitor API tries to decode the `adobe_mc_sdid` value, it cannot extract the SDID value and generates a new SDID, which leads to incorrect SDID values sent to Target and Analytics and an uneven split for redirects in Analytics reports. Adobe recommends that you talk to your IT team to ensure that `adobe_mc_ref` and `adobe_mc_sdid` are allowlisted so that these values are not transformed in any way.

**Examples:**

* Referring URL (to show why the referring URL must be passed to the new page): a visitor clicks a link on `www.google.com` to your homepage (`www.mysite.com/index.html`) on which a redirect activity is live and is then redirected to a new page (`www.mysite.com/index2.html`). Previously, the Analytics request on the new page reported `www.mysite.com/index.html` as the referring URL. With at.js version 0.9.6 (or later) and AppMeasurement.js 2.1 (or later), it reports `www.google.com`.
* Expected format to pass the SDID in the URL (for hybrid apps or from one app to the website or one website to another): `adobe_mc_sdid=SDID=123|MCORGID=123456789@AdobeOrg|TS=1498569322`

**Best practices:**

* Recommendation: if there are multiple Target location requests on the source page (where the redirect occurs), Adobe recommends that you run the redirect activity on the first Target location request.
* Recommendation: using the form-based composer to build a redirect activity is recommended to increase the speed of the page redirect.
* Recommendation: creating a redirect offer for every experience, even the default experience, where the redirect would return the original page, is recommended. It ensures that if mis-counting occurs, it happens across all experiences, and that all experiences have the same conditions.
* Recommendation: redirect offers are recommended for temporary scenarios only, such as testing, and are not recommended for permanent scenarios, such as personalization. After you determine the "winner," you should remove the redirect to improve page-load performance.
* Recommendation: if you use a custom-coded redirect because you are not using A4T with your redirect activity, you have the Visitor Id service implemented and you do not want the parameters automatically added to your URLs, you might want to keep the `adobe_mc_ref` parameter in the URL in order to report the referrer information to Analytics correctly.

**Related pages:**

* For redirect offers in activities that use Analytics as the reporting source: redirect offers (c-experiences/c-manage-content/offer-redirect.md)
* For using the Visual Experience Composer with built-in redirect offers: Visual Experience Composer (c-experiences/c-visual-experience-composer/visual-experience-composer.md)
* For using the Form-Based Experience Composer with built-in redirect offers: Form-Based Experience Composer (c-experiences/form-experience-composer.md)
* For data discrepancies between A4T and Analytics: Expected data variances between Target and Analytics when using and not using A4T (c-integrating-target-with-mac/a4t/understanding-expected-data-variances.md)

**Personas:**

* **developer:** Can pass the adobe_mc_sdid parameter, which carries the Supplemental Data Id (SDID) and Experience Cloud Org Id from the default page to the new page, and the adobe_mc_ref parameter, which carries the referring URL of the default page. For hybrid apps, from one app to the website or from one website to another, the expected format to pass the sdid in the URL is, for example, `adobe_mc_sdid=SDID=123|MCORGID=123456789@AdobeOrg|TS=1498569322`. The page states that if you use your own custom redirect code in the VEC or Form-Based Composer, you must be sure to pass these parameters with your custom code. Where: "What are the new query string parameters added to the redirect URLs?".
* **marketer:** Can use both the Visual Experience Composer (VEC) and the Form-Based Experience Composer with redirect offers, as long as the built-in redirect offers are used. Where: "Are both the Visual Experience Composer (VEC) and Form-Based Experience Composer supported?".

**Onboarding:**

* **Level:** Intermediate, Experienced
* **First minimal step:** To use redirect offers in activities that use Analytics as the reporting source with at.js, your implementation must meet the minimum requirements (visitorAPI.js version 2.3.0 or later, appMeasurement.js version 2.1, at.js version 1.6.2 or later), and the three libraries must be included on both the page with the redirect offer and the page to which the visitor is redirected.

+++

<!-- ai-section-version: 1 | source-hash: a28e3563 -->
