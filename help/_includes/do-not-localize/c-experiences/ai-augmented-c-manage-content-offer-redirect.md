---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** A redirect offer sends visitors to a different page instead of changing pieces of content within a page, and this page explains how to create one and how to apply it in activities.

**Intents:**

* Understand when a redirect offer suits the comparison of two completely different pages in an A/B test.
* Choose the redirect URL and the options of a redirect offer.
* Create a redirect offer from the Code Offers page.
* Create a redirect offer in the Form-Based Experience Composer.
* Apply a redirect offer in an activity with the Change Redirect Offer option.

**Glossary:**

* **Redirect offer** *(product-specific)*: An offer that runs JavaScript code that redirects the browser to a different page. The code uses the `window.location.replace();` method, so the page that the visitor is redirected from is not stored in the browser history.
* **Form-Based Experience Composer** *(product-specific)*: A non-visual interface for creating experiences and offers, used to apply redirect offers in activities.
* **Include all URL parameters** *(product-specific)*: A redirect offer option that propagates all the URL parameters present on the previous page to the redirected page.
* **Pass mbox session ID** *(product-specific)*: A redirect offer option that includes the `sessionId` automatically in the redirect. The `sessionId` matches the cookie of the visitor, so the visitor continues to be tracked and the proper content is shown.

**Guardrails:**

* Consult the implementation consultant before launching tests that use redirect offers.
* The redirect URL must be an absolute URL.
* A redirect offer causes an infinite loop if the redirect URL also qualifies the visitor for the same activity. To prevent the loop, add a query parameter to the redirect URL (for example, `?redirect=true`), then check in the activity audience or in the template rule that this parameter is not present.
* The Pass mbox session ID option is required to redirect to a different domain, but only when testing clicks from an email or clicks from one domain to another.
* With the first-party and third-party cookie setup, the mbox session ID does not need to be passed when crossing domains.
* Redirect offers in activities that use Analytics as the reporting source (A4T) require an implementation that meets minimum requirements, and further important information applies.

**Applicability:**

* Redirect offers can be created on the Offers > Code Offers page or in the Form-Based Experience Composer.
* Redirect offers cannot be created or applied in the Visual Experience Composer (VEC).
* Redirect offers cannot be used in AJAX mboxes (`mboxUpdate`).
* The Form-Based Experience Composer is useful in A/B Tests, Experience Targeting (XT), Automated Personalization (AP), and Recommendations activities when the Visual Experience Composer is not available or practical.
* The Workspace selection applies to a Target Premium account.

**Terminology:**

* Canonical name: Redirect offer — variants: Redirect Offer (menu label).
* Acronyms: A4T, VEC, XT, AP (all used on the page).
* Do not confuse: "redirect offer" ≠ "HTML offer". To pass the referrer value of the landing page, use an HTML offer instead of a redirect offer.

**FAQ:**

* **When does a redirect offer suit a test?** It suits the comparison of two completely different pages, where an A/B test compares page A with page B.
* **How does the A/B Test activity use a redirect offer?** The A/B Test activity has two experiences: one points to the default page A, and the other uses a redirect offer to send the visitor to page B.
* **Can visitors still use the back button of the browser?** Yes. The code uses the `window.location.replace();` method, so the page that the visitor is redirected from is not stored in the browser history.
* **Can a redirect offer be created in the Visual Experience Composer?** No. Redirect offers cannot be created or applied in the Visual Experience Composer (VEC).
* **What does Include all URL parameters do?** It propagates all the URL parameters present on the previous page to the redirected page.
* **When is Pass mbox session ID required?** It is required to redirect to a different domain, but only when testing clicks from an email or clicks from one domain to another.

**Examples:**

* Include all URL parameters: a redirect from a men's page to a men's shirts category page can keep the dynamic parameters of the URL, which track whether visitors reached the site via email, banner ad, search ad, or organically. With this option enabled, the redirect offer on the page `https://www.mycompany.com/mens.html?emailId=123` automatically becomes `https://www.mycompany.com/mensShirts.html?emailId=123` when only `https://www.mycompany.com/mensShirts.html` was entered in the URL box.

**Related pages:**

* To create or apply a redirect offer in an activity: Form-Based Experience Composer (c-experiences/form-experience-composer.md)
* For redirect offers in activities that use Analytics as the reporting source (A4T): Redirect Offers - A4T FAQ (c-integrating-target-with-mac/a4t/r-a4t-faq/a4t-faq-redirect-offers.md)
* For the Analytics as the reporting source (A4T) option: Analytics as the reporting source (c-integrating-target-with-mac/a4t/a4t.md)
* To set up an experience that redirects: Redirect to a URL (c-experiences/c-visual-experience-composer/redirect-offer.md)
* For a Target Premium account: Target Premium account (c-intro/intro.md)
* To select the workspace: workspace (administrating-target/c-user-management/property-channel/properties-overview.md)

**Personas:**

* **marketer:** Can create a redirect offer from the Offers > Code Offers page or in the Form-Based Experience Composer. Can enter an absolute redirect URL and select the options Include all URL parameters and Pass mbox session ID. Can apply the offer in an activity with Content > More Actions > Change Redirect Offer, for example in an A/B Test that compares page A with page B. The page states that redirect offers cannot be created or applied in the Visual Experience Composer (VEC). The page states that they cannot be used in AJAX mboxes (`mboxUpdate`). Where: "Create redirect offers".

**Onboarding:**

* **Level:** Intermediate
* **First minimal step:** Select Offers, then the Code Offers tab, then select Create Offer > Redirect Offer.
* **Next:** To set up an experience that redirects: Redirect to a URL (c-experiences/c-visual-experience-composer/redirect-offer.md); For redirect offers in activities that use Analytics as the reporting source (A4T): Redirect Offers - A4T FAQ (c-integrating-target-with-mac/a4t/r-a4t-faq/a4t-faq-redirect-offers.md)

+++

<!-- ai-section-version: 1 | source-hash: 58b0a522 -->
