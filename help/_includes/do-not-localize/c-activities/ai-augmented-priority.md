---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** The page explains how Adobe Target decides which activities to deliver to a page, depending on the activity creation function (Visual Experience Composer or Form-Based Experience Composer) and on the type of Target request in use.

**Intents:**

* Find out which activities can deliver, and what content is returned, in each of the three scenarios of the summary table.
* Follow the decision flow for activities created only in the VEC, or in the Form-Based Experience Composer with a global Target request.
* Follow the decision flow when a company uses both the Form-Based Experience Composer and the VEC.
* Follow the decision flow for the Form-Based Experience Composer with Target requests other than the global Target request.
* Understand what happens when selectors overlap in the VEC flow.
* Understand how the tiebreaker applies when several activities share a priority level in the VEC flow and in the Form-Based Experience Composer with non-global Target requests flow.

**Glossary:**

* **Priority:** Depending on your settings, you can use the legacy settings Low, Medium, or High, or you can enable fine-grained priorities from 0 to 999. *(product-specific)*
* **Candidate activities:** The activities that are running on the URL (VEC flow) or in the Target request (the other two flows) and that Target considers for delivery. *(product-specific)*
* **Visual Experience Composer (VEC):** One of the two activity creation functions named on the page. *(product-specific)*
* **Form-Based Experience Composer:** The other activity creation function named on the page. *(product-specific)*

**Guardrails:**

* With the Form-Based Experience Composer and non-global Target requests, content from only one activity can be returned per call.
* When Target returns the content of all activities on the page, it begins with the lowest-priority content, which is then overwritten by each activity, from lowest to highest priority. If a lower-priority activity alters the structure of the DOM for the page, the higher-priority activity might not recognize the page structure, so the lower-priority content is displayed.
* When a VEC activity has the highest priority in a company that uses both composers, the content of all matching VEC activities is returned, but no form-based activity content is returned.

**Terminology:**

* Canonical name: Adobe Target, also written Target.
* Canonical names: Visual Experience Composer — Acronym: VEC; Form-Based Experience Composer.

**FAQ:**

* **Can content from several activities be delivered for the same call?** Yes, when the VEC is used exclusively, when the Form-Based Experience Composer is used with a global Target request, and when the Form-Based Experience Composer and the VEC are used together. With non-global Target requests in the Form-Based Experience Composer, content from only one activity is returned per call.
* **What happens when selectors overlap or are duplicated?** When the VEC is used exclusively (or the Form-Based Experience Composer with a global Target request), the content of the highest-priority activity is displayed.
* **What happens when multiple activities share a priority level?** In the VEC flow and in the Form-Based Experience Composer with non-global Target requests flow, a tiebreaker applies. If only one of the activities has audience targeting, that activity is displayed. If all or none of the activities have targeting, the activity that was approved first is displayed.
* **Is there a limit to the number of form-based activities that can deliver?** When the Form-Based Experience Composer and the VEC are used together, there is no longer a limit to the number of form-based activities that can deliver. Previously, only one activity from the form-based workflow could deliver.
* **What is returned when a form-based activity has the highest priority?** Its content is returned along with the content of all matching VEC activities.
* **Are the results of all activities counted in the reports?** Yes. In the VEC flow and in the combined composer flow, the results from all activities that run on the page are counted and reflected in the reports.

**Examples:**

* VEC only, different selectors: Activity 1 (target-global-mbox, selector1, visualExpCompOffer1, priority low) and Activity 2 (target-global-mbox, selector2, visualExpCompOffer2, priority high). The response is visualExpCompOffer1 and visualExpCompOffer2.
* Example under the section on the Form-Based Experience Composer and the VEC: two activities exist, one targeting the branded search keyword "Nike" and the other targeting the non-branded keyword "sneakers". The priorities of both activities are checked, and the content of the activity with the higher priority is displayed.

**Related pages:**

* Activity creation function used to create activities: Visual Experience Composer (VEC) (c-experiences/c-visual-experience-composer/visual-experience-composer.md)
* Activity creation function used to create activities: Form-Based Experience Composer (c-experiences/form-experience-composer.md)
* Selectors that the content of each activity references, compared by Target: CSS selectors (c-experiences/c-visual-experience-composer/vec-selectors.md)
* Priority values (Low, Medium, High, or 0 to 999) that depend on your settings: Activity settings (c-activities/t-test-ab/t-test-create-ab/ab-goals-and-settings.md)

**Personas:**

* **marketer:** Can use the three scenarios of the summary table to see which activities can deliver and what content is returned for the Visual Experience Composer, the Form-Based Experience Composer, or both. Can use the legacy priority settings Low, Medium, or High, or enable fine-grained priorities from 0 to 999. The page states that with the Form-Based Experience Composer and non-global Target requests, content from only one activity is returned per call. Where: "Priority".

**Onboarding:**

* **Level:** Intermediate, Experienced
* **First minimal step:** Check the summary table to find which of the three scenarios matches your use of the Visual Experience Composer, the Form-Based Experience Composer, and global or non-global Target requests.
* **Success check:** The results from all activities that run on the page are counted and reflected in the reports.

+++

<!-- ai-section-version: 1 | source-hash: 8bc115f2 -->
