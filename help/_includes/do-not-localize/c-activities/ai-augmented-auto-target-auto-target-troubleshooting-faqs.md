---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** This page answers frequently asked questions (FAQs) and describes troubleshooting steps for Auto-Target activities in Adobe Target, covering setup, traffic allocation, model building, reporting, and common problems such as slow model building, no lift, and dependent metrics that never convert.

**Intents:**

* Find best practices to set up an Auto-Target activity.
* Decide on the traffic allocation split between control and personalized experiences.
* Understand how long models take to build and when personalization begins.
* Troubleshoot an Auto-Target activity that takes too long to build models or does not generate any lift.
* Decide when to stop an Auto-Target activity, and whether to change the goal metric or use Reset Report Data.
* Select a specific experience to be used as control.

**Glossary:**

* **Revenue per Visit (RPV):** a success metric of an Auto-Target activity, written RPV on the page *(product-specific)*.
* **AUC:** the metric used for the offline evaluation, on hold-out "test" data, of the quality of a model built by Auto-Target *(product-specific)*.
* **Model:** Auto-Target builds one model per experience (models are built on a per-experience basis) *(product-specific)*.

**Guardrails:**

* Auto-Target does not attempt to build a personalized model for a given experience until there are at least 50 conversions for that experience.
* If the model built is of insufficient quality (as determined by offline evaluation on hold-out "test" data, using AUC), the model is not used to serve traffic in a personalized manner.
* Replacing one experience with another means that sufficient traffic (at least 50 conversions) must be collected for the new experience before the personalized models can be rebuilt.
* After an activity is live, Auto-Target considers up to the last 45 days of randomly served data when it attempts to build models, for example control traffic, plus some extra randomly served data held out by the algorithm.
* There must be at least two models built within an activity for personalization to begin.
* Revenue per Visit (RPV) typically needs at least 1,000 conversions per experience for an activity to work, compared to conversion.
* Only visitors who qualify for and view the Auto-Target activity are counted in reporting.
* Reset Report Data removes the visible reporting data, but does not remove all training records from the Auto-Target model.

**Applicability:**

* The recommendation not to change the goal metric midway through an activity applies to Auto-Allocate, Auto-Target, and Automated Personalization activities that use either Target or Analytics (A4T) as the reporting source.
* The guidance not to use Reset Report Data also applies to Auto-Allocate and Automated Personalization activities.

**Terminology:**

* Canonical name: Auto-Target
* Acronym: AT (Auto-Target)
* Acronym: AP (Automated Personalization)
* Acronym: RPV (Revenue per Visit)

**FAQ:**

* **How long should I wait for models to build?** The time it takes for the models to build in an Auto-Target activity typically depends on the traffic to the selected activity locations and the conversion rates associated with the activity success metric. When Revenue per Visit is the success metric, these activities typically require more data to build models, because the variance in visit revenue is typically higher than in conversion rate.
* **One model is built in my activity. Are the visits to that experience personalized?** No. There must be at least two models built within the activity for personalization to begin.
* **When can I start looking at the results of my Auto-Target activity?** You can begin looking at the results after at least two experiences have models built (green checkmark).
* **If a visitor does not see the Auto-Target activity and converts, does the conversion count in my activity?** No. Only visitors who qualify for and view the Auto-Target activity are counted in reporting.
* **Can I specify a specific experience to be used as control?** Yes. You can select an experience to be used as control while you create an Automated Personalization (AP) or Auto-Target (AT) activity. This feature lets you route the entire control traffic to a specific experience, based on the traffic-allocation percentage configured in the activity, so that you can evaluate the performance reports of the personalized traffic against the control traffic to that one experience.
* **What happens if I remove a single experience from an Auto-Target activity?** Target builds one model per experience, so removing one experience means that Target builds one fewer model and does not affect the models for the other experiences.

**Troubleshooting:**

* **My Auto-Target activity is taking too long to build models.** Solution: review the activity setup and see whether there are any changes you are willing to make to improve the speed at which models build. If the success metric is set to RPV, consider changing to conversion: conversion activities tend to require less traffic to build models, and activity data is not lost if you change the success metric from RPV to conversion. If the success metric is far down the sales funnel from the activity experiences, a lower activity conversion rate increases the traffic requirements for models to build, because a minimum number of conversions is required. Decreasing the number of experiences in an activity lessens the time to build models. The more traffic and conversions in the activity locations, the quicker the models build, so consider a higher-traffic page.
* **My Auto-Target activity is not generating any lift.** Four factors are required for an Auto-Target activity to generate lift: the offers must be different enough to influence visitors; the offers must be located somewhere that makes a difference to the optimization goal; there must be enough traffic and statistical "power" in the test to detect the lift; the personalization algorithm must work well. Solution: first, make sure that the activity is personalizing traffic. If models are not built for all of the experiences, the activity is still randomly serving a significant portion of visits to attempt to build all models as quickly as possible, and if models are not built, Auto-Target is not personalizing traffic. Next, make sure that the offers and the activity locations truly make a difference to the overall response rates, using a simple, non-personalized A/B test: compute the sample sizes ahead of time to ensure that there is enough power to see a reasonable lift, and run the A/B test for a fixed duration without stopping it or making any changes. If the A/B test results show statistically significant lift on one or more of the experiences, it is likely that a personalized activity works. Personalization can work even if there are no differences in the overall response rates of the experiences. Typically, the issue stems from the offers and locations not having a large enough impact on the optimization goal to be detected with statistical significance.
* **Any metric dependent on a conversion metric never converts.** This is expected. In an Auto-Target activity, once a conversion metric (whether optimization goal or post goal) is converted, the user is released from the experience, and the activity is restarted.

