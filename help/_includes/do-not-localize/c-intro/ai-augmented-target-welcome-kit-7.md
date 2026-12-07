---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** The page explains how to choose one of three routes for a first Target activity, generate an activity idea, and plan the activity with the Activity Planner before building and launching it in Target.

**Intents:**

* Choose a route for a first Target activity: A/B testing to all visitor traffic, personalizing to a specific audience, or applying AI and automation to personalize at scale to individual visitors.
* Generate an activity idea that is simple to implement but can make a big business impact.
* Plan an activity by completing each area of the Activity Planner.
* Establish a baseline of the business metric to improve, such as revenue, click throughs, form submissions, or completed registrations.
* Build the activity in Target after the Activity Planner is completed.

**Glossary:**

* **Activity Planner** *(product-specific)*: The Adobe Target Activity Planner, a standalone PDF that can be saved and used over and over again to plan a Target activity and to brainstorm ideas for testing and personalization activities with others.
* **Control**: In an A/B test, the current experience or offer can often be used as a control, and the impact of a variant is measured against it.
* **Variant**: A variation of an experience or offer whose impact is measured against the control.
* **A/B Test activity** *(product-specific)*: An activity that tests one variation of an offer or experience against one or more other variations to see which ones visitors prefer.
* **Auto-Allocate** *(product-specific)*: An option selected in the second step of the A/B test setup workflow. It lets AI deliver quicker results when only the winning variant is needed, and the activity shifts more traffic to the winning variant as the test runs.
* **Experience Targeting (XT) activity** *(product-specific)*: An activity that targets a specific audience that is known to be valuable with an offer or experience that is known to resonate with it.
* **Auto-Target** *(product-specific)*: An option selected in the second step of the A/B test setup workflow. It delivers the best experience out of several to each visitor, and machine learning evaluates and scores predictive attributes in real time to determine which attributes of visitors are most important in deciding which experience to deliver.
* **Sample Size Calculator** *(product-specific)*: The Adobe Target tool that helps determine how long to run a test, based on the confidence needed in the results.

**Terminology:**

* Canonical name: Experience Targeting — Acronym: XT
* Metric acronyms used on the page: revenue per visitor (RPV), average order value (AOV)
* Do not confuse: "Auto-Allocate" ≠ "Auto-Target". On this page, Auto-Allocate shifts more traffic to the winning variant as the test runs, while Auto-Target delivers the best experience out of several to each visitor.

**FAQ:**

* **What are the three routes for a first activity?** Route 1 is A/B testing to all visitor traffic, Route 2 is personalizing to a specific audience, and Route 3 is applying AI and automation to personalize at scale to individual visitors.
* **What does Target deliver by default in an A/B test with a control experience and a variant?** By default, Target delivers 50 percent to the control and 50 percent to the variant.
* **How is the winning experience pushed live in a Route 1 A/B test?** With Auto-Allocate, the activity shifts more traffic to the winning variant as the test runs. Otherwise, the winning experience is pushed live manually after the test concludes.
* **When is Auto-Target useful for a first activity?** Using Auto-Target for a first activity is useful when it is not known which experience will resonate with different visitors.
* **Why does the Activity Planner ask how long a test needs to run?** A certain number of visitors in the test population is needed to draw a statistically significant conclusion from the test.
* **How is the importance of an activity recorded in the Activity Planner?** Assign a number, for example from 1 to 5, or a label such as low, medium, or high, that reflects the relative importance of the activity to the business.

**Examples:**

* A/B testing to all visitor traffic (Route 1): A media company tests its current copy for a gift subscription offer on its web or mobile site homepage to see which variation leads more visitors to purchase a gift subscription.
* Personalizing to a specific audience with an Experience Targeting activity (Route 2): An airline targets its platinum level members with a special offer that doubles their points on their next flight purchase.
* Applying AI and automation with Auto-Target (Route 3): A telco that sells multiple phone brands and models turns on Auto-Target to determine which of four different experiences or offers on its homepage or mobile app opening screen will best resonate with its wide variety of visitors.

**Best practices:**

* Recommendation: with most personalization activities, determine the performance of the current experience before a personalized version launches, so that the impact of personalization can be measured.
* Recommendation: pick a test that shows how Target can move the business metrics that matter rather than a basic button color or copy change test; ideally, the activity also draws the attention of executives in the C-suite and leaders in the business units.
* Recommendation: explain a proposed test idea, ideally with data, in terms of why it can improve the customer experience and the metrics that matter to the business.
* Recommendation: tie the impact of the activity to the business bottom line; tying the impact to revenue is ideal.

**Related pages:**

* For the basic test that tests one variation of an offer or experience against others: A/B Test activity (c-activities/t-test-ab/test-ab.md)
* For selecting Auto-Allocate in the second step of the A/B test setup workflow: Auto-Allocate (c-activities/automated-traffic-allocation/automated-traffic-allocation.md)
* For targeting a specific audience with an offer or experience: Experience Targeting (c-activities/t-experience-target/experience-target.md)
* For selecting Auto-Target in the second step of the A/B test setup workflow: Auto-Target (c-activities/auto-target/auto-target-to-optimize.md)
* For the different activity types available when choosing the activity type in the planner: Target activity types (c-activities/target-activities-guide.md)
* For determining how long to run a test, based on the confidence needed in the results: Sample Size Calculator (c-activities/t-test-ab/sample-size-determination.md)
* For communicating the results of the activity after it completes: Chapter 8: Communicate your activity results (c-intro/target-welcome-kit-8.md)
* For modifying a web page when building the activity in Target: Visual Experience Composer (c-experiences/c-visual-experience-composer/visual-experience-composer.md)
* For step-by-step instructions to build the activity: Create an A/B Test activity (c-activities/t-test-ab/t-test-create-ab/test-create-ab.md)

**Personas:**

* **marketer:** Can choose one of three routes for a first Target activity: A/B testing to all visitor traffic, an Experience Targeting (XT) activity for a specific audience, or Auto-Target to personalize to individual visitors. Can select Auto-Allocate in the second step of the A/B test setup workflow so that the activity shifts more traffic to the winning variant as the test runs. Can complete each area of the Activity Planner, including the hypothesis and the primary and secondary metrics such as revenue per visitor (RPV), conversion rate or average order value (AOV). Can record the importance of the activity as a number such as 1 to 5 or as low, medium or high. The page states that, by default, Target delivers 50 percent to the control and 50 percent to the variant in an A/B test. Where: "Choose a route for the first activity".

**Onboarding:**

* **Level:** Beginner
* **First minimal step:** Complete each area of the Adobe Target Activity Planner PDF, then build the activity in Target.
* **Next:** To communicate the results after the activity completes: Chapter 8: Communicate your activity results (c-intro/target-welcome-kit-8.md); For step-by-step instructions to build the activity: Create an A/B Test activity (c-activities/t-test-ab/t-test-create-ab/test-create-ab.md)

+++

<!-- ai-section-version: 1 | source-hash: bb237ded -->
