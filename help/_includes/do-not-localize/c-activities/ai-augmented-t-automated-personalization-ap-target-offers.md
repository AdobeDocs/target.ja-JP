---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** Explains how to use targeting rules to limit an offer to specific audiences in an Automated Personalization (AP) activity, so that only visitors who belong to those audiences can see it.

**Intents:**

* Understand what a targeting rule does to an offer in an Automated Personalization activity.
* Understand how a targeting rule changes which offer a visitor sees.
* Set up targeting for a single offer.
* Set up targeting for multiple offers.
* Use an on-demand combined audience instead of creating a new audience.

**Glossary:**

* **Targeting rules** *(product-specific)*: rules in an Automated Personalization activity that limit an offer to specific audiences, so that only visitors who belong to those audiences can see it.
* **On-demand combined audiences** *(product-specific)*: audiences created by combining multiple audiences with existing ones, instead of creating a new audience.

**Guardrails:**

* You can set up 50 locations, and up to 250 offers per location.

**Terminology:**

* Canonical name: Automated Personalization activity
* Acronym: AP (Automated Personalization)
* Variants: "AP activity"

**FAQ:**

* **What does a targeting rule do in an Automated Personalization activity?** A targeting rule limits an offer to specific audiences, so that only visitors who belong to those audiences can see it.
* **When should I use targeting rules?** Use targeting rules sparingly, and only when a business need requires them, for example to reserve an offer for a customer segment.
* **Can a visitor outside the audience see a targeted offer?** No. Only visitors who belong to the assigned audiences can see the offer.
* **Can I combine audiences instead of creating a new audience?** Yes. Instead of creating a new audience, you can combine multiple audiences with existing ones to create on-demand combined audiences.

**Examples:**

* Targeting rule on one offer in an Automated Personalization activity with three offers: Offer 1 has a targeting rule that limits its exposure to Audience A. Visitor 1 qualifies as part of Audience A and sees Offer 1, which has the highest score. Visitor 2 is not part of Audience A and sees Offer 2, even though the highest score is for Offer 1.

**Best practices:**

* Use targeting rules sparingly, and only when a business need requires them, because they reduce the number of offers a visitor qualifies to see and can lower the effectiveness of the Target personalization models.
* Every rule narrows the choices of the personalization model, so apply rules only to the offers that require them.

**Related pages:**

* Create or edit the activity that contains the offers to target: Automated Personalization activity (c-activities/t-automated-personalization/create-ap-activity.md)
* Create an on-demand combined audience instead of a new audience: Combining Multiple Audiences (c-target/combining-multiple-audiences.md)

**Personas:**

* **marketer:** Can set up targeting rules on offers in an Automated Personalization activity. For one offer, select the More Info icon next to it, then Target Audience. For several offers, select their checkboxes, then the Target Audience link. In the Add Audiences dialog box, select the audiences and Assign Audience, then select Done. Can combine multiple audiences with existing ones instead of creating a new audience. The page states that you can set up 50 locations, and up to 250 offers per location. Where: "Set up targeting rules".

**Onboarding:**

* **Level:** Intermediate
* **First minimal step:** Create or edit an Automated Personalization activity that contains the offers that you want to target.
* **Success check:** The targeting rules now apply to the selected offers, so only visitors who belong to the assigned audiences can see them.
* **Previous:** Create or edit the activity that contains the offers to target: Automated Personalization activity (c-activities/t-automated-personalization/create-ap-activity.md)
* **Next:** Combine multiple audiences instead of creating a new audience: Combining Multiple Audiences (c-target/combining-multiple-audiences.md)

+++

<!-- ai-section-version: 1 | source-hash: 713ab5a6 -->
