---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** This page explains how to create a manual A/B Test activity in the Visual Experience Composer (VEC) by building experiences, setting targeting and traffic allocation, and configuring goals and settings.

**Intents:**

* Create a manual A/B Test activity directly on a Target-enabled page in the Visual Experience Composer.
* Choose an Experience Composer and specify the activity URL.
* Design the control experience and alternate experiences of the test.
* Select an audience, a visitor percentage and a traffic allocation method for the activity.
* Configure goals and settings so that Target measures the activity.

**Glossary:**

* **Visual Experience Composer (VEC)** *(product-specific)*: the Target composer in which the A/B Test activity is created on a Target-enabled page, and in which page sections are modified.
* **Manual (Default) A/B Test activity** *(product-specific)*: the type of A/B Test activity this page describes. Target provides two additional types of A/B Test activities: Auto-Allocate and Auto-Target.
* **Experience A**: the control experience. It can be deleted if you do not want to include a default site experience as an option.
* **Experience B**: the alternate experience that you add to your test.
* **Form-Based Experience Composer**: the alternative to the Visual option in the Create A/B Test Activity dialog.
* **Single Page Application VEC** *(product-specific)*: a further composer that Target offers in addition to the VEC and the Form-Based Experience Composer.
* **All Visitors**: the audience set by default for the activity.
* **Audience Library**: the location where an on-demand audience is saved so that it can be reused in other activities.
* **This activity only**: the option that creates an activity-specific audience, which is not saved to the Audience Library.
* **Traffic Allocation methods**: Manual (Default), Auto-Allocate to best experience and Auto-Target for personalized experiences.
* **Goals & Settings page**: the third step of the guided workflow. Its sections are Activity Settings, Reporting Settings, Advanced Settings and Other Metadata.
* **Priority**: a setting in Activity Settings, used when several activities share a location and an audience.
* **Overview tab**: the tab that shows information about the activity, including a diagram of the activity, after you create it.

**Guardrails:**

* With the Manual (Default) traffic allocation method, the total for all experiences must equal 100%.

**Terminology:**

* Canonical name: Visual Experience Composer — Acronym: VEC

**FAQ:**

* **What are the steps to create a manual A/B Test activity?** The activity follows the three-step guided workflow in the VEC: build experiences, set targeting and traffic allocation, then configure goals and settings.
* **Which audience does the activity use by default?** The All Visitors audience is set as the default. You can select another audience for the activity.
* **Can I delete Experience A?** Yes. Experience A is the control experience, and you can delete it if you do not want to include a default site experience as an option.
* **How do I add more experiences to the test?** Click the Add icon in the Visual Experience Composer.
* **What must the traffic allocation add up to?** With the Manual (Default) method, the total for all experiences must equal 100%.
* **What is the difference between the Audience Library and This activity only options?** An audience created with the Audience Library option is saved and can be reused in other activities. An audience created with This activity only is not saved to the Audience Library and can be used in the current activity only.

**Examples:**

* Audience and visitor percentage: you might limit entries to 50% of all visitors or 45% of your "Californians" audience.

**Related pages:**

* For the types of A/B Test activities: Types of A/B Testing activities (c-activities/t-test-ab/test-ab.md)
* For the Form-Based Experience Composer: Form-Based Experience Composer (c-experiences/form-experience-composer.md)
* For the various composers: Experiences and Offers (c-experiences/experiences.md)
* For troubleshooting information about the VEC: Troubleshooting the Visual Experience Composer (c-experiences/c-visual-experience-composer/r-troubleshoot-composer/troubleshoot-composer.md)
* For Target Premium customers who choose a workspace: Target Premium customer (c-intro/intro.md)
* For the workspace choice: workspace (administrating-target/c-user-management/property-channel/property-channel.md)
* For the activity URL: activity URL (c-activities/t-test-ab/t-test-create-ab/ab-activity-url.md)
* For an account configured with a default URL: configured with a default URL (administrating-target/visual-experience-composer-set-up.md)
* For adding and modifying experiences in the Visual Experience Composer: Add Experience (c-activities/t-test-ab/t-test-create-ab/ab-add-experience.md)
* For selecting an audience: select the desired audience (c-activities/t-test-ab/t-test-create-ab/ab-audience.md)
* For an audience that combines several audiences: Combine multiple audiences (c-target/combining-multiple-audiences.md)
* For creating a new audience that is not already in the Audience Library: create-audience workflow (c-target/c-audiences/create-audience.md)
* For an audience used in the current activity only: activity-specific audience (c-target/creating-activity-only-audience.md)
* For the Auto-Allocate traffic allocation method: Auto-Allocate overview (c-activities/automated-traffic-allocation/automated-traffic-allocation.md)
* For the Auto-Target traffic allocation method: Auto-Target overview (c-activities/auto-target/auto-target-to-optimize.md)
* For Analytics as the reporting source: Analytics as the reporting source (c-integrating-target-with-mac/a4t/a4t.md)
* For the settings of the Goals & Settings page: What you set on the Goals & Settings page (c-activities/t-test-ab/t-test-create-ab/ab-goals-and-settings.md)

**Personas:**

* **marketer:** Can create a manual A/B Test activity in the Visual Experience Composer on a Target-enabled page by choosing an Experience Composer, specifying the activity URL and naming the activity. Can design Experience A (the control, which can be deleted) and Experience B, and add more experiences with the Add icon. Can select an audience (All Visitors is the default), set the visitor percentage, choose a traffic allocation method (Manual (Default), Auto-Allocate to best experience or Auto-Target for personalized experiences). Can configure Activity Settings, Reporting Settings, Advanced Settings and Other Metadata on the Goals & Settings page. The page states that with the Manual (Default) method the total for all experiences must equal 100%. Where: "Step 2: Set targeting and traffic allocation".

**Onboarding:**

* **Level:** Beginner, Intermediate
* **First minimal step:** From the Activities list, select Create Activity > A/B Test, choose your Experience Composer, specify the activity URL and select Create.
* **Success check:** After you create the activity, the Overview tab shows information about the activity, including a diagram of your activity.

+++

<!-- ai-section-version: 1 | source-hash: abc6bc5d -->
