---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** This page explains how to create a manual A/B Test activity in the Visual Experience Composer (VEC) of Adobe Target by building experiences, setting targeting and traffic allocation, and configuring goals and settings.

**Intents:**

* Create an A/B Test activity from the Activities list in the Visual Experience Composer.
* Name the activity and specify its activity URL.
* Design the experiences of the activity and add more experiences to the test.
* Assign an audience and a visitor percentage to the activity.
* Choose a traffic allocation method and specify the traffic allocation for each experience.
* Configure goals and settings for the activity.

**Glossary:**

* **A/B Test** *(product-specific)*: an activity type in Target. Besides the Manual (Default) A/B Test activity described on the page, Target provides Auto-Allocate and Auto-Target A/B Test activities.
* **Visual Experience Composer** *(product-specific)*: the composer in which the activity is created directly on a Target-enabled page. Target also offers the Form-Based Experience Composer and the Single Page Application VEC.
* **Experience A** *(product-specific)*: the control experience of a new activity.
* **Experience B** *(product-specific)*: the alternate experience that you add to your test.
* **All Visitors** *(product-specific)*: the audience that is set as the default for the activity.
* **Manual (Default)** *(product-specific)*: the traffic allocation method where you specify the percentage of entrants that you want to see each experience.
* **Auto-Allocate to best experience** *(product-specific)*: the traffic allocation method where most activity entrants are automatically directed to higher-performing experiences, and some visitors are allocated to all experiences to maintain exploration of experiences and to recognize changes in performance trends.
* **Auto-Target for personalized experiences** *(product-specific)*: the traffic allocation method where Target uses advanced machine learning to personalize content and drive conversions by identifying multiple high-performing, marketer-defined experiences, and then serving the most tailored experience to visitors based on their individual customer profiles and past behaviors of similar visitors.
* **Goals & Settings** *(product-specific)*: the page where you tell Target how to measure the activity. Its sections are Activity Settings, Reporting Settings, Advanced Settings, and Other Metadata.

**Guardrails:**

* With the Manual (Default) traffic allocation method, the total for all experiences must equal 100%.

**Terminology:**

* Canonical name: Visual Experience Composer
* Acronym: VEC (Visual Experience Composer)
* Canonical name: Adobe Target — variant: Target

**FAQ:**

* **What are the steps to create an A/B Test activity in the Visual Experience Composer?** The activity follows a three-step guided workflow: build experiences, set targeting and traffic allocation, and configure goals and settings.
* **Can I delete Experience A?** Yes, Experience A is the control experience, and you can delete it if you do not want to include a default site experience as an option.
* **How do I add more experiences to the test?** Click the Add icon in the Visual Experience Composer.
* **Which audience does the activity use by default?** The All Visitors audience is set as the default, and you can click the All Visitors control to select another audience for the activity.
* **When do I choose a workspace?** If you are a Target Premium customer, you choose a workspace from the Choose Workspace drop-down list when you create the activity.
* **What determines the settings available on the Goals & Settings page?** The available settings depend on whether you use Target or Analytics as the reporting source.

**Examples:**

* Selecting another audience for an A/B Test activity: you might limit entries to 50% of all visitors or 45% of your "Californians" audience.

**Related pages:**

* Other types of A/B Test activities (Auto-Allocate and Auto-Target): Types of A/B Testing activities (c-activities/t-test-ab/test-ab.md)
* Choosing the Form-Based Experience Composer: Form-Based Experience Composer (c-experiences/form-experience-composer.md)
* Information about the various composers: Experiences and Offers (c-experiences/experiences.md)
* Troubleshooting the Visual Experience Composer: Troubleshooting the Visual Experience Composer (c-experiences/c-visual-experience-composer/r-troubleshoot-composer/troubleshoot-composer.md)
* Choosing a workspace as a Target Premium customer: Target Premium customer (c-intro/intro.md)
* Choosing a workspace: workspace (administrating-target/c-user-management/property-channel/property-channel.md)
* Specifying the activity URL: activity URL (c-activities/t-test-ab/t-test-create-ab/ab-activity-url.md)
* Default URL of the account: configured with a default URL (administrating-target/visual-experience-composer-set-up.md)
* Adding and modifying experiences in the Visual Experience Composer: Add Experience (c-activities/t-test-ab/t-test-create-ab/ab-add-experience.md)
* Selecting the desired audience: select the desired audience (c-activities/t-test-ab/t-test-create-ab/ab-audience.md)
* Creating an audience that combines several audiences: Combine multiple audiences (c-target/combining-multiple-audiences.md)
* Creating a new audience that is not already in the Audience Library: create-audience workflow (c-target/c-audiences/audiences.md)
* Creating an audience that can be used in the current activity only: activity-specific audience (c-target/creating-activity-only-audience.md)
* Auto-Allocate traffic allocation method: Auto-Allocate overview (c-activities/automated-traffic-allocation/automated-traffic-allocation.md)
* Auto-Target traffic allocation method: Auto-Target overview (c-activities/auto-target/auto-target-to-optimize.md)
* Using Analytics as the reporting source: Analytics as the reporting source (c-integrating-target-with-mac/a4t/a4t.md)
* What you set on the Goals & Settings page: What you set on the Goals & Settings page (c-activities/t-test-ab/t-test-create-ab/ab-goals-and-settings.md)

**Personas:**

* **marketer:** Can create an A/B Test activity from the Activities list in the Visual Experience Composer, name the activity and specify its activity URL. Can design the experiences and add more experiences to the test. Can assign an audience and a visitor percentage to the activity, choose a traffic allocation method, specify the traffic allocation for each experience and configure goals and settings. Where: "Intents".

**Onboarding:**

* **Level:** Beginner, Intermediate
* **First minimal step:** From the Activities list, select Create Activity > A/B Test.
* **Success check:** After you create the activity, the Overview tab shows information about the activity, including a diagram of your activity.
* **Next:** To add and modify experiences in the Visual Experience Composer: Add Experience (c-activities/t-test-ab/t-test-create-ab/ab-add-experience.md); To review what you set on the Goals & Settings page: What you set on the Goals & Settings page (c-activities/t-test-ab/t-test-create-ab/ab-goals-and-settings.md)

+++

<!-- ai-section-version: 1 | source-hash: e1cc6585 -->
