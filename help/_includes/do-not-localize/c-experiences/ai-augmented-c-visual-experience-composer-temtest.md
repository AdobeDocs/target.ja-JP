---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** The page explains how to use page delivery rules in the Visual Experience Composer (VEC) to include the same experience on pages that have a similar structure, including across an entire domain.

**Intents:**

* Understand when the same experience can be included on multiple pages that are similarly structured or contain the same template elements.
* Specify the pages where an experience appears by adding page delivery rules to an activity.
* Choose a page range and an operator, and type the strings that define where the experience is added.
* Combine several criteria for the same experience.
* Render the same activity across the entire domain.

**Glossary:**

* **Page template** *(product-specific)*: In Adobe Target, a page template provides structure to pages.
* **Page delivery rules** *(product-specific)*: The rules that specify the pages where an experience appears. The rules can include specific pages, or apply the change across the site or domain.
* **Page Delivery** *(product-specific)*: The option selected after the **Configure** icon in the VEC to define the page delivery rules.
* **Hash (#) Fragment**: The part of a URL that follows the # symbol.
* **Operator**: Specifies how the items after the operator relate to the page range.

**Guardrails:**

* The feature must be used on pages that have a similar structure or contain template elements that are structured the same on all pages.
* Using this feature to change elements across dissimilar pages likely causes unexpected results.
* Multiple items in the same rule use OR logic, meaning that any single item in the list makes the condition true.
* Multiple criteria, added with additional rules, are joined with AND logic.

**Terminology:**

* Canonical name: Visual Experience Composer — Acronym: VEC

**FAQ:**

* **Can the same experience be included on several pages?** Yes, when the pages have a similar structure or contain template elements that are structured the same on all pages.
* **Where do I specify the pages for an experience?** In the VEC, select the **Configure** icon, then select **Page Delivery**, then select **Add Rule**.
* **How are several items in one rule evaluated?** Multiple items use OR logic, so any single item in the list makes the condition true.
* **How are several criteria evaluated?** Multiple criteria are joined with AND logic, and Target adds the experience to all pages that match the specified criteria.
* **Can I apply the experience to dissimilar pages?** The page states that using this feature to change elements across dissimilar pages likely causes unexpected results.
* **How do I render the same activity across the entire domain?** Select **Add Rule** > **Domain**, select **Contains** from the **Choose evaluator** drop-down, then specify the domain.

**Examples:**

* Test a global navigation bar by rearranging or removing elements.
* Remove an item from all product pages that use a particular page template.
* Add a banner to all product pages.
* Change the layout of the article template.
* Render the same activity across the entire domain, for example to include a global header or footer, a global banner (for example, COVID-19 announcements), or a global free-shipping promo.

**Best practices:**

* Test the affected pages before making them public. The page calls this an important practice when using this feature.

**Related pages:**

* Create or edit an activity: Activities (c-activities/activities.md)
* For more information about how Target evaluates URLs: Targets and audiences FAQ (c-target/c-troubleshooting-targets-and-audiences/troubleshooting-targets-and-audiences.md)

**Personas:**

* **marketer:** Can use page delivery rules in the Visual Experience Composer to include the same experience on pages with a similar structure. Can select Configure, then Page Delivery, then Add Rule. Can specify the page range (URL, Domain, Path, Hash (#) Fragment, Query, or Custom), choose an operator, and type the strings that define where the experience is added. Can combine several criteria and render the same activity across the entire domain. The page states that using this feature across dissimilar pages likely causes unexpected results. Where: "Specify the pages for an experience".

**Onboarding:**

* **Level:** Intermediate
* **First minimal step:** In the Visual Experience Composer, select the Configure icon, select Page Delivery, then select Add Rule and specify the criteria for the pages to add the experience to.
* **Success check:** Target adds the experience to all pages that match the specified criteria. The page recommends testing the affected pages before making them public.
* **Previous:** Create or edit an activity: Activities (c-activities/activities.md)
* **Next:** For more information about how Target evaluates URLs: Targets and audiences FAQ (c-target/c-troubleshooting-targets-and-audiences/troubleshooting-targets-and-audiences.md)

+++

<!-- ai-section-version: 1 | source-hash: 3ddceec6 -->
