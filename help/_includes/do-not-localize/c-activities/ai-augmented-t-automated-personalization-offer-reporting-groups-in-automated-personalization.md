---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** Reporting groups organize the offers of an Adobe Target Automated Personalization (AP) activity into groups, which determines how Target builds its personalization models and how offers are grouped in AP activity reporting.

**Intents:**

* Understand how reporting groups work in Automated Personalization activities.
* Decide whether to use reporting groups and which offers to group together.
* Assign offers to an existing or a new reporting group.
* Filter the offers of an activity by location, by reporting group or by unassigned offers.
* View the offers of a reporting group in the Offer Level report.

**Glossary:**

* **Reporting group** *(product-specific)*: a group of offers of an Automated Personalization activity. It lets you see your offers grouped in AP activity reporting and plays a key role in how the Target personalization models function.
* **Modellables** *(product-specific)*: the combinations of location and offer in an AP activity, which Target considers when it records data in reports.
* **Cold start problem**: the problem of new offers that reporting groups help with, by grouping new offers with similar offers so that each model has more data to train on.

**Guardrails:**

* Never put all offers into a single reporting group.
* Do not group offers with different conversion rates.

**Terminology:**

* Canonical name: Automated Personalization — Acronym: AP (Automated Personalization) — variants: AP activity, Automated Personalization activity
* Canonical name: reporting group — variants: offer reporting group
* Short name: Target = Adobe Target

**FAQ:**

* **What does Target create when I use reporting groups?** Target creates one personalization model for each reporting group, using the data from all offers in that group. Without reporting groups, Target creates a personalization model for each offer in your AP activity.
* **Why would I use reporting groups?** Reporting groups let you see your offers grouped in AP activity reporting, and they reduce the data requirements to use Automated Personalization when your activity setup does not have enough data to build a personalization model per offer.
* **What happens if an offer is removed from or replaced in a reporting group?** The historical traffic that saw that offer is also deleted from the group, so deleted offers do not contribute to the data that the Target personalization models use to learn.
* **Why does an offer not appear in the offer reporting group when a click comes from a different location?** If the click comes from a different location that is present in a metric but does not display an offer, the event is logged under the activity, but not for any combination of offer and location. The click might be made from a different mbox than the one that served the offer, so the metric is associated with the activity, but not with the offer.
* **How do I display the offers that do not belong to any reporting group yet?** Use the Unassigned Offers option of the Report Group list, so that you can assign them to a reporting group.
* **How do I see the ungrouped offers and the offers inside reporting groups in the Offer Level report?** Click Control or Targeted in the table.

**Best practices:**

* Adobe recommends that you use reporting groups only if you plan to replace or add offers while an activity is live. If a new offer is introduced into a live activity, putting the new offer into a group with existing similar offers allows Target to use the data already collected for the other offers in the group to learn about the new offer.

**Related pages:**

* Learning about Automated Personalization activities: Automated Personalization (c-activities/t-automated-personalization/automated-personalization.md)
* Targeting an offer to specific audiences: Target Automated Personalization offers (c-activities/t-automated-personalization/ap-target-offers.md)
* Viewing the Offer Level report and using Automated Personalization reports: Automated Personalization Summary reports (c-reports/personalization-reports/reports-ap.md)

**Personas:**

* **marketer:** Can assign offers to a reporting group from the Offers tab of the Manage Content dialog box of an AP activity. Can add a single offer with its More Actions icon, or select several offers with checkboxes, then select Reporting Group. Can select Existing to choose a reporting group from the drop-down list, or New to name a new reporting group, then select Confirm. Can filter the offers by location with the Location list, or by reporting group with the Report Group list, which also offers the Unassigned Offers option. Where: "Set up reporting groups".

**Onboarding:**

* **Level:** Intermediate, Experienced
* **First minimal step:** On the Experiences page of an AP activity, select the Manage Content icon, then select the Offers tab at the top of the Manage Content dialog box.
* **Previous:** Learn about Automated Personalization activities before organizing their offers: Automated Personalization (c-activities/t-automated-personalization/automated-personalization.md)
* **Next:** Target an offer to specific audiences: Target Automated Personalization offers (c-activities/t-automated-personalization/ap-target-offers.md); Use the Offer Level report and other Automated Personalization reports: Automated Personalization Summary reports (c-reports/personalization-reports/reports-ap.md)

+++

<!-- ai-section-version: 1 | source-hash: b0ce08f1 -->
