---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** This FAQ answers questions about using redirect offers in activities that use Analytics as the reporting source (A4T), covering the requirements, the redirect URL parameters (`adobe_mc_sdid` and `adobe_mc_ref`) and data discrepancies.

**Intents:**
* Find out which implementations, composers and redirect offer types are supported with A4T.
* Check the minimum library versions needed for redirect offers with A4T.
* Understand what the `adobe_mc_sdid` and `adobe_mc_ref` parameters do and when they must be passed.
* Resolve problems caused by web servers or load balancers that strip or double encode the parameters.
* Reduce discrepancies in traffic distribution and page view counts with redirect offers in A4T activities.

**Glossary:**
* **A4T (Analytics for Target)** *(product-specific)*: activities that use Analytics as the reporting source.
* **Redirect offer** *(product-specific)*: an offer used in a redirect activity, which redirects the visitor to a new page. A built-in redirect offer is the type created in the Visual Experience Composer or the Form-Based Experience Composer.
* **`adobe_mc_sdid`**: query string parameter that passes the Supplemental Data Id (SDID) and the Experience Cloud Org Id from the default page to the new page, so that A4T can "stitch" together the Target request on the default page with the Analytics request on the new page.
* **`adobe_mc_ref`**: query string parameter that passes the referring URL of the default page to the new page. With AppMeasurement.js version 2.1 (or later), Analytics uses its value as the referring URL on the new page.
* **VEC**: Visual Experience Composer.
* **Form-Based Experience Composer**: composer that is supported for redirect offers with A4T.

**Guardrails:**
* A built-in redirect offer must be used for activities that use Analytics as the reporting source (A4T). This applies to at.js and to the Platform Web SDK.
* Custom or HTML redirect offers are not supported for A4T: from the Target perspective, HTML offers are opaque, and Target cannot know that a particular piece of HTML contains JavaScript that instantiates a redirect.
* When custom code is used for the redirect, in the VEC or the Form-Based Experience Composer, the `adobe_mc_sdid` and `adobe_mc_ref` parameters must be populated by the custom code.
* The Target call must precede the Analytics call on the source page (where the redirect occurs) and on the destination page (where the redirect ends).

**Prerequisites and permissions:**
* Experience Cloud Visitor ID Service: visitorAPI.js version 2.3.0 or later.
* Adobe Analytics: appMeasurement.js version 2.1.
* Adobe Target: at.js version 1.6.2 or later.
* The three libraries must be included on both the page with the redirect offer and the page to which the visitor is redirected.

**Applicability:**
* at.js: applies, if the implementation meets the minimum requirements.
* Adobe Experience Platform Web SDK: applies. A4T via the Platform Web SDK supports redirect offers.
* Visual Experience Composer and Form-Based Experience Composer: apply, with at.js and with the Platform Web SDK, as long as the built-in redirect offers are used.

**Terminology:**
* Canonical name: Analytics for Target (A4T) — Acronym: A4T — variants: Analytics for Adobe Target.
* Canonical name: Adobe Experience Platform Web SDK — variants: Platform Web SDK.
* Canonical name: Visual Experience Composer — Acronym: VEC.
* Canonical name: Supplemental Data Id — Acronym: SDID.
* Do not confuse: "built-in redirect offer" ≠ "custom or HTML redirect offer" (only the built-in one is supported for A4T).

**FAQ:**
* Does A4T support redirect offers? Yes, with at.js (if the minimum requirements are met) and with the Platform Web SDK.
* Are the Visual Experience Composer and the Form-Based Experience Composer supported? Yes, with at.js and with the Platform Web SDK, as long as the built-in redirect offers are used.
* Can custom or HTML redirect offers be used with A4T? No, a built-in redirect offer must be used.
* Are the redirect URL parameters added automatically? Yes, when the built-in redirect offers in the VEC and the Form-Based Experience Composer are used and the Visitor Id service is implemented on the page. With custom redirect code, the parameters must be passed with the custom code.
* How do I redirect without A4T and without the extra parameters? Use a custom-coded redirect if A4T is not used with the redirect activity, the Visitor Id service is implemented, and the parameters must not be automatically added to the URLs.
* Are data discrepancies between A4T and Analytics expected? Some data discrepancies are expected.

