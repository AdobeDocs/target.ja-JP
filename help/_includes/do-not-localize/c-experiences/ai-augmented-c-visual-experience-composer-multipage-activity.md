---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** A multipage activity in Adobe Target creates a story over multiple pages, with a design that is specific to each page.

**Intents:**

* Understand what a multipage activity is and when to use it.
* Add pages to an activity.
* Specify the page name and URL of each page, and set the default page.
* Design the way the offer looks on each page with the Visual Experience Composer.
* Define different layouts for desktop and non-responsive mobile sites in the same experience.

**Glossary:**

* **Multipage activity** *(product-specific)*: An activity in Adobe Target that creates a story over multiple pages, with a design that is specific to each page.
* **Pages pane** *(product-specific)*: The pane that displays on the left of the screen after you select Add Additional Pages.
* **Visual Experience Composer** *(product-specific)*: The tool used to design the way the offer looks on each page of the activity.

**Terminology:**

* Canonical name: Multipage activity — variants: "multipage test"

**FAQ:**

* **When is a multipage activity a good fit?** When the same offer has a different appearance on multiple pages, for example a free shipping offer with a different size and location on the landing page, a category page, and certain product pages.
* **What if the offer appears the same on all pages?** The page states that a template test is more efficient.
* **Can a multipage activity define different layouts for desktop and mobile?** Yes, for non-responsive mobile sites. If the site has a separate mobile site such as m.mysite.com, create a multipage activity, add m.mysite.com as separate pages, then apply mobile editing to make appropriate changes on the desktop version and the mobile version in the same experience.
* **Can template rules be used in a multipage test?** Yes, template rules can be specified for each page in the multipage test.

**Examples:**

* An offer for free shipping with purchases above a certain amount can be tested. The offer can appear on the landing page, a category page, and certain product pages, with a different size and in a different location on each page type.
* A prominent offer can be displayed on the home page, then reinforced with smaller offers on other relevant pages.
* A multipage test can run across the home page and all category pages by applying template rules to the category page in the multipage test.

**Related pages:**

* Responsive mobile sites: mobile experience editing (c-experiences/c-visual-experience-composer/mobile-viewports.md)
* Offer that appears the same on all pages: template test (c-experiences/c-visual-experience-composer/temtest.md)
* Template rules for each page in a multipage test: Include the same experience on similar pages (c-experiences/c-visual-experience-composer/temtest.md)

**Personas:**

* **marketer:** Can add pages to a multipage activity by selecting Configure and Add Additional Pages. Can specify the page name and URL of each page and set the default page. Can design the offer on each page with the Visual Experience Composer. Where: "Add pages to an activity".

**Onboarding:**

* **Level:** Intermediate
* **First minimal step:** Select the Configure icon, then select Add Additional Pages to open the Pages pane.
* **Success check:** A Pages pane displays on the left of the screen, where you can add each page with its name and URL.
* **Next:** The site is a responsive mobile site: mobile experience editing (c-experiences/c-visual-experience-composer/mobile-viewports.md); The offer appears the same on all pages, where a template test is more efficient: template test (c-experiences/c-visual-experience-composer/temtest.md)

+++

<!-- ai-section-version: 1 | source-hash: 563fc766 -->
