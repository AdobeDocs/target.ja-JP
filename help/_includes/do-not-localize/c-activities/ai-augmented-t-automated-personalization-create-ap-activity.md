---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** This page explains how to create an Automated Personalization (AP) activity in the Visual Experience Composer (VEC) by building experiences, setting targeting and a control group, then configuring goals and settings.

**Intents:**

* Create an Automated Personalization activity in the Visual Experience Composer.
* Exclude experiences from the activity and manage its offers in the Manage Content dialog box.
* Choose an audience, a Traffic Allocation option and a control for the activity.
* Set the priority and the optimization goal of the activity.
* Make one metric depend on another.
* Preview the experiences of the activity outside of the Visual Experience Composer.

**Glossary:**

* **Optimization Goal** *(product-specific)*: the metric that the personalization algorithm trains against. It consists of two parameters: what you want to measure with the activity, and the action taken by an activity entrant that shows that the goal has been achieved. The primary goal also becomes the modeling metric used by the modeling system to calculate the success of the experience.
* **Control** *(product-specific)*: the control experience provides a comparison to determine how much lift is provided by the automated test. Automated Personalization always measures performance against a control group.
* **Legacy priorities** *(product-specific)*: the default Priority values Low, Medium and High, used when fine-grained priorities are not enabled.
* **Fine-grained priorities** *(product-specific)*: Priority values from 0 through 999, where 0 = Low and 999 = High. They are enabled with the Enable Fine-Grained Priorities option under Administration > Reporting.

**Guardrails:**

* For optimal performance, keep Automated Personalization and Auto-Target activities within these limits: 4–6 locations, with 4–6 offers per location (recommended).
* For Automated Personalization and Auto-Target activities, fewer than 5,000 total experiences gives the best results (recommended). The limit of 30,000 experiences is a hard limit, and the same limit applies when the Disallow Duplicates option is enabled.
* When you name or rename a metric, the following characters are not allowed: `/`, `?`, `#`, `:`, `=`, `+`, `-`, and `@`.
* The Engagement metric is not supported as an additional metric in Additional Metrics. The Target UI might let you select the Engagement metric, but the data does not display accurately in reports.
* Unlike other activity types, Automated Personalization cannot use Adobe Analytics as its reporting source (A4T).
* Before you can disable fine-grained priorities after using them, all priorities must be set back to 0, 5, and 10.
* You must define both (or multiple) success metrics before you can make one dependent on another.
* You must share the links from the Preview Experiences message to share the preview. Clicking a link and then copying the URL directly from the browser does not work, because the copied URL contains a parameter that displays the page correctly only when you access the page from the link in the message.

**Terminology:**

* Canonical name: Automated Personalization
* Acronym: AP (Automated Personalization)
* Acronym: VEC (Visual Experience Composer)

**FAQ:**

* **Which steps does the Automated Personalization activity workflow follow?** It follows the three-step guided workflow in the Visual Experience Composer: Build experiences, Set targeting, and Configure goals and settings.
* **Does Target differentiate between the http and https URL protocols when I specify the activity URL?** No. Target does not differentiate between URL protocols, so `http://www.adobe.com` and `https://www.adobe.com` both match.
* **Which Traffic Allocation options can I choose?** Evaluate Personalization Algorithm (50/50), Maximizing Personalization Traffic (90/10), and Custom Allocation.
* **When are entry criteria evaluated in Automated Personalization activities?** Entry criteria (URL targeting, template rules, and audience targets) are evaluated for each request. In previous versions, entry criteria were evaluated once per session.
* **What happens to the priorities of activities created in previous versions of Target Standard/Premium?** Low priority is converted to 0, Medium priority is converted to 5, and High priority is converted to 10. You can adjust these values as necessary.
* **What does the Conversion Metric use by default?** By default, the conversion metric is the same as the optimization goal metric. You can define a separate conversion metric by unchecking the Same as Optimization Goal option.

**Troubleshooting:**

* Slow loading or editing in the Visual Experience Composer: larger configurations can lead to it, because the total number of experiences grows from the cartesian combination of locations and offers.

**Examples:**

* In the Targeting step, the All Visitors control sets the audience and its visitor percentage. For example, you might limit entries to 50% of all visitors or 45% of your "Californians" audience.
* An Automated Personalization activity is often used to improve click-rates, which are set as the modeling goal. It is important to see how increased click-rates lead to final conversion, so tracking through the final conversion is essential. Visitors can be kept in the activity for tracking purposes after reaching the modeling goal.

**Best practices:**

* Best practice is to place at least 10% of entrants into the control group.
* Evaluate Personalization Algorithm (50/50): suggested for use with "random experiences" as your control.
* Maximizing Personalization Traffic (90/10): the recommended traffic split when you use a specific experience as the control, no matter your goal.
* Give the activity a name that is descriptive enough that team members can recognize it in the Activities list.

**Related pages:**

* To use the Form-Based Experience Composer instead of the VEC: Form-Based Experience Composer (c-experiences/form-experience-composer.md)
* For more information about the various composers: Experiences and Offers (c-experiences/experiences.md)
* For troubleshooting information about the VEC: Troubleshooting the Visual Experience Composer (c-experiences/c-visual-experience-composer/r-troubleshoot-composer/troubleshoot-composer.md)
* To choose a workspace: Choose a workspace (administrating-target/c-user-management/property-channel/property-channel.md)
* To specify the activity URL: activity URL (c-activities/t-test-ab/t-test-create-ab/ab-activity-url.md)
* When your account is configured with a default URL: configured with a default URL (administrating-target/visual-experience-composer-set-up.md)
* To modify the page elements: Visual Experience Composer options (c-experiences/c-visual-experience-composer/viztarget-options.md)
* For more options to exclude experiences: Managing exclusions (c-activities/t-automated-personalization/managing-exclusions.md)
* To organize the offers for reporting: Offer reporting groups in Automated Personalization (c-activities/t-automated-personalization/offer-reporting-groups-in-automated-personalization.md)
* To select another audience for the activity: select another audience (c-activities/t-test-ab/t-test-create-ab/ab-audience.md)
* To select a specific experience to be used as control: select a specific experience to be used as control (c-activities/t-automated-personalization/experience-as-control.md)
* For information about reporting: Automated Personalization Reports (c-reports/personalization-reports/reports-ap.md)

**Personas:**

* **marketer:** Can select an audience other than All Visitors and set its visitor percentage, for example 50% of all visitors or 45% of a "Californians" audience. Can choose a Traffic Allocation option: Evaluate Personalization Algorithm (50/50), Maximizing Personalization Traffic (90/10) or Custom Allocation. Can select a specific experience or Random Experience as the control. The page states that Automated Personalization always measures performance against a control group. Where: "Step 2: Set targeting".

**Onboarding:**

* **Level:** Intermediate
* **First minimal step:** From the Target Activities list, select Create Activity > Automated Personalization.
* **Next:** For information about reporting: Automated Personalization Reports (c-reports/personalization-reports/reports-ap.md)

+++

<!-- ai-section-version: 1 | source-hash: f1d8704b -->
