---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** Page delivery rules in the Visual Experience Composer (VEC) include the same experience on pages that have a similar structure.

**Intents:**

* Include the same experience on pages that have a similar structure.
* Test variations in similarly structured page elements across multiple pages or across an entire domain.
* Specify the pages where an experience appears with page delivery rules.
* Render the same activity across the entire domain.
* Add further criteria to a page delivery rule with Add Rule.

**Glossary:**

* **Page template** *(product-specific)*: provides structure to pages in Adobe Target.
* **Page delivery rules** *(product-specific)*: specify the pages where an experience appears. The rules can include specific pages, or apply the change across the site or domain.
* **Hash (#) Fragment**: the part of a URL that follows the # symbol. It is one of the page range options of a page delivery rule.

**Guardrails:**

* This feature must be used on pages that have a similar structure or contain template elements that are structured the same on all pages.
* Using this feature to change elements across dissimilar pages likely causes unexpected results.
* Target cannot check the pages to make sure they appear as expected.

**Terminology:**

* Canonical name: Visual Experience Composer
* Acronym: VEC (Visual Experience Composer)

**FAQ:**

* **Which pages can receive the same experience?** Pages that have a similar structure, or that contain template elements structured the same on all pages. Variations can be tested across multiple pages or across an entire domain.
* **Where are the pages for an experience specified?** In the Visual Experience Composer, click the Configure icon, then select Page Delivery, and use Add Rule.
* **Which page range options can a page delivery rule use?** URL, Domain, Path, Hash (#) Fragment, Query, or Custom.
* **How are multiple items in one rule evaluated?** Multiple items use OR logic, meaning that any single item in the list makes the condition true.
* **How are multiple criteria evaluated?** Multiple criteria are joined with AND logic. Target adds the experience to all pages that match the specified criteria.
* **What happens when the feature is used across dissimilar pages?** Using this feature to change elements across dissimilar pages likely causes unexpected results.

**Examples:**

* Uses of the feature on pages with a similar structure: test a global navigation bar by rearranging or removing elements; remove an item from all product pages that use a particular page template; add a banner to all product pages; change the layout of the article template.
* Render the same activity across the entire domain, for example to include a global header or footer, a global banner (for example, COVID-19 announcements), or a global free-shipping promo.
* To specify the domain where the experience appears, in the Visual Experience Composer click the Configure icon, select Page Delivery, click Add Rule > Domain, then from the Choose evaluator drop-down select Contains and specify the domain.
* If Domain and Is (case sensitive) are selected, type the domain where the experience is added to all pages.

**Best practices:**

* It is always an important practice when using this feature to test the affected pages before making them public.

**Related pages:**

* To create or edit an activity: Activities (c-activities/activities.md)
* For more information about how Target evaluates URLs: Targets and audiences FAQ (c-target/c-troubleshooting-targets-and-audiences/troubleshooting-targets-and-audiences.md)

**Personas:**

* **marketer:** Can include the same experience on pages that have a similar structure by opening the Configure icon in the Visual Experience Composer, selecting Page Delivery and using Add Rule. Can choose the page range URL, Domain, Path, Hash (#) Fragment, Query or Custom. Can add multiple items in one rule, which use OR logic, and multiple criteria, which are joined with AND logic. The page states that using this feature across dissimilar pages likely causes unexpected results. Where: "FAQ".

**Onboarding:**

* **Level:** Intermediate
* **First minimal step:** Create or edit an activity, then in the Visual Experience Composer select the Configure icon and Page Delivery.
* **Previous:** Create or edit the activity before specifying page delivery rules: Activities (c-activities/activities.md)

+++

<!-- ai-section-version: 1 | source-hash: 3bc95b0d -->
