---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** A Multivariate Test (MVT) activity in Adobe Target compares combinations of offers in elements on a page to determine which combination performs the best, and the page explains the terms Target uses, when to use it instead of an A/B test, and how partial-factorial testing reduces traffic requirements.

**Intents:**

* Understand what a Multivariate Test does and the two advantages it provides compared to an A/B test.
* Learn the terms Target uses when you set up a multivariate test.
* Decide when to use a Multivariate Test, an A/B test, or both together.
* Understand why a Multivariate Test requires more time and traffic than an A/B test.
* Apply partial-factorial testing in Target by using the offline spreadsheet.

**Glossary:**

* **Multivariate Test (MVT)** *(product-specific)*: an activity in Adobe Target that compares combinations of offers in elements on a page to determine which combination performs the best for a specific audience, and that helps identify which element most impacts the success of the activity.
* **Combination**: the content variations created when you test multiple content options in multiple locations. A visitor to your site sees one combination.
* **Content**: the text or image that makes up a test variation within a location.
* **Element**: a DOM element that contains content variations to be tested in the MVT test.
* **Location**: a specific content area on a page, often contained by a single DOM element.
* **Main effect**: the influence of the elements on your page on conversion, which shows which elements have the greatest influence.
* **Interaction effect**: a compound effect between two or more elements on a page. For example, a particular ad might produce more conversions when combined with a certain banner or hero image.
* **Full-factorial multivariate test**: a test that examines all possible combinations of content with equal probability. Target uses full-factorial multivariate tests and offers them as a built-in activity option.
* **Partial-factorial testing**: an approach, such as the Taguchi Method, that enables marketers to make a set of assumptions that reduce the number of permutations of experiences that must be tested, which decreases the traffic requirements for a multivariate test.

**Terminology:**

* Canonical name: Multivariate Test
* Acronym: MVT (Multivariate Test)
* Variants: a combination is also referred to as an experience; in Target, each combination is one experience.
* Variants: in MVT methodology, content is sometimes referred to as a "level" and a location is sometimes referred to as a "factor".

**FAQ:**

* **What does a Multivariate Test compare?** A Multivariate Test activity compares combinations of offers in elements on a page to determine which combination performs the best for a specific audience.
* **How does a Multivariate Test differ from an A/B test?** A Multivariate Test shows which elements on your page have the greatest influence on conversion (the "main effect") and helps you find compound effects between two or more elements (the "interaction effect"). It also requires more time and traffic than an A/B test because of the number of combinations that can be generated.
* **How many combinations does a full-factorial multivariate test have?** It examines all possible combinations of content with equal probability: two page elements with three offers each provide nine combinations (3x3), and three elements, with two containing three possible offers and one with two offers, provide 18 options (3x3x2).
* **What should I do when I have fewer than three elements to test?** Run a series of A/B tests.
* **How can I reduce the traffic requirements of a multivariate test?** Use partial-factorial testing, which you can apply in Target by using the offline spreadsheet.
* **What should I do when my amount of traffic is not high?** Test a few combinations, because otherwise the amount of time required to produce meaningful test results might be too long to be useful.

**Examples:**

* Combinations in a Multivariate Test: testing three locations, each with three content options, gives 27 possible combinations (3x3x3).
* Offline spreadsheet for partial-factorial testing: the spreadsheet provides the appropriate number of experiences needed (four for a 3x2, nine for a 4x3).
* Following an MVT test with A/B tests: the MVT test might show that the call to action is the most important element for meeting your goals, and you can then run an A/B test to further refine the results, for example, by testing two specific images against each other, or by comparing the wording or colors of a call to action.

**Best practices:**

* When using a Multivariate Test: to obtain useful results, understand the amount of traffic that your page receives, and test the optimal number of combinations for the right amount of time. The page must receive enough traffic to produce statistically significant results for each experience.
* When using the Traffic Estimator: before you use it, you should have good statistics showing the number of impressions and conversions that your site normally receives, and consider your traffic levels per day.
* When choosing between a Multivariate Test and an A/B test: use an MVT test when you have at least three elements to test, and run a series of A/B tests when you have fewer than three elements.
* When you want to optimize both the layout and the content of your page: use an A/B test to optimize your page layout, followed by an MVT test to determine the best content in each element on the page.
* When the number of different experiences exceeds five and spans two or more elements: use an MVT test to determine which element is the most important, then follow up with a more focused A/B test on that element.
* When using the offline calculation spreadsheet: pick the elements that you want to change and the number of versions of each element (3x2, 4x3, and so forth), keep the numbering consistent, build the experiences in the A/B workflow with the Visual Experience Composer (VEC), and after the activity is over (based on the sample size calculator), run the results through the spreadsheet to get the other details.

**Related pages:**

* Designing a test that works with your traffic: Traffic Estimator (c-activities/c-multivariate-testing/t-create-multivariate-test/traffic-estimator.md)
* Other considerations, such as how many elements to include and how to plan the test: Multivariate Test best practices (c-activities/c-multivariate-testing/best-practices.md)
* Building the experiences for partial-factorial testing in the A/B workflow: Visual Experience Composer (VEC) (c-experiences/experiences.md)

**Personas:**

* **marketer:** Can compare combinations of offers in elements on a page with a Multivariate Test activity to determine which combination performs the best for a specific audience. Can see which elements have the greatest influence on conversion (the main effect) and find compound effects between two or more elements (the interaction effect). Can run a series of A/B tests when fewer than three elements are available to test. Can use partial-factorial testing with the offline spreadsheet to reduce traffic requirements. The page states that a Multivariate Test requires more time and traffic than an A/B test because of the number of combinations that can be generated. Where: "FAQ".

**Onboarding:**

* **Level:** Intermediate
* **First minimal step:** As you use the offline calculation spreadsheet, pick the elements that you want to change and the number of versions of each element (3x2, 4x3, and so forth).
* **Success check:** The offline spreadsheet provides the appropriate number of experiences needed (four for a 3x2, nine for a 4x3, and so forth).
* **Next:** Design a test that works with your traffic: Traffic Estimator (c-activities/c-multivariate-testing/t-create-multivariate-test/traffic-estimator.md); Other considerations, such as how many elements to include: Multivariate Test best practices (c-activities/c-multivariate-testing/best-practices.md)

+++

<!-- ai-section-version: 1 | source-hash: f6642f2e -->
