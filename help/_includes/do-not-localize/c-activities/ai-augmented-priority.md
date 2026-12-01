---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** This page explains how Adobe Target decides which activities to deliver to a page, depending on the experience composer (Visual Experience Composer (VEC) or Form-Based Experience Composer) and the type of Target request in use.

**Intents:**

* Understand how Target determines which activity (or activities) to deliver to a page.
* Find out which activities can deliver, and what content is returned, when only the VEC is used, or when the Form-Based Experience Composer is used with a global Target request only.
* Find out what content is returned when the Form-Based Experience Composer and the VEC are used together.
* Find out what content is returned when the Form-Based Experience Composer is used with non-global Target requests.
* Understand how Target resolves activities that share a priority level.

**Glossary:**

* **Priority** *(product-specific)*: the value of an activity that Target checks to decide which activity content to deliver. Depending on settings, you can use the legacy settings Low, Medium, or High, or you can enable fine-grained priorities from 0 to 999.
* **Candidates for delivery** *(product-specific)*: the activities that Target pulls because they are running on the requested URL (VEC flow) or in the Target request (Form-Based Experience Composer and VEC flow, and non-global requests flow).
* **Tiebreaker** *(product-specific)*: the rule that applies when multiple activities share a priority level.

**Terminology:**

* Canonical name: Visual Experience Composer
* Acronym: VEC (Visual Experience Composer)
* Canonical name: Form-Based Experience Composer — variants: form-based composer
* Canonical name: global Target request — Do not confuse: "global Target request" ≠ "non-global Target requests" (the page describes "Target requests other than the global Target request")
* Product name: Adobe Target — variants: Target

**FAQ:**

* **How many activities can deliver for the same call when only the VEC is used, or when the Form-Based Experience Composer is used with a global Target request only?** Multiple activities can deliver. The content of all matching activities is returned to the page, so content from several activities can be delivered for the same call.
* **What content is returned when the Form-Based Experience Composer and the VEC are both used?** If a form-based activity has the highest priority, its content is returned along with the content of all matching VEC activities. If a VEC activity has the highest priority, the content of all matching VEC activities is returned, but no form-based activity content is returned. There is no longer a limit to the number of form-based activities that can deliver.
* **What content is returned when the Form-Based Experience Composer is used with non-global Target requests?** Content from only one activity is returned per call: the content of the highest-priority matching activity.
* **What happens when multiple activities share a priority level in the VEC flow, or in the Form-Based Experience Composer with non-global requests flow?** A tiebreaker applies. If only one of the activities has audience targeting, that activity is displayed. If all or none of the activities have targeting, the activity that was approved first is displayed.
* **In the VEC flow, can the lower-priority content be displayed instead of the higher-priority content?** Target returns the content for all activities on the page, beginning with the lowest-priority content, which is then overwritten by each activity, from lowest to highest priority. Usually, this results in the highest-priority content being displayed. However, if a lower-priority activity alters the structure of the DOM for the page, the higher-priority activity might not recognize the page structure, so the lower-priority content is displayed.
* **Are the results of the activities that run on the page counted in the reports?** In the VEC flow and in the Form-Based Experience Composer and VEC flow, the results from all activities that run on the page are counted and reflected in the reports.

**Examples:**

* VEC, two activities that use only offers created in the Visual Experience Composer for different selectors: Activity 1 is target-global-mbox, selector1, visualExpCompOffer1, priority low; Activity 2 is target-global-mbox, selector2, visualExpCompOffer2, priority high. Response: visualExpCompOffer1, visualExpCompOffer2.
* Form-Based Experience Composer and VEC, two activities exist: one targets the branded search keyword "Nike" and the other targets the non-branded keyword "sneakers". The priorities of both activities are checked. If the Nike activity has a higher priority, its content is displayed. If the sneakers activity has the higher priority, its content is displayed. If both targeted activities have the same priority, the activity that was most recently viewed is displayed. If the visitor is new to the page, the activity that was activated most recently is displayed.

**Related pages:**

* Activity creation function used to create activities: Visual Experience Composer (VEC) (c-experiences/c-visual-experience-composer/visual-experience-composer.md)
* Activity creation function used to create activities: Form-Based Experience Composer (c-experiences/form-experience-composer.md)
* Comparison of the selectors that the content of each activity references: CSS selectors (c-experiences/c-visual-experience-composer/vec-selectors.md)
* Priority values (legacy settings or fine-grained priorities): Activity settings (c-activities/t-test-ab/t-test-create-ab/ab-goals-and-settings.md)

**Personas:**

* **marketer:** Can find out what content Target returns for each scenario. With only the VEC, or the Form-Based Experience Composer with a global Target request only, multiple activities can deliver and the content of all matching activities is returned. With the Form-Based Experience Composer and the VEC, a form-based activity with the highest priority returns its content along with all matching VEC activities, while a VEC activity with the highest priority returns the content of all matching VEC activities, but no form-based activity content. With non-global Target requests, content from only one activity is returned per call. Can also check the tiebreaker for activities that share a priority level in the VEC flow or in the non-global requests flow: if only one of the activities has audience targeting, that activity is displayed. If all or none of the activities have targeting, the activity that was approved first is displayed. Where: "FAQ".

**Onboarding:**

* **Level:** Intermediate, Experienced

+++

<!-- ai-section-version: 1 | source-hash: 8f5ce54f -->
