---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** This page explains how to create a Multivariate Test (MVT) in the Visual Experience Composer (VEC) of Adobe Target, from creating the activity to configuring goals and settings.

**Intents:**

* Create a Multivariate Test activity and choose its delivery type
* Add HTML, Image, or Text offers to each location and preview the resulting experiences
* Check the feasibility of a test plan with the Traffic Estimator
* Exclude an experience from the test
* Choose the audience and the visitor percentage for the activity
* Configure the goals and settings that measure the test

**Glossary:**

* **Multivariate Test (MVT)** *(product-specific)*: an activity type created in the Visual Experience Composer; it takes a page-first report, so the test runs on a specific URL with the experiences you design for that page.
* **Visual Experience Composer (VEC)** *(product-specific)*: the point-and-click editor in Adobe Target that lets you modify portions of the page, pick any location, and add multiple offers.
* **Offer**: the content added to a location; the kinds listed on the page are HTML, Image, and Text.
* **Manage Experiences**: the dialog box, opened with the Manage Content icon, where you exclude experiences.
* **Traffic Estimator**: the tool used to test the feasibility of your test plan.
* **Targeting page**: the page that opens with Next; its flow diagram leads you through assigning an audience and its traffic percentage, selecting the traffic allocation method, and specifying the traffic allocation for each experience.
* **All Visitors**: the audience set by default for the activity.
* **Visitor Percentage**: the percentage of qualifying visitors that you choose to enter the activity.
* **Audience Library**: where an on-demand audience is saved so that it can be reused in other activities.
* **This activity only**: the option that creates an activity-specific audience, which is not saved to the Audience Library and can be used in the current activity only.
* **Goals & Settings page**: the page where you tell Target how to measure the test; it has the sections Activity Settings, Reporting Settings, and Other Metadata.
* **Priority**: an Activity Settings option, used when several activities share a location and an audience.
* **Duration**: an Activity Settings option for the start and end dates.

**Terminology:**

* Canonical name: Multivariate Test — Acronym: MVT
* Canonical name: Visual Experience Composer — Acronym: VEC
* Delivery types named on the page: Web, Mobile, Email, Other/API
* Reporting sources named on the page: Target, Analytics

**FAQ:**

* **How many steps does the creation of a Multivariate Test have?** Four: create the activity, build and review the experiences, set targeting, then configure goals and settings.
* **Which kinds of offers can I add?** HTML, Image, and Text.
* **Which delivery types can I choose?** Web, Mobile, Email, or Other/API.
* **How do I exclude an experience?** Click the Manage Content icon to display the Manage Experiences dialog box, then click Exclude for one experience, or select the check boxes of several experiences and click Exclude.
* **Which audience is used by default?** All Visitors; click the All Visitors control to select another audience.
* **Do the available settings depend on the reporting source?** Yes, the available settings depend on whether you use Target or Analytics as the reporting source.

**Examples:**

* Audience and visitor percentage: you might limit entries to 50% of all visitors or 45% of your "Californians" audience.
* Excluding an experience: you might exclude an experience that shows conflicting variations or an experience that is not aesthetically balanced.

**Related pages:**

* Before creating the test, to check traffic, choose the elements to test, and prepare content: planning recommendations (c-activities/c-multivariate-testing/best-practices.md)
* To learn about the activity types available in Target and their differences: Activities (c-activities/activities.md)
* To decide which activity type best suits your needs: Target Activity types (c-activities/target-activities-guide.md)
* For Target Premium customers who choose a workspace: choose a workspace (administrating-target/c-user-management/property-channel/property-channel.md)
* To specify the page URL of the activity: Specify the URL (c-activities/t-test-ab/t-test-create-ab/ab-activity-url.md)
* To add offers to each location: Create the offers in each location (c-activities/c-multivariate-testing/t-create-multivariate-test/add-offers.md)
* To preview the experiences: preview your experiences (c-activities/c-multivariate-testing/t-create-multivariate-test/preview-experiences.md)
* To test the feasibility of the test plan: Use the Traffic Estimator (c-activities/c-multivariate-testing/t-create-multivariate-test/traffic-estimator.md)
* To select the audience of the activity: select the desired audience (c-activities/t-test-ab/t-test-create-ab/ab-audience.md)
* To create an audience that combines several audiences: Combine multiple audiences (c-target/combining-multiple-audiences.md)
* To create a new audience that is not in the Audience Library: create-audience workflow (c-target/c-audiences/create-audience.md)
* To create an audience for the current activity only: activity-specific audience (c-target/creating-activity-only-audience.md)
* To review the test summary before Goals & Settings: Review the test summary (c-activities/c-multivariate-testing/t-create-multivariate-test/test-summary.md)
* For the options of the Goals & Settings page: What you set on the Goals & Settings page (c-activities/t-test-ab/t-test-create-ab/ab-goals-and-settings.md)

**Personas:**

* **marketer:** Can create a Multivariate Test (MVT) in the Visual Experience Composer by choosing a delivery type (Web, Mobile, Email, or Other/API). Can add HTML, Image, or Text offers to each location, preview the experiences, and check the test plan with the Traffic Estimator. Can exclude an experience from the Manage Experiences dialog box. Can keep All Visitors or select another audience, and set the Visitor Percentage, for example 50% of all visitors or 45% of a "Californians" audience. Can configure Activity Settings (Priority and Duration), Reporting Settings, and Other Metadata on the Goals & Settings page. The page states that the available settings depend on whether you use Target or Analytics as the reporting source. Where: "Configure goals and settings".

**Onboarding:**

* **Level:** Intermediate
* **First minimal step:** Select Create Activity > Multivariate Test, choose the delivery type, specify the URL of the page to test, and select Create to open the Visual Experience Composer.
* **Success check:** After you select Save and Close on the Goals & Settings page, the activity is created.
* **Previous:** Before creating the test, to check traffic, choose the elements to test, and prepare content: planning recommendations (c-activities/c-multivariate-testing/best-practices.md)
* **Next:** To test the feasibility of the test plan: Use the Traffic Estimator (c-activities/c-multivariate-testing/t-create-multivariate-test/traffic-estimator.md); To review the test summary before Goals & Settings: Review the test summary (c-activities/c-multivariate-testing/t-create-multivariate-test/test-summary.md)

+++

<!-- ai-section-version: 1 | source-hash: dfdb115a -->
