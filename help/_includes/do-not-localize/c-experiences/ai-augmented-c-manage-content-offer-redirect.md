---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** This page explains how to create redirect offers that guide browsers to a different page, and how to use them in activities with the Form-Based Experience Composer.

**Intents:**

* Create a redirect offer from the Code Offers page.
* Create a redirect offer using the Form-Based Experience Composer.
* Compare two completely different pages in an A/B test, with one experience pointing to the default page A and the other redirecting to page B.
* Propagate the URL parameters of the previous page to the redirected page.
* Use a redirect offer in an activity created in the Form-Based Experience Composer.

**Glossary:**

* **Redirect offer** *(product-specific)*: An offer configured to redirect the visitor to a different page. It executes JavaScript code to redirect the browser, using the `window.location.replace();` method, so the page the visitor is redirected from is not stored in the browser history.
* **Include all URL parameters** *(product-specific)*: An option that propagates all the URL parameters present on the previous page to the redirected page.
* **Pass mbox session ID** *(product-specific)*: An option that automatically includes the `sessionId` in the redirect. The `sessionId` matches the visitor's cookie so the visitor can continue to be tracked and the proper content is shown.
* **Form-Based Experience Composer** *(product-specific)*: A non-visual experience and offer creation interface that is useful in creating experiences for A/B Tests, Experience Targeting (XT), Automated Personalization (AP), and Recommendations activities when the Visual Experience Composer is not available or practical for use.

**Guardrails:**

* The redirect URL must be an absolute URL.
* Redirect offers result in an infinite loop if the redirect URL also qualifies the user for the same activity. To prevent this, add a query parameter to the redirect URL (for example, `?redirect=true`), then check in the activity audience or in the template rule that this query parameter is not present, so the user does not re-qualify for the activity after being redirected.
* Pass mbox session ID is required to redirect to a different domain. This option is required only when you are testing clicks from an email or clicks from one domain to another. With the 1st- & 3rd-party cookie setup, you do not need to pass the mbox session ID when crossing domains, because it is persistent on the 3rd-party cookie, so it is not necessary in the URL.

**Prerequisites and permissions:**

* For redirect offers in activities using Analytics as the reporting source (A4T), the implementation must meet certain minimum requirements.

**Applicability:**

* Applies: redirect offers can be created on the Offers > Code Offers page or in the Form-Based Experience Composer, and are applied using the Form-Based Experience Composer.
* Does not apply: you cannot create or apply redirect offers in the Visual Experience Composer (VEC), and you cannot use redirect offers in AJAX mboxes (`mboxUpdate`).

**Terminology:**

* Canonical name: Redirect offer
* Synonyms: "Form-Based Experience Composer" = "Forms-Based Experience Composer"
* Acronym: A4T (Analytics as the reporting source)
* Acronym: VEC (Visual Experience Composer)
* Acronym: XT (Experience Targeting)
* Acronym: AP (Automated Personalization)

**FAQ:**

* Can I create or apply a redirect offer in the Visual Experience Composer (VEC)? No, you cannot create or apply redirect offers in the Visual Experience Composer (VEC).
* Can I use a redirect offer in an AJAX mbox? No, you cannot use redirect offers in AJAX mboxes (`mboxUpdate`).
* Must the redirect URL be an absolute URL? Yes, the URL you specify for the redirect offer must be an absolute URL.
* Which offer type do I use to pass the referrer value of the landing page? Use an HTML offer rather than a redirect offer.
* Do I need to pass the mbox session ID when crossing domains with the 1st- & 3rd-party cookie setup? No, you do not need to pass the mbox session ID, because it is persistent on the 3rd-party cookie.

**Examples:**

* Include all URL parameters option: to redirect people directly from a men's page to a men's shirts category page while passing the dynamic parameters in the URL (used to track if people reached the site via email, banner ad, search ad, or organically), enable the option. The redirect offer on page `https://www.mycompany.com/mens.html?emailId=123` then automatically becomes `https://www.mycompany.com/mensShirts.html?emailId=123` when all you entered in the URL box was `https://www.mycompany.com/mensShirts.html`.
* A/B test of two different pages: set up an A/B Test activity with two experiences, one pointing to the default page A, and the other redirecting to page B using a redirect offer.

**Best practices:**

* Provide a descriptive name for the offer, which helps you and others quickly find the offer in the Assets library.
* Ask your implementation consultant before launching these tests.
* If you want to pass the referrer value of the landing page, use an HTML offer rather than a redirect offer.

**Related pages:**

* Creating a redirect offer or applying one in an activity, with detailed step-by-step instructions: Form-Based Experience Composer (c-experiences/form-experience-composer.md)
* Redirect offers in activities using Analytics as the reporting source (A4T), minimum requirements for the implementation: Analytics as the reporting source (c-integrating-target-with-mac/a4t/a4t.md)
* Redirect offers in activities using Analytics as the reporting source (A4T), important information to know: Redirect Offers - A4T FAQ (c-integrating-target-with-mac/a4t/r-a4t-faq/a4t-faq-redirect-offers.md)
* Setting up an experience that redirects: Redirect to a URL (c-experiences/c-visual-experience-composer/redirect-offer.md)
* Selecting the workspace when you have a Target Premium account: workspace (administrating-target/c-user-management/property-channel/properties-overview.md)
* Target Premium account when creating a redirect offer from the Code Offers page: Target Premium account (c-intro/intro.md)

**Personas:**

* **marketer:** Can specify an absolute URL for a redirect offer. Can add a query parameter such as `?redirect=true` to the redirect URL and check in the activity audience or in the template rule that it is not present. The page states that redirect offers result in an infinite loop if the redirect URL also qualifies the user for the same activity. Where: "Guardrails".

**Onboarding:**

* **Level:** Intermediate
* **First minimal step:** Select Offers, then the Code Offers tab, then select Create Offer > Redirect Offer.
* **Next:** Apply a redirect offer in an activity: Form-Based Experience Composer (c-experiences/form-experience-composer.md)

+++

<!-- ai-section-version: 1 | source-hash: 4090b95b -->