**Examples:**

* Dependent metric that never converts (Auto-Target activity): an activity has a conversion metric (C1) and an additional metric (A1), and A1 depends on C1. When a visitor enters the activity for the first time, and the criteria for converting A1 and C1 are not met, metric A1 is not converted due to the success metric dependency. If the visitor converts C1 and then converts A1, A1 is still not converted, because when C1 is converted, the visitor is released.
* Removing an experience (Auto-Target activity): with eight experiences, removing the one whose performance you do not like does not affect the models for the seven remaining experiences.

**Best practices:**

* Decide whether the business value of a Revenue per Visit (RPV) success metric is worth the additional traffic requirements.
* Decide on the allocation between control and personalized experiences before you begin the activity, based on your goals.
* Determine whether you have sufficient traffic to the page where your Auto-Target activity runs for the personalization models to build in a reasonable amount of time.
* If you are testing the personalization algorithm, do not change experiences or add or remove profile attributes while the activity is live.
* Consider completing an A/B activity between the offers and locations that you plan to use in your Auto-Target activity, to ensure that the locations and offers have an impact on the optimization goal. If an A/B activity fails to demonstrate a significant difference, Auto-Target likely also fails to generate lift. If an A/B test shows no statistically significant differences between experiences, it is likely that the offers are not sufficiently different from each other, the locations selected do not impact the success metric, or the optimization goal is too far in the conversion funnel to be affected by the chosen offers.
* Do not make substantial changes to the experiences during the activity.
* Traffic allocation depends on what you want to accomplish. To personalize as much traffic as possible, you can stay with 90% targeted allocation and 10% control for the lifetime of the activity. To run an experiment that compares how the personalization algorithms do versus the control, a 50/50 split is best for the lifetime of the activity. The best practice is to maintain the traffic-allocation split for the lifetime of the activity, so that visitors do not switch between targeted and control experiences.
* Auto-Target can be used as "always on" personalization that constantly optimizes. Especially for evergreen content, there is no need to stop your Auto-Target activity. If you want to make substantial changes to the content, the best practice is to start a new activity, so that other users who review reports do not confuse or relate past results with different content.
* Adobe does not recommend that you change the goal metric midway through an activity. Although it is possible to change the goal metric during an activity using the Target UI, you should always start a new activity. Adobe does not guarantee what happens if you change the goal metric in an activity after it is running.
* Using the Reset Report Data option for Auto-Target activities is not recommended. Instead, create a new activity and deactivate the original activity.

**Related pages:**

* Selecting an experience to be used as control while you create an Automated Personalization (AP) or Auto-Target (AT) activity: Automated Personalization (c-activities/t-automated-personalization/automated-personalization.md)
* Selecting an experience to be used as control while you create an Automated Personalization (AP) or Auto-Target (AT) activity: Auto-Target (c-activities/auto-target/auto-target-to-optimize.md)
* Routing the entire control traffic to a specific experience: Use a specific experience as control (c-activities/t-automated-personalization/experience-as-control.md)

**Personas:**

* **marketer:** Can select an experience to be used as control while creating an Automated Personalization or Auto-Target activity, which routes the entire control traffic to that experience based on the traffic-allocation percentage configured in the activity. Can begin looking at the results after at least two experiences have models built (green checkmark). Can remove a single experience, which does not affect the models for the other experiences. The page states that Auto-Target does not attempt to build a personalized model for a given experience until there are at least 50 conversions for that experience. Where: "Frequently asked questions".

**Onboarding:**

* **Level:** Intermediate, Experienced
* **First minimal step:** Decide on the allocation between control and personalized experiences before you begin the activity, based on your goals.
* **Next:** Route the entire control traffic to a specific experience: Use a specific experience as control (c-activities/t-automated-personalization/experience-as-control.md)

+++

<!-- ai-section-version: 1 | source-hash: 20e40827 -->
