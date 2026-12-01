---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** This page explains how to choose a randomly served experience or a specific experience as the control of an Automated Personalization (AP) or Auto-Target (AT) activity, and what to consider when you use a specific experience as the control.

**Intents:**

* Choose between a randomly served control and a specific experience as the control of an Automated Personalization or Auto-Target activity.
* Understand how the control affects how visitor traffic is served in Automated Personalization and Auto-Target activities, compared with a manual A/B Test.
* Know what to consider before changing, deleting or adding to a live activity that uses a specific experience as the control.
* Know where lift and confidence information is available in the reports of an Automated Personalization activity, depending on the control selected.
* Specify a specific experience as the control and set the traffic allocation for it.

**Glossary:**

* **Control** *(product-specific)*: The traffic and experience against which the performance reports of the personalized traffic are evaluated in an Automated Personalization or Auto-Target activity. The control traffic is routed to the relevant experiences based on the traffic allocation percentage configured in the activity.
* **Randomly served** *(product-specific)*: A control option where the control percentage of traffic randomly serves all experiences in the activity, without considering the profile of the visitor. It works like an A/B Test within the activity and shows the non-personalized conversion rate of each experience or offer.
* **Specific experience** *(product-specific)*: A control option where the control percentage of traffic randomly serves only that one experience. It lets you compare the traffic served by the Target personalization models to a specific experience that you define, for example, your default homepage.

**Terminology:**

* Canonical name: Automated Personalization
* Acronym: AP (Automated Personalization)
* Canonical name: Auto-Target
* Acronym: AT (Auto-Target)
* Do not confuse: "control in a manual A/B Test" ≠ "control in Automated Personalization and Auto-Target activities". In a manual A/B Test, you can change what reporting shows as the control, and lift is calculated from that experience, because traffic is served randomly to all experiences whatever the control is. In Automated Personalization and Auto-Target activities, the control does impact how visitor traffic is served.

**FAQ:**

* Which options are available for the control of an Automated Personalization or Auto-Target activity? Two options are available: Randomly served and Specific experience.
* Does the control impact how visitor traffic is served? In Automated Personalization and Auto-Target activities, the control does impact how visitor traffic is served, so choose it carefully. In a manual A/B Test, traffic is served randomly to all experiences whatever the control is.
* Is lift and confidence information available in the offer-level report of an Automated Personalization activity? Lift and confidence information is not available in the offer-level report if a specific experience is selected. It is available at the overall "targeted" versus "control" traffic level for the activity, and at all levels if "random" is selected as the control. The information available in an Auto-Target activity is the same, no matter what type of control is selected.
* What happens to the control if I delete an experience in a live activity with a specific experience as the control? The control is automatically reset to randomly served experiences, instead of the previously selected specific experience.
* Which other changes to a live activity with a specific experience as the control automatically reset the control to randomly served experiences? Removing a location or offer (Automated Personalization only), and excluding an experience manually, by removing duplicate offers, or through an exclusion group (Automated Personalization only).
* How much traffic should flow to the control with a specific experience? With a specific experience as the control, all control traffic goes to a single experience or set of offers, so you generally do not need as much traffic to flow to the control as with a random control. 10% is a good place to start.

**Best practices:**

* With a specific experience as the control, changing the control experience in an already live activity is not advised. The latest control experience selected is named in reporting, even if older reports are based on another experience.
* With a specific experience as the control, deleting the control experience is not advised.
* With a specific experience as the control, adding many new offers or experiences to a live activity is not advised.
* In Automated Personalization activities with a specific experience as the control, including targeting on the control experience that could further constrain who can see that experience is not advised.
* For a specific experience control, 10% to 30% is advised for the traffic allocation.

**Related pages:**

* Creating an Automated Personalization (AP) activity: Automated Personalization (c-activities/t-automated-personalization/automated-personalization.md)
* Creating an Auto-Target (AT) activity: Auto-Target (c-activities/auto-target/auto-target-to-optimize.md)
* Creating or editing an Automated Personalization activity to configure the experiences and the control: Automated Personalization activity (c-activities/t-automated-personalization/create-ap-activity.md)
* Creating or editing an Auto-Target activity to configure the experiences and the control: Auto-Target activity (c-activities/auto-target/create-auto-target.md)

**Personas:**

* **marketer:** Can specify a specific experience as the control of an Automated Personalization or Auto-Target activity. Can select the control experience on the Targeting page, choose Random Experience or a specific experience in the Control drop-down list, and specify the traffic allocation for the control experience and the other experiences. The page states that for a specific experience control, 10% to 30% is advised. Where: "Specify a specific experience as control".

**Onboarding:**

* **Level:** Intermediate, Experienced
* **First minimal step:** On the Targeting page, select the control experience to display the Control options in the right pane.
* **Success check:** Once the activity is live, its reports compare the personalized traffic with the control experience that you selected.
* **Previous:** While creating or editing an Automated Personalization activity: Automated Personalization activity (c-activities/t-automated-personalization/create-ap-activity.md); While creating or editing an Auto-Target activity: Auto-Target activity (c-activities/auto-target/create-auto-target.md)

+++

<!-- ai-section-version: 1 | source-hash: c033c457 -->
