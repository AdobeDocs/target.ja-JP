---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** A multipage activity in Adobe Target creates a story over multiple pages, with a design that is specific to each page.

**Intents:**

* Create a story over multiple pages with a design that is specific to each page.
* Show the same offer with a different size and in a different location on each page type.
* Define different layouts for desktop and non-responsive mobile sites in the same experience.
* Add pages to an activity by specifying the page name and URL.
* Specify template rules for each page in a multipage test.

**Glossary:**

* **Multipage activity** *(product-specific)*: an activity in Adobe Target that creates a story over multiple pages, with a design that is specific to each page.
* **Pages pane** *(product-specific)*: the pane that displays on the left of the screen after you click Add Additional Pages.

**Applicability:**

* Applies: activities where the same offer has a different appearance on multiple pages.
* Applies: different layouts for desktop and non-responsive mobile sites.

**Terminology:**

* Canonical name: Multipage activity
* Variant: "multipage test"
* Do not confuse: "multipage activity" ≠ "template test". A multipage activity is designed for activities where the same offer has a different appearance on multiple pages. If the offer appears the same on all pages, a template test is more efficient.

**FAQ:**

* **When is a multipage activity used?** A multipage activity is used to create a story over multiple pages, with a design that is specific to each page.
* **Can the same offer look different on each page?** Yes. For example, a prominent offer can be displayed on the home page, then reinforced with smaller offers on other relevant pages.
* **Can a multipage activity define different layouts for desktop and mobile?** Yes, for desktop and non-responsive mobile sites.
* **Can template rules be specified in a multipage test?** Yes. Template rules can be specified for each page in the multipage test.

**Examples:**

* Free shipping offer: an offer for free shipping with purchases above a certain amount can be tested. The offer can appear on the landing page, a category page, and certain product pages, with a different size and in a different location on each page type.
* Separate mobile site such as m.mysite.com instead of `www.mysite.com`: create a multipage activity, add m.mysite.com as separate pages, then apply mobile editing to make appropriate changes on the desktop version and the mobile version in the same experience.
* Template rules in a multipage test: a multipage test can run across the home page and all category pages by applying template rules to the category page in the multipage test.

**Related pages:**

* Responsive mobile sites: mobile experience editing (c-experiences/c-visual-experience-composer/mobile-viewports.md)
* Offer appears the same on all pages: template test (c-experiences/c-visual-experience-composer/temtest.md)
* Template rules for each page in the multipage test: Include the same experience on similar pages (c-experiences/c-visual-experience-composer/temtest.md)

**Personas:**

* **marketer:** Can add pages to a multipage activity by selecting the Configure icon, then Add Additional Pages, which displays a Pages pane on the left of the screen. Can select Add Page to add an additional page, specify the page name and URL, then select Save. Can use the Visual Experience Composer to design the way the offer looks on each page, since each page added to the activity can have its own design of the offer. Where: "Add pages to an activity".

**Onboarding:**

* **Level:** Intermediate
* **First minimal step:** Select the Configure icon, then select Add Additional Pages.
* **Success check:** A Pages pane displays on the left of the screen.

+++

<!-- ai-section-version: 1 | source-hash: e4c149f1 -->
