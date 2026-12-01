---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** Explains how to use the Visual Experience Composer (VEC) in Adobe Target to create an Auto-Allocate A/B Test activity by building experiences, setting targeting and traffic allocation, and configuring goals and settings.

**Intents:**

* Create an Auto-Allocate A/B Test activity in the VEC.
* Name the activity and add or delete experiences.
* Select an audience and the percentage of qualifying visitors that enter the activity.
* Choose the Auto-Allocate to best experience traffic allocation method and specify the traffic allocation for each experience.
* Configure the goals and settings of the activity.

**Glossary:**

* **Auto-Allocate to best experience** *(product-specific)*: a traffic allocation method where most activity entrants are automatically directed to higher-performing experiences, and some visitors are allocated to all experiences, to maintain exploration of experiences and to recognize changes in performance trends.
* **Manual (Default)** *(product-specific)*: a traffic allocation method where you specify the percentage of entrants that you want to see each experience.
* **Auto-Target for personalized experiences** *(product-specific)*: a traffic allocation method where Target uses advanced machine learning to personalize content and drive conversions by identifying multiple high-performing, marketer-defined experiences, and then serving the most tailored experience to visitors based on their individual customer profiles and past behaviors of similar visitors.
* **Experience A** *(product-specific)*: the control experience of a new activity in the VEC.
* **Experience B** *(product-specific)*: the alternate experience that you add to your test.
* **Audience Library** *(product-specific)*: where an on-demand audience is saved so that it can be reused in other activities.
* **This activity only** *(product-specific)*: the option that creates an activity-specific audience, which is not saved to the Audience Library and can be used in the current activity only.

**Guardrails:**

* With the Manual (Default) traffic allocation method, the total for all experiences must equal 100%.

**Terminology:**

* Canonical name: Visual Experience Composer
* Acronym: VEC (Visual Experience Composer)
* Acronym: A4T (Analytics for Target)
* Variants: "Adobe Target" = "Target"

**FAQ:**

* **Which composers can I choose when I create the activity?** In the Create A/B Test Activity dialog, you choose Visual or Form-Based Experience Composer.
* **What is Experience A?** Experience A is the control experience, and you can delete it if you do not want to include a default site experience as an option.
* **How do I add more experiences to the test?** Click the Add icon.
* **What does the Auto-Allocate to best experience method do?** Most activity entrants are automatically directed to higher-performing experiences, and some visitors are allocated to all experiences.
* **Which audience does the activity use by default?** The All Visitors audience is set as the default.
* **Which other types of A/B Test activities does Target provide?** Target provides Manual (Default) and Auto-Target.

**Examples:**

* When you select another audience for the activity, you might limit entries to 50% of all visitors or 45% of your "Californians" audience.

**Related pages:**

* Other types of A/B Test activities (Manual (Default) and Auto-Target): Types of A/B Testing activities (c-activities/t-test-ab/test-ab.md)
* Choosing the Form-Based Experience Composer: Form-Based Experience Composer (c-experiences/form-experience-composer.md)
* Information about the various composers: Experiences and Offers (c-experiences/experiences.md)
* Troubleshooting the VEC: Troubleshooting the Visual Experience Composer (c-experiences/c-visual-experience-composer/r-troubleshoot-composer/troubleshoot-composer.md)
* Target Premium customers choosing a workspace: Target Premium customer (c-intro/intro.md)
* Choosing a workspace: workspace (administrating-target/c-user-management/property-channel/property-channel.md)
* Specifying the activity URL: activity URL (c-activities/t-test-ab/t-test-create-ab/ab-activity-url.md)
* Account configured with a default URL: configured with a default URL (administrating-target/visual-experience-composer-set-up.md)
* Adding and modifying experiences in the VEC: Add Experience (c-activities/t-test-ab/t-test-create-ab/ab-add-experience.md)
* Selecting the audience: select the desired audience (c-activities/t-test-ab/t-test-create-ab/ab-audience.md)
* Creating an audience that combines several audiences: Combine multiple audiences (c-target/combining-multiple-audiences.md)
* Creating a new audience that is not already in the Audience Library: create-audience workflow (c-target/c-audiences/audiences.md)
* Creating an audience for the current activity only: activity-specific audience (c-target/creating-activity-only-audience.md)
* More information about the Auto-Allocate to best experience method: Auto-Allocate overview (c-activities/automated-traffic-allocation/automated-traffic-allocation.md)
* More information about the Auto-Target for personalized experiences method: Auto-Target overview (c-activities/auto-target/auto-target-to-optimize.md)
* Settings that depend on using Analytics as the reporting source: Analytics as the reporting source (c-integrating-target-with-mac/a4t/a4t.md)
* Specifying the goals and settings of the activity: goals and settings (c-activities/t-test-ab/t-test-create-ab/ab-goals-and-settings.md)
* Using A4T with this activity: A4T support for Auto-Allocate and Auto-Target activities (c-integrating-target-with-mac/a4t/a4t-at-aa.md)
* Using Target reporting in Adobe Customer Journey Analytics with this activity: Target reporting in Adobe Customer Journey Analytics (c-integrating-target-with-mac/cja/target-reporting-in-cja.md)

**Personas:**

* **marketer:** Can select another audience than the default All Visitors, choose the percentage of qualifying visitors that enter the activity, choose the Auto-Allocate to best experience traffic allocation method, and specify the traffic allocation for each experience. The page states that with the Manual (Default) method, the total for all experiences must equal 100%. Where: "Step 2: Set targeting and traffic allocation".

**Onboarding:**

* **Level:** Intermediate
* **First minimal step:** From the Activities list, select Create Activity > A/B Test.
* **Success check:** After you create the activity, the Overview tab shows information about the activity, including a diagram of your activity.
* **Next:** To use Analytics for Target with this activity: A4T support for Auto-Allocate and Auto-Target activities (c-integrating-target-with-mac/a4t/a4t-at-aa.md)

+++

<!-- ai-section-version: 1 | source-hash: d945de38 -->
