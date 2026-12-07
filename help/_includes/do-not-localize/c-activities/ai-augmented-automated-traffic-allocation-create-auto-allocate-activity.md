---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** Explains how to create an Auto-Allocate A/B Test activity in the Visual Experience Composer (VEC) by building experiences, setting targeting and the Auto-Allocate to best experience traffic allocation method, then configuring goals and settings.

**Intents:**

* Create an Auto-Allocate A/B Test activity directly on a Target-enabled page in the Visual Experience Composer.
* Name the activity and build the experiences to test against the control.
* Choose an audience and the percentage of qualifying visitors that enter the activity.
* Choose the Auto-Allocate to best experience traffic allocation method and specify the traffic allocation for each experience.
* Set goals and settings, such as Activity Settings, Reporting Settings, Advanced Settings and Other Metadata.

**Glossary:**

* **Auto-Allocate** *(product-specific)*: One of the three types of A/B Test activities in Target, next to Manual (Default) and Auto-Target.
* **Auto-Allocate to best experience** *(product-specific)*: The traffic allocation method in which most activity entrants are automatically directed to higher-performing experiences, while some visitors are allocated to all experiences to maintain exploration of experiences and to recognize changes in performance trends.
* **Manual (Default)** *(product-specific)*: The traffic allocation method in which you specify the percentage of entrants that see each experience.
* **Auto-Target for personalized experiences** *(product-specific)*: The traffic allocation method in which Target uses advanced machine learning to personalize content and drive conversions by identifying multiple high-performing, marketer-defined experiences, and then serving the most tailored experience to visitors based on their individual customer profiles and past behaviors of similar visitors.
* **Experience A** *(product-specific)*: The control experience. You can delete it if you do not want to include a default site experience as an option.
* **Experience B** *(product-specific)*: The alternate experience that you add to your test.
* **Visual Experience Composer (VEC)** *(product-specific)*: The composer used to create the activity directly on a Target-enabled page and to modify portions of the page within Target.
* **All Visitors** *(product-specific)*: The audience set as the default for the activity.
* **Audience Library** *(product-specific)*: Where an on-demand audience is saved so that it can be reused in other activities.
* **This activity only** *(product-specific)*: An activity-specific audience that is not saved to the Audience Library and can be used in the current activity only.
* **Priority** *(product-specific)*: A setting in Activity Settings, used when several activities share a location and an audience.

**Guardrails:**

* With the Manual (Default) traffic allocation method, the total for all experiences must equal 100%.

**Terminology:**

* Canonical name: Visual Experience Composer — Acronym: VEC
* Canonical name: Analytics for Target — Acronym: A4T
* Canonical name: Auto-Allocate A/B Test activity — variants: Auto-Allocate activity
* Do not confuse: "Auto-Allocate" ≠ "Manual (Default)" ≠ "Auto-Target" (the page presents them as three types of A/B Test activities)

**FAQ:**

* **Which tool do I use to create an Auto-Allocate activity?** Use the Visual Experience Composer (VEC) in Adobe Target. You can also choose the Form-Based Experience Composer in the Create A/B Test Activity dialog.
* **What are the steps of the guided workflow?** Build experiences, set targeting and traffic allocation, and configure goals and settings.
* **Which audience is used by default?** The All Visitors audience is set as the default.
* **Which traffic allocation method do I choose for an Auto-Allocate activity?** Select Auto-Allocate to best experience.
* **Can I delete Experience A?** Yes, you can delete it if you do not want to include a default site experience as an option.
* **What do I set on the Goals & Settings page?** You tell Target how to measure the activity. The available settings depend on whether you use Target or Analytics as the reporting source.

**Related pages:**

* For the other types of A/B Test activities (Manual (Default) and Auto-Target): Types of A/B Testing activities (c-activities/t-test-ab/test-ab.md)
* For the Form-Based Experience Composer: Form-Based Experience Composer (c-experiences/form-experience-composer.md)
* For the various composers: Experiences and Offers (c-experiences/experiences.md)
* For troubleshooting information about the VEC: Troubleshooting the Visual Experience Composer (c-experiences/c-visual-experience-composer/r-troubleshoot-composer/troubleshoot-composer.md)
* For specifying the activity URL: activity URL (c-activities/t-test-ab/t-test-create-ab/ab-activity-url.md)
* For adding and modifying experiences in the Visual Experience Composer: Add Experience (c-activities/t-test-ab/t-test-create-ab/ab-add-experience.md)
* For selecting the desired audience: select the desired audience (c-activities/t-test-ab/t-test-create-ab/ab-audience.md)
* For combining several audiences: Combine multiple audiences (c-target/combining-multiple-audiences.md)
* For creating a new audience: create-audience workflow (c-target/c-audiences/create-audience.md)
* For an audience that can be used in the current activity only: activity-specific audience (c-target/creating-activity-only-audience.md)
* For the Auto-Allocate to best experience method: Auto-Allocate overview (c-activities/automated-traffic-allocation/automated-traffic-allocation.md)
* For the Auto-Target for personalized experiences method: Auto-Target overview (c-activities/auto-target/auto-target-to-optimize.md)
* For the goals and settings of the activity: goals and settings (c-activities/t-test-ab/t-test-create-ab/ab-goals-and-settings.md)
* For using Analytics for Target (A4T) with this activity: A4T support for Auto-Allocate and Auto-Target activities (c-integrating-target-with-mac/a4t/a4t-at-aa.md)
* For using Target reporting in Adobe Customer Journey Analytics with this activity: Target reporting in Adobe Customer Journey Analytics (c-integrating-target-with-mac/cja/target-reporting-in-cja.md)

**Personas:**

* **marketer:** Can create an Auto-Allocate A/B Test activity in the Visual Experience Composer by choosing Create Activity > A/B Test, entering the activity URL and naming the activity. Can keep Experience A as the control or delete it, modify Experience B and add more experiences. Can keep the default All Visitors audience or select another one, set the Visitor Percentage and choose the traffic allocation method Auto-Allocate to best experience, which directs most entrants to higher-performing experiences. Can specify the traffic allocation for each experience. Can set Activity Settings, Reporting Settings, Advanced Settings and Other Metadata on the Goals & Settings page, then select Save & Close or Save. The page states that with the Manual (Default) method the total for all experiences must equal 100%. Where: "Step 2: Set targeting and traffic allocation".

**Onboarding:**

* **Level:** Intermediate
* **First minimal step:** From the Activities list, select Create Activity > A/B Test, choose the Visual composer, specify the activity URL and select Create.
* **Success check:** After you create the activity, the Overview tab shows information about the activity, including a diagram of your activity.

+++

<!-- ai-section-version: 1 | source-hash: 006c2fac -->
