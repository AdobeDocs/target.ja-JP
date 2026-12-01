---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** This page explains how to create an Auto-Target A/B Test activity in the Visual Experience Composer (VEC), by building experiences, setting targeting and choosing the Auto-Target traffic allocation method, then configuring goals and settings.

**Intents:**

* Create an Auto-Target A/B Test activity in the Visual Experience Composer.
* Choose an Experience Composer and name the activity.
* Add experiences to the activity and choose an audience and its visitor percentage.
* Choose the traffic allocation method and specify the traffic allocation for each experience.
* Configure the goals and settings of the activity.

**Glossary:**

* **Auto-Target for personalized experiences** *(product-specific)*: a traffic allocation method where Target uses advanced machine learning to personalize content and drive conversions by identifying multiple high-performing, marketer-defined experiences, and then serving the most tailored experience to visitors based on their individual customer profiles and past behaviors of similar visitors.
* **Visual Experience Composer (VEC)**: the composer in Adobe Target used to create the activity directly on a Target-enabled page and to modify portions of the page within Target.
* **Experience A**: the control experience.
* **Experience B**: the alternate experience that you add to the test.
* **Manual (Default)** *(product-specific)*: a traffic allocation method where you specify the percentage of entrants that you want to see each experience.
* **Auto-Allocate to best experience** *(product-specific)*: a traffic allocation method where most activity entrants are automatically directed to higher-performing experiences, and some visitors are allocated to all experiences, to maintain exploration of experiences and to recognize changes in performance trends.
* **All Visitors**: the audience set as the default for the activity.
* **Audience Library**: where an on-demand audience is saved so that it can be reused in other activities.
* **This activity only**: an activity-specific audience that is not saved to the Audience Library and can be used in the current activity only.

**Guardrails:**

* With the **Manual (Default)** traffic allocation method, the total for all experiences must equal 100%.

**Prerequisites and permissions:**

* Auto-Target is available as part of the Target Premium solution. The feature is not available in Target Standard without a Target Premium license.

**Terminology:**

* Canonical name: Auto-Target activity (created as an **A/B Test** activity)
* Acronym: VEC (Visual Experience Composer)
* Acronym: A4T (Analytics for Target)

**FAQ:**

* **Which composers can I choose when I create the activity?** In the **Create A/B Test Activity** dialog, you choose **Visual** or **Form-Based Experience Composer**. Target also offers the **Single Page Application** VEC.
* **Is Auto-Target available in Target Standard?** Auto-Target is available as part of the Target Premium solution, and it is not available in Target Standard without a Target Premium license.
* **Can I delete Experience A?** Yes. Experience A is the control experience, and you can delete it if you do not want to include a default site experience as an option.
* **How do I add more experiences to the test?** Click the Add icon in the Visual Experience Composer.
* **Which traffic allocation method do I choose for Auto-Target?** Click Traffic Allocation, then click **Auto-Target for personalized experiences** in the right pane.
* **Does the activity use a default audience?** Yes. The **All Visitors** audience is set as the default, and you can select another audience for the activity.

**Examples:**

* Audience and visitor percentage: you might limit entries to 50% of all visitors or 45% of your "Californians" audience.

**Related pages:**

* For the advanced features that the Target Premium license provides: Target Premium (c-intro/intro.md)
* For the Form-Based Experience Composer option: Form-Based Experience Composer (c-experiences/form-experience-composer.md)
* For the various composers: Experiences and Offers (c-experiences/experiences.md)
* For troubleshooting information about the VEC: Troubleshooting the Visual Experience Composer (c-experiences/c-visual-experience-composer/r-troubleshoot-composer/troubleshoot-composer.md)
* For choosing a workspace as a Target Premium customer: workspace (administrating-target/c-user-management/property-channel/property-channel.md)
* For specifying the activity URL: activity URL (c-activities/t-test-ab/t-test-create-ab/ab-activity-url.md)
* For an account configured with a default URL: configured with a default URL (administrating-target/visual-experience-composer-set-up.md)
* For adding and modifying experiences in the Visual Experience Composer: Add Experience (c-activities/t-test-ab/t-test-create-ab/ab-add-experience.md)
* For selecting the desired audience: select the desired audience (c-activities/t-test-ab/t-test-create-ab/ab-audience.md)
* For creating an audience that combines several audiences: Combine multiple audiences (c-target/combining-multiple-audiences.md)
* For the create-audience workflow: create-audience workflow (c-target/c-audiences/audiences.md)
* For an activity-specific audience: activity-specific audience (c-target/creating-activity-only-audience.md)
* For the Auto-Allocate to best experience method: Auto-Allocate overview (c-activities/automated-traffic-allocation/automated-traffic-allocation.md)
* For the Auto-Target for personalized experiences method: Auto-Target overview (c-activities/auto-target/auto-target-to-optimize.md)
* For using Analytics as the reporting source or Analytics for Target (A4T): Analytics for Target (c-integrating-target-with-mac/a4t/a4t.md)
* For the goals and settings of the activity: goals and settings (c-activities/t-test-ab/t-test-create-ab/ab-goals-and-settings.md)
* For using A4T with this activity: A4T support for Auto-Allocate and Auto-Target activities (c-integrating-target-with-mac/a4t/a4t-at-aa.md)

**Personas:**

* **marketer:** Can select an audience other than the default All Visitors and choose the percentage of qualifying visitors that enter the activity. Can choose a traffic allocation method: Manual (Default), Auto-Allocate to best experience or Auto-Target for personalized experiences. Can specify the traffic allocation for each experience. The page states that with the Manual (Default) method, the total for all experiences must equal 100%. Where: "Step 2: Set targeting and traffic allocation".

**Onboarding:**

* **Level:** Intermediate
* **First minimal step:** From the Activities list, select Create Activity > A/B Test.
* **Success check:** After you create the activity, the Overview tab shows information about the activity, including a diagram of your activity.
* **Next:** To learn more about the Auto-Target method: Auto-Target overview (c-activities/auto-target/auto-target-to-optimize.md); To use Analytics for Target with this activity: A4T support for Auto-Allocate and Auto-Target activities (c-integrating-target-with-mac/a4t/a4t-at-aa.md)

+++

<!-- ai-section-version: 1 | source-hash: fbe2b3d9 -->
