---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** The Site Pages category of the audience builder in Adobe Target lets you target visitors based on the page they view, the page they came from, the page they landed on, or the HTTP header of the request.

**Intents:**

* Create an audience that targets visitors based on the pages they visit or on the information in the HTTP header of their request.
* Choose among the Current Page, Previous Page, Landing Page and HTTP Header options.
* Configure a rule on URL, Domain, Query, Subdomain, Top-Level Domain, Path or Hash (#) fragment, depending on the selected option.
* Target visitors by language with an HTTP header condition such as `Accept-Language: es`.
* Use a user-defined query parameter or a user-defined header in a Site Pages audience.
* Resolve landing page audiences that do not work as expected, and understand how "starts/ends with" evaluators treat strings that contain commas.

**Glossary:**

* **Site Pages** *(product-specific)*: A category of the audience builder that targets visitors who access a specific page on a site.
* **Current Page** *(product-specific)*: The page the user is viewing.
* **Previous Page** *(product-specific)*: The page the user was viewing before clicking to the current page. Its actual content depends on the design of the site.
* **Landing Page** *(product-specific)*: The first page the visitor sees when accessing the site. It is remembered for the session of the visitor, so targeting deeper in the site can be based on the landing page of the visitor in this session.
* **HTTP Header** *(product-specific)*: The option that evaluates the information in the HTTP header of the Target request.
* **Domain**: The full domain of the page. Available when Current Page, Previous Page or Landing Page is chosen.
* **Query**: The content of the URL after the first question mark (?). Available when Current Page, Previous Page or Landing Page is chosen.
* **user-defined query parameter** and **user-defined header**: Ways to create Site Pages audiences. Use a query parameter if the rule selected is Current Page, Landing Page or Previous Page, and a header if the rule selected is an HTTP header.

**Guardrails:**

* For the previous page to be tracked, the user must click from the previous page to the current page. The previous page is not tracked if the user types a new URL in the browser.
* The `landing.url` object is reset on a subdomain change or direct URL replacement.

**Terminology:**

* Canonical name: Site Pages (category of the audience builder) — variants: Site pages audiences.
* Do not confuse: "Current Page" ≠ "Previous Page" ≠ "Landing Page".
* Do not confuse: "Domain equals" ≠ "Domain contains" (for example, "Domain equals facebook.com" does not accept `m.facebook.com` or `www.facebook.com`, while "Domain contains facebook.com" accepts any variant of facebook.com).

**FAQ:**

* **Which options does the Site Pages category offer?** Current Page, Previous Page, Landing Page and HTTP Header.
* **Which options are available in the second drop-down list?** For Current Page and Landing Page: URL, Domain, Query, Subdomain, Top-Level Domain, Path and Hash (#) fragment. For Previous Page: URL, Domain, Query, Subdomain, Top-Level Domain and Path. For HTTP Header: the HTTP headers listed on the page.
* **Is the previous page tracked when the user types a new URL in the browser?** No. The user must click from the previous page to the current page for the page to be tracked.
* **Is the landing page remembered during the session of the visitor?** Yes. The landing page is remembered for the session of the visitor. The `landing.url` object is reset on a subdomain change or direct URL replacement.
* **How do I target Spanish-speaking visitors?** If the HTTP header contains language information, a rule that contains the `Accept-Language: es` condition targets visitors who access the page in Spanish.
* **When do I use a user-defined query parameter or a user-defined header?** Use a query parameter if the rule selected is Current Page, Landing Page or Previous Page, and a header if the rule selected is an HTTP header.

**Troubleshooting:**

* **Landing page audiences:** For landing page audiences to function properly, requests must have the `mboxReferrer` parameter set (for the Delivery API, the `context.address.referringUrl` parameter) that the at.js JavaScript library takes from the page using the `document.referrer` attribute. This `HTMLDocument` attribute returns the URI of the page the user has navigated from. Its value is an empty string when the user navigates to the page directly (not through a link, but, for example, via a bookmark). If this behavior does not match the requirements, the page suggests passing mbox parameters to Target for targeting purposes, using an A/B Test activity instead of a landing page activity (A/B Test activities do not switch experiences for the same visitor), or using a visitor profile instead.
* **"starts/ends with" evaluators on strings that contain commas:** These strings are evaluated as an array of values, in which each value separated by a comma is evaluated. For example, the value `Accept-Language: en,zh;q=0.9,en-IN;q=0.8,zh-CN;q=0.7` for a header qualifies for the conditions starts with zh, starts with en, ends with 0.7 and ends with 0.8.

**Examples:**

* HTTP Header: a rule that contains the `Accept-Language: es` condition targets visitors who access the page in Spanish.
* Landing Page: if the visitor clicks a link on Google that leads to a category page, then the category page is the landing page. If the link leads to the home page, then the home page is the landing page.
* Previous Page: if the current page displays information about a specific product, the previous page might be a category page where the visitor selects the specific item (for example, a page displaying several cameras of a certain type), or it might be the home page that leads to the final page.
* Query: in `foo.html?e0a72cb2a2c7`, the query is the content after the first question mark.

**Best practices:**

* When specifying a domain, best practice is to use "contains" (recommendation).

**Related pages:**

* For more information about how Target evaluates URLs: Targets and audiences FAQ (c-target/c-troubleshooting-targets-and-audiences/troubleshooting-targets-and-audiences.md)
* When landing page audiences do not match the requirements, to avoid switching experiences for the same visitor: A/B Test activity (c-activities/t-test-ab/test-ab.md)
* When landing page audiences do not match the requirements, as an alternative: visitor profile (c-target/c-audiences/c-target-rules/visitor-profile.md)

**Personas:**

* **marketer:** Can create an audience in the Target interface by selecting Audiences > Create Audience, dragging Site Pages into the audience builder pane and choosing Current Page, Previous Page, Landing Page or HTTP Header. Can configure the rule on URL, Domain, Query, Subdomain, Top-Level Domain, Path or Hash (#) fragment, and select Done. The page states that best practice is to use "contains" when specifying a domain. Where: "Create an audience that targets site pages".
* **developer:** Can target visitors with HTTP header conditions such as `Accept-Language: es`. Can use a user-defined header when the rule selected is an HTTP header. Where: "HTTP Header".

**Onboarding:**

* **Level:** Intermediate
* **First minimal step:** In the Target interface, select Audiences > Create Audience, name the audience, and drag Site Pages into the audience builder pane.

+++

<!-- ai-section-version: 1 | source-hash: beea8388 -->
