---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** The page explains how Recommendations Classic differs from Recommendations activities in Target Premium (offers, criteria, workflow, preview, targeting, reporting), so you can choose between them.

**Intents:**

* Identify whether Recommendations activities are available in Target Premium or in Target Standard.
* Compare how recommendations are displayed in Recommendations Classic and in a Recommendations activity.
* Decide whether to keep the Recommendations Classic mboxes, combine both approaches, or rely solely on Target Recommendations.
* Compare criteria, workflow, preview, targeting and reporting between Recommendations Classic and Recommendations activities.
* Find out where recommendations can be used as an offer.

**Glossary:**

* **Recommendations Classic** *(product-specific)*: The classic Recommendations product. Recommendations were displayed by creating a data collection mbox on a page, then adding a display mbox in a specific page location. It appears as its own card in the Experience Cloud UI.
* **Recommendations activity** *(product-specific)*: The Recommendations activity in Target Premium. It collects visitor information and creates the recommendations anywhere on the page, without an mbox for each location where products or content are recommended. It is available from within the Target Premium workflow.
* **Criteria** *(product-specific)*: In Target Recommendations, the criteria library holds prepackaged sets of rules and configurations. The prepackaged criteria can be used as is, or copied and edited to fit specific needs. Criteria are pre-configured and sorted by industry verticals, page types, and implementation.
* **Recommendations as an offer** *(product-specific)*: Recommendations included inside A/B Test (including Auto-Allocate and Auto-Target) and Experience Targeting (XT) activities.

**Applicability:**

* Recommendations activities: apply to Target Premium.
* Recommendations activities: do not apply to Target Standard without a Target Premium license.

**Terminology:**

* Canonical name: Recommendations Classic — variants: "classic Recommendations"
* Canonical name: Recommendations activity — variants: "Recommendations activities in Target Premium"
* Canonical name: Experience Targeting — Acronym: XT
* Do not confuse: "Recommendations Classic" ≠ "Recommendations activity" (the first appears as its own card in the Experience Cloud UI; the second is available from within the Target Premium workflow)

**FAQ:**

* **Are Recommendations activities available in Target Standard?** No. They are not available in Target Standard without a Target Premium license.
* **Do I need a mbox for each location where I recommend products or content?** Not with a Recommendations activity. It creates the recommendations anywhere on the page, without an mbox for each location. In Recommendations Classic, you created a data collection mbox on a page, then added a display mbox in a specific page location.
* **Can I keep my Recommendations Classic mboxes?** Yes. Recommendations Classic users can continue to use their Recommendations mboxes in Target Recommendations. The page also states that users might prefer to delete the old mbox and rely solely on Target Recommendations, to gain full Target functionality.
* **How do criteria differ between the two?** In Recommendations Classic, each recommendation was built manually by filling out a form and choosing from a large list of rules. In a Recommendations activity, a pre-configured criteria set is chosen from the criteria library. Custom recommendations can still be created.
* **What are the steps of the Recommendations workflow?** A visual workflow guides through three steps: select the criteria, select a pre-configured design, and preview the resulting recommendations.
* **How does targeting differ?** Recommendations Classic had six targeting options. Recommendations activities use the full range of Target targeting options.
* **How does reporting differ?** Instead of showing only the lift that Recommendations provides compared to the results without them, the reports show complete information about the Recommendations activity.

**Examples:**

* Criteria: the criteria that apply to the retail vertical can be found for use on a product page, showing products from within a particular category (as defined by the `entity.categoryID` parameter).

**Related pages:**

* To learn about including recommendations inside A/B Test and Experience Targeting activities: Recommendations as an offer (c-recommendations/recommendations-as-an-offer.md)
* To learn about using and creating criteria: Criteria (c-recommendations/c-algorithms/algorithms.md)

**Personas:**

* **marketer:** Can compare Recommendations Classic with Recommendations activities in Target Premium and choose between them. In a Recommendations activity, a marketer can create recommendations anywhere on the page without a mbox for each location. This uses a JavaScript reference in the page header that passes keys such as the `entity.id` and `entity.categoryId` keys to the global Target mbox. A marketer can include recommendations inside A/B Test (including Auto-Allocate and Auto-Target) and Experience Targeting (XT) activities. A marketer can choose a pre-configured criteria set from the criteria library, use it as is or copy and edit it, and still create custom recommendations. A marketer can follow the visual workflow: select the criteria, select a pre-configured design, and preview the resulting recommendations. A marketer can define an audience using Target or other Adobe Experience Cloud audiences (such as Audience Manager and Analytics), and select the percentage of entrants who see each design and the control. The page states that Recommendations activities are not available in Target Standard without a Target Premium license. Where: "Recommendations as an offer".

**Onboarding:**

* **Level:** Intermediate
* **First minimal step:** Select the criteria, select a pre-configured design, then preview the resulting recommendations in the Recommendations activity workflow.
* **Success check:** Preview the resulting recommendations from within Target after setup, without creating the recommendations on the page and then testing them.
* **Next:** To learn about including recommendations inside A/B Test and Experience Targeting activities: Recommendations as an offer (c-recommendations/recommendations-as-an-offer.md); To learn about using and creating criteria: Criteria (c-recommendations/c-algorithms/algorithms.md)

+++

<!-- ai-section-version: 1 | source-hash: 860911f0 -->
