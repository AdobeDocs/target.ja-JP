---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** Create a Multivariate Test (MVT) in the Visual Experience Composer (VEC) of Adobe Target by creating the activity, building and reviewing the experiences, setting targeting, then configuring goals and settings.

**Intents:**

* Create a Multivariate Test (MVT) activity in the Visual Experience Composer (VEC).
* Add HTML, Image or Text offers to each location and preview the resulting experiences.
* Exclude an experience from the test.
* Select the audience and the visitor percentage for the activity.
* Configure the goals and settings of the activity on the Goals & Settings page.

**Glossary:**

* **Multivariate Test** (MVT) *(product-specific)*: an activity type of Adobe Target that you create in the Visual Experience Composer. The test runs on a specific URL, with the experiences you design for that page.
* **Visual Experience Composer** (VEC) *(product-specific)*: the point-and-click editor of Adobe Target that lets you pick any location and add multiple offers.
* **All Visitors** *(product-specific)*: the audience that is set as the default for the activity.
* **Audience Library**: the place where an on-demand audience is saved so that it can be reused in other activities.
* **This activity only**: the option that creates an activity-specific audience that is not saved to the Audience Library and can be used in the current activity only.

**Guardrails:**

* Use a complete URL for the page to test, including HTTP or HTTPS at the beginning.

**Terminology:**

* Canonical name: Multivariate Test
* Acronym: MVT (Multivariate Test)
* Canonical name: Visual Experience Composer
* Acronym: VEC (Visual Experience Composer)

**FAQ:**

* **Where do I create a Multivariate Test?** Click Create Activity > Multivariate Test; after you click Create, the Visual Experience Composer (VEC) opens.
* **Which delivery types can I choose?** Web, Mobile, Email, or Other/API.
* **Which kinds of offers can I add?** HTML, Image, and Text.
* **When might I exclude an experience?** You might choose to exclude an experience that shows conflicting variations or an experience that is not aesthetically balanced.
* **Which audience is used by default?** The All Visitors audience is set as the default. If you select another audience, its name displays in the leftmost control. For example, you might limit entries to 50% of all visitors or 45% of your "Californians" audience.
* **Do the available settings on the Goals & Settings page change?** Yes, the available settings depend on whether you use Target or Analytics as the reporting source.

**Examples:**

* When you select another audience for the activity, you might limit entries to 50% of all visitors or 45% of your "Californians" audience.

**Related pages:**

* Before creating the test, to check your traffic, choose the elements to test, and prepare your content: planning recommendations (c-activities/c-multivariate-testing/best-practices.md)
* For the activity types available in Target and their differences: Activities (c-activities/activities.md)
* To decide which activity type best suits your needs: Target Activity types (c-activities/target-activities-guide.md)
* If you are a Target Premium customer: Target Premium (c-intro/intro.md)
* To choose a workspace (Target Premium customers): choose a workspace (administrating-target/c-user-management/property-channel/property-channel.md)
* To specify the URL of the page to test: Specify the URL (c-activities/t-test-ab/t-test-create-ab/ab-activity-url.md)
* To create the offers in each location: Create the offers in each location (c-activities/c-multivariate-testing/t-create-multivariate-test/add-offers.md)
* To preview your experiences: preview your experiences (c-activities/c-multivariate-testing/t-create-multivariate-test/preview-experiences.md)
* To test the feasibility of your test plan: Use the Traffic Estimator (c-activities/c-multivariate-testing/t-create-multivariate-test/traffic-estimator.md)
* To select the desired audience: select the desired audience (c-activities/t-test-ab/t-test-create-ab/ab-audience.md)
* To create an audience that combines several audiences: Combine multiple audiences (c-target/combining-multiple-audiences.md)
* To create a new audience that is not already in the Audience Library: create-audience workflow (c-target/c-audiences/audiences.md)
* To create an audience that can be used in the current activity only: activity-specific audience (c-target/creating-activity-only-audience.md)
* To review the test summary: Review the test summary (c-activities/c-multivariate-testing/t-create-multivariate-test/test-summary.md)
* To review the sections of the Goals & Settings page and set what you need: What you set on the Goals & Settings page (c-activities/t-test-ab/t-test-create-ab/ab-goals-and-settings.md)
* For details about every goals and settings option: Goals and settings (c-activities/t-test-ab/t-test-create-ab/ab-goals-and-settings.md)

**Personas:**

* **marketer:** Can create a Multivariate Test in the Visual Experience Composer by selecting Create Activity > Multivariate Test and choosing the delivery type: Web, Mobile, Email, or Other/API. Can add HTML, Image, and Text offers, and might exclude an experience that shows conflicting variations or is not aesthetically balanced. Can keep the All Visitors audience, which is set as the default. If another audience is selected, its name displays in the leftmost control; for example, you might limit entries to 50% of all visitors or 45% of a Californians audience. The page states that the available settings on the Goals & Settings page depend on whether Target or Analytics is the reporting source. Where: "FAQ".

**Onboarding:**

* **Level:** Intermediate
* **First minimal step:** Select Create Activity > Multivariate Test, then choose the delivery type: Web, Mobile, Email, or Other/API.
* **Success check:** The Visual Experience Composer opens after you select Create.
* **Previous:** Before creating the test, to check traffic, choose elements and prepare content: planning recommendations (c-activities/c-multivariate-testing/best-practices.md)

+++

<!-- ai-section-version: 1 | source-hash: c8371475 -->