**Troubleshooting:**
* Web servers stripping the parameters from the URLs: work with the IT team to have the `adobe_mc_sdid` and `adobe_mc_ref` parameters allowlisted.
* Double URL encoding of `adobe_mc_ref` and `adobe_mc_sdid`: the values appended by Target are already URL encoded, and some load balancers or web servers encode the query string parameters one more time. The Visitor API then cannot extract the SDID value and generates a new SDID, which leads to incorrect SDID values sent to Target and Analytics and to an uneven split for redirects in Analytics reports. Adobe recommends talking to the IT team to ensure that the two parameters are allowlisted so that the values are not transformed in any way.
* Higher degrees of variance in traffic distribution with redirect offers in A4T activities (reported by a limited number of customers): an incorrect order of Target and Analytics calls might be responsible. Make sure that redirect offers are used in A4T redirect activities.
* Page views counted on the original page and on the redirect page: with a version of at.js earlier than 1.6.3 that is not supported, a race condition can cause the Analytics call to fire before the redirect executes on the first page, which results in an extra page view on the first page. Upgrade at.js as necessary to ensure that a supported version is running.

**Examples:**
* Referring URL: a visitor clicks a link on www.google.com to the homepage of a site (www.mysite.com/index.html) on which a redirect activity is live, and is redirected to a new page (www.mysite.com/index2.html). Previously, the Analytics request on the new page reported www.mysite.com/index.html as the referring URL, which caused inaccurate reporting associated with referring URLs (Marketing Channel reports, for example). With at.js version 0.9.6 (or later) and AppMeasurement.js 2.1 (or later), it reports www.google.com.
* Expected format to pass the SDID in the URL (for hybrid apps or from one app to the website or one website to another): `adobe_mc_sdid=SDID=123|MCORGID=123456789@AdobeOrg|TS=1498569322`.

**Best practices:**
* Keep the `adobe_mc_ref` parameter in the URL, in a custom-coded redirect without A4T, to report the referrer information to Analytics correctly.
* If there are multiple Target location requests on the source page, Adobe recommends running the redirect activity on the first Target location request. This reduces the chances of activity qualifications happening on other location requests and getting counted in the report.
* Use the Form-Based Experience Composer to build a redirect activity, to increase the speed of the page redirect.
* Create a redirect offer for every experience, even the default experience, so that if miscounting occurs, it happens across all experiences and puts the same conditions on all experiences.
* Use redirect offers for temporary scenarios only, such as testing. Redirect offers are not recommended for permanent scenarios, such as personalization. After the "winner" is determined, remove the redirect to improve page-load performance.

**Related pages:**
* To create redirect offers: redirect offers (c-experiences/c-manage-content/offer-redirect.md)
* For the composer that supports built-in redirect offers: Visual Experience Composer (c-experiences/c-visual-experience-composer/visual-experience-composer.md)
* For the other composer that supports built-in redirect offers: Form-Based Experience Composer (c-experiences/form-experience-composer.md)
* For expected data discrepancies between A4T and Analytics: Expected data variances between Target and Analytics when using and not using A4T (c-integrating-target-with-mac/a4t/understanding-expected-data-variances.md)

**Personas:**

* **developer:** Can check the minimum requirements for redirect offers with A4T: visitorAPI.js version 2.3.0 or later, appMeasurement.js version 2.1 and at.js version 1.6.2 or later. The page states that the three libraries must be included on both the page with the redirect offer and the redirect destination page. The page also states that the `adobe_mc_sdid` and `adobe_mc_ref` parameters must be populated by the custom code when custom code is used for the redirect, and that the Target call must precede the Analytics call on the source page and on the destination page. Where: "Redirect URL parameters".
* **marketer:** Can use built-in redirect offers in the Visual Experience Composer and the Form-Based Experience Composer, with at.js and with the Platform Web SDK, for activities that use Analytics as the reporting source (A4T). Can create a redirect offer for every experience, even the default experience, and use the Form-Based Experience Composer to build a redirect activity. The page states that a built-in redirect offer must be used for A4T, and that redirect offers are recommended for temporary scenarios only, such as testing. Where: "Support and requirements".

**Onboarding:**

* **Level:** Intermediate, Experienced
* **First minimal step:** Use a built-in redirect offer, created in the Visual Experience Composer or the Form-Based Experience Composer, for the activity that uses Analytics as the reporting source (A4T).
* **Previous:** To create redirect offers: redirect offers (c-experiences/c-manage-content/offer-redirect.md)
* **Next:** For expected data discrepancies between A4T and Analytics: Expected data variances between Target and Analytics when using and not using A4T (c-integrating-target-with-mac/a4t/understanding-expected-data-variances.md)

+++

<!-- ai-section-version: 1 | source-hash: 7c98aa5b -->
