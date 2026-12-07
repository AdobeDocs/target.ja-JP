---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** The page explains how to create an Auto-Target A/B Test activity in the Visual Experience Composer (VEC) by using the three-step guided workflow: build experiences, set targeting and traffic allocation, then configure goals and settings.

**Intents:**

* Create an Auto-Target A/B Test activity in the Visual Experience Composer.
* Name the activity and design its experiences.
* Assign an audience and a visitor percentage to the activity.
* Select the Auto-Target for personalized experiences traffic allocation method.
* Specify the goals and settings of the activity.

**Glossary:**

* **Auto-Target** *(product-specific)*: The feature used here to create an Auto-Target A/B Test activity, with the Auto-Target for personalized experiences traffic allocation method selected.
* **Visual Experience Composer (VEC)** *(product-specific)*: The composer used to create the activity directly on a Target-enabled page and to modify portions of the page within Target.
* **Form-Based Experience Composer**: The other composer offered in the Create A/B Test Activity dialog, next to Visual.
* **Single Page Application VEC**: A composer that Target offers in addition to the VEC and the Form-Based Experience Composer.
* **Experience A**: The control experience. You can delete it if you do not want to include a default site experience as an option.
* **Experience B**: The alternate experience that you add to your test.
* **All Visitors**: The default audience of the activity.
* **Audience Library**: Where an on-demand audience is saved so that it can be reused in other activities.
* **This activity only**: An option that creates an activity-specific audience, which is not saved to the Audience Library and can be used in the current activity only.
* **Traffic Allocation methods**: Manual (Default), Auto-Allocate to best experience, and Auto-Target for personalized experiences.
* **Manual (Default)**: Method where you specify the percentage of entrants that you want to see each experience.
* **Auto-Allocate to best experience**: Method where most activity entrants are automatically directed to higher-performing experiences, and some visitors are allocated to all experiences to maintain exploration of experiences and to recognize changes in performance trends.
* **Auto-Target for personalized experiences**: Method where Target uses advanced machine learning to personalize content and drive conversions by identifying multiple high-performing, marketer-defined experiences, and then serving the most tailored experience to visitors based on their individual customer profiles and past behaviors of similar visitors.
* **Goals & Settings**: The page where you tell Target how to measure the activity, with the sections Activity Settings, Reporting Settings, Advanced Settings, and Other Metadata.
* **Priority**: A setting of Activity Settings, used when several activities share a location and an audience.

**Guardrails:**

* With the Manual (Default) traffic allocation method, the total for all experiences must equal 100%.

**Applicability:**

* Applies: Auto-Target is available as part of the Target Premium solution.
* Does not apply: Auto-Target is not available in Target Standard without a Target Premium license.

**Terminology:**

* Canonical name: Visual Experience Composer — Acronym: VEC
* Canonical name: Analytics for Target — Acronym: A4T

**FAQ:**

* Q: Which license includes Auto-Target? A: Auto-Target is available as part of the Target Premium solution and is not available in Target Standard without a Target Premium license.
* Q: Which traffic allocation method creates an Auto-Target activity? A: In this scenario, you click Auto-Target for personalized experiences in the Traffic Allocation control.
* Q: What are Experience A and Experience B? A: Experience A is the control experience, and Experience B is the alternate experience that you add to your test.
* Q: Can I delete the control experience? A: Yes, you can delete Experience A if you do not want to include a default site experience as an option.
* Q: Which settings depend on the reporting source? A: The available settings on the Goals & Settings page depend on whether you use Target or Analytics as the reporting source.

**Examples:**

* Selecting another audience for the activity (Step 2): you might limit entries to 50% of all visitors or 45% of your "Californians" audience.

**Related pages:**

* Advanced features of the Target Premium license: Target Premium (c-intro/intro.md)
* Choosing the Form-Based Experience Composer: Form-Based Experience Composer (c-experiences/form-experience-composer.md)
* The various composers, including the Single Page Application VEC: Experiences and Offers (c-experiences/experiences.md)
* Troubleshooting information about the VEC: Troubleshooting the Visual Experience Composer (c-experiences/c-visual-experience-composer/r-troubleshoot-composer/troubleshoot-composer.md)
* Choosing a workspace as a Target Premium customer: workspace (administrating-target/c-user-management/property-channel/property-channel.md)
* Specifying the Enter Activity URL: activity URL (c-activities/t-test-ab/t-test-create-ab/ab-activity-url.md)
* Account configured with a default URL: configured with a default URL (administrating-target/visual-experience-composer-set-up.md)
* Adding and modifying experiences in the Visual Experience Composer: Add Experience (c-activities/t-test-ab/t-test-create-ab/ab-add-experience.md)
* Selecting the desired audience: select the desired audience (c-activities/t-test-ab/t-test-create-ab/ab-audience.md)
* Creating an audience that combines several audiences: Combine multiple audiences (c-target/combining-multiple-audiences.md)
* Creating a new audience that is not already in the Audience Library: create-audience workflow (c-target/c-audiences/create-audience.md)
* Creating an audience for the current activity only: activity-specific audience (c-target/creating-activity-only-audience.md)
* More information about the Auto-Allocate to best experience method: Auto-Allocate overview (c-activities/automated-traffic-allocation/automated-traffic-allocation.md)
* More information about the Auto-Target for personalized experiences method: Auto-Target overview (c-activities/auto-target/auto-target-to-optimize.md)
* Settings that depend on Analytics as the reporting source: Analytics as the reporting source (c-integrating-target-with-mac/a4t/a4t.md)
* Specifying the goals and settings of the activity: goals and settings (c-activities/t-test-ab/t-test-create-ab/ab-goals-and-settings.md)
* Using Analytics for Target (A4T) with this activity: A4T support for Auto-Allocate and Auto-Target activities (c-integrating-target-with-mac/a4t/a4t-at-aa.md)

**Personas:**

* **marketer:** Can create an Auto-Target A/B Test activity in the Visual Experience Composer. The workflow has three steps: build experiences, set targeting and traffic allocation, then configure goals and settings. Can name the activity, keep or delete Experience A (the control), modify Experience B and add more experiences. Can assign an audience (All Visitors by default) with a visitor percentage, for example 50% of all visitors or 45% of a "Californians" audience. Can select Auto-Target for personalized experiences as the traffic allocation method. Can set Activity Settings, Reporting Settings, Advanced Settings and Other Metadata. The page states that Auto-Target is available as part of Target Premium and is not available in Target Standard without a Target Premium license. Where: "Step 2: Set targeting and traffic allocation".

**Onboarding:**

* **Level:** Intermediate
* **First minimal step:** From the Activities list, select Create Activity > A/B Test, then choose Visual as your Experience Composer.
* **Success check:** After you create the activity, the Overview tab shows information about the activity, including a diagram of your activity.
* **Next:** More information about the Auto-Target for personalized experiences method: Auto-Target overview (c-activities/auto-target/auto-target-to-optimize.md); Using Analytics for Target (A4T) with this activity: A4T support for Auto-Allocate and Auto-Target activities (c-integrating-target-with-mac/a4t/a4t-at-aa.md)

+++

<!-- ai-section-version: 1 | source-hash: 6888f20f -->
