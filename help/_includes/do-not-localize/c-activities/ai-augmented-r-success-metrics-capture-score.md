---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** The Capture Score engagement metric in Adobe Target calculates an aggregated score based on the value assigned to the pages that a visitor views on your site, and the page explains how to assign a score to a page.

**Intents:**

* Understand how the Capture Score engagement metric calculates the score of a visit.
* Assign a value to a page with the `mboxPageValue` parameter in the Target request.
* Assign a value to a page by passing the `?mboxPageValue=n` parameter in the URL of the page.
* Understand the result of combining the two methods of assigning a page score.
* Pass negative values on pages that cost you money or are not good for a visitor to see.

**Glossary:**

* **Capture Score engagement metric** *(product-specific)*: an engagement metric in Adobe Target that calculates an aggregated score based on the value assigned to the pages that a visitor views on your site.
* **`mboxPageValue`** *(product-specific)*: a reserved parameter used for passing values in a Target request to capture an engagement score.

**Terminology:**

* Canonical name: Capture Score engagement metric
* Variants: Capture Score, Capture score

**FAQ:**

* **Where does the score start?** The score starts at the point where the visitor first sees the first display Target request of the activity. The counter starts with the first display request of the activity, not the entry request, and Target requests located above that request are not included in the score.
* **What happens if the visitor enters the activity on a page without a display request?** If you enter the activity on the homepage, which does not have a display request, then link to a catalog page that contains a display request, the counter begins when you move to the catalog page.
* **When does the visit score accumulate for any request seen after the display request?** If the marketer has captured page count engagement on a success metric associated with any Target request, the visit score accumulates for any request seen after the display request.
* **How is the score of a page calculated when several requests on the page include score values?** When you create the `mboxPageValue` parameter in the Target request and multiple requests on the page include score values, the score for the page is the total of all request values. The sum is calculated at the end of each visit to determine the total score of the visit.
* **Can negative values be passed?** Yes. Positive and negative values can be passed, and negative values affect the overall score.
* **Can the two methods of assigning a page score be combined?** Yes, but this might result in a higher score than expected.

**Examples:**

* Visit score: in an activity that tests two experiences, one with a cat image and one with a dog image, the first page adds 1 to the score, the second page 0.25, the third 0.10, and the fourth 0.10, for a total of 1.45 for the visitor who sees the cat experience. This total can be interpreted as either currency or points. In a separate visit, the visitor who sees the dog experience views fewer pages, but the score is 2.10, because the visitor viewed more valuable pages.
* Acquisition costs and affiliate link revenue: you can take into account acquisition costs and affiliate link revenue by passing adboxes and redirectors. In the page flow depicted on the page, both Target requests on the article page pass a score, possibly representing a known CPM.
* `('global_mbox', 'mboxPageValue=10');`: example of creating a parameter called `mboxPageValue` in the Target request to assign a score to a page. The specified value is added to the score every time the page with that Target request is viewed.
* `https://www.mydomain.com?mboxPageValue=5`: example of passing the `?mboxPageValue=n` parameter in the URL of the page to assign a score to a page. The specified value is added to the score for each Target request on the page. With `?mboxPageValue=10` and three Target requests on the page, the score for the page is 30.
* Combining the two methods: you assign a value of 10 to each of three Target requests and no score to a fourth request, then pass the URL parameter `?mboxPageValue=5`. The page score is 50: 30 for the three requests with assigned values, plus 20 for the URL parameter (5 for each of the four requests on the page).
* Page values on a cooking site: a cooking site might be able to sell ads for more money on its feature article pages than in its experience section, so the feature articles are more valuable than the experience section, and a person who reads more feature articles gets more "points" than someone who only browses the experiences.
* Negative values: you can pass negative values on a page that visitors reach from an advertisement, so that you know how much the CPC was, or on a support or contact page, where visitors might call or request assistance.

**Best practices:**

* The best practice is to assign values in the Target request, because this method lets you be precise about the values that you measure, depending on the content of each request.

**Personas:**

* **marketer:** Can assign a value to any page of the site based on what the page is worth to you, and can pass negative values on certain pages that cost you money or are not good for a visitor to see. The page states that combining the two methods of assigning a score might result in a higher score than expected. Where: "Assigning a page score".
* **developer:** Can assign a score to a page by creating a parameter called `mboxPageValue` in the Target request, for example `('global_mbox', 'mboxPageValue=10');`, or by passing the `?mboxPageValue=n` parameter in the URL of the page. The page states that the best practice is to assign values in the Target request. Where: "Assigning a page score".

**Onboarding:**

* **Level:** Intermediate, Experienced
* **First minimal step:** Create a parameter called `mboxPageValue` in the Target request, for example `('global_mbox', 'mboxPageValue=10');`.

+++

<!-- ai-section-version: 1 | source-hash: f0c01528 -->
