---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** Explains how Recommendations Classic differs from Recommendations activities in Target Premium, to help you choose between them.

**Intents:**

* Understand how Recommendations Classic differs from Recommendations activities in Target Premium.
* Choose between Recommendations Classic and Recommendations activities.
* Understand how recommendations are displayed in the classic Recommendations product and in a Recommendations activity.
* Understand what happens to Recommendations mboxes when you use Recommendations activities.
* Understand the improvements of the Recommendations activity in the areas of offers, criteria, workflow, visual preview, targeting and reporting.

**Glossary:**

* **Recommendations Classic:** The classic Recommendations product. It appears as its own card in the Experience Cloud UI. *(product-specific)*
* **Recommendations activity:** The Recommendations activity in Target Premium. It is available from within the Target Premium workflow. *(product-specific)*
* **Data collection mbox:** In the classic Recommendations product, the mbox created on a page to collect data for recommendations. *(product-specific)*
* **Display mbox:** In the classic Recommendations product, the mbox added in a specific page location to display recommendations. *(product-specific)*
* **Criteria library:** In Target Recommendations, a library of prepackaged sets of rules and configurations. *(product-specific)*

**Applicability:**

* Recommendations activities: apply to Target Premium (available as part of the Target Premium solution).
* Recommendations activities: do not apply to Target Standard without a Target Premium license.

**Terminology:**

* Canonical names: Recommendations Classic; Recommendations activity (in Target Premium)
* Synonyms: "Recommendations Classic" = "classic Recommendations product"
* Acronym: XT (Experience Targeting)
* Do not confuse: "Recommendations Classic" ≠ "Recommendations activity"

**FAQ:**

* **Where are Recommendations Classic and Recommendations activities available in the UI?** Recommendations Classic appears as its own card in the Experience Cloud UI. A Recommendations activity is available from within the Target Premium workflow.
* **Can Recommendations Classic users continue to use their Recommendations mboxes?** Yes. They can continue to use their Recommendations mboxes in Target Recommendations. The classic and Target approaches can also be combined, by keeping the mboxes and using the JavaScript code in the header to activate Recommendations functionality for the other elements on the page.
* **Should Recommendations Classic users delete the old mbox?** To gain full Target functionality, Recommendations Classic users might prefer to delete the old mbox and rely solely on Target Recommendations.
* **How does a Recommendations activity display recommendations compared with the classic Recommendations product?** In the classic Recommendations product, recommendations were displayed by creating a data collection mbox on a page, then adding a display mbox in a specific page location. A Recommendations activity collects visitor information and creates the recommendations anywhere on the page, without an mbox for each location where products or content are recommended. A JavaScript reference in the header of the page enables recommendations anywhere on the page.
* **How many targeting options do Recommendations Classic and Recommendations activities have?** Recommendations Classic had six targeting options. Recommendations activities use the full range of Target targeting options.
* **Can Recommendations be included in other activities?** Yes. Recommendations can be included inside A/B Test (including Auto-Allocate and Auto-Target) and Experience Targeting (XT) activities.

**Examples:**

* Criteria for the retail vertical, used on a product page to show products from within a particular category (as defined by the `entity.categoryID` parameter). The page gives this as an example of how criteria are pre-configured and sorted by industry verticals, page types and implementation.

**Related pages:**

* Including Recommendations inside A/B Test and Experience Targeting (XT) activities: Recommendations as an offer (c-recommendations/recommendations-as-an-offer.md)
* Using and creating criteria: Criteria (c-recommendations/c-algorithms/algorithms.md)
* Selecting a pre-configured design in the Recommendations workflow: design (c-recommendations/c-design-overview/create-design.md)

**Personas:**

* **marketer:** Can include Recommendations inside A/B Test activities (including Auto-Allocate and Auto-Target) and Experience Targeting (XT) activities. Can use the full range of Target targeting options in Recommendations activities, where Recommendations Classic had six targeting options. Recommendations Classic users can continue to use their Recommendations mboxes in Target Recommendations. They can also combine the classic and Target approaches, by keeping the mboxes and using the JavaScript code in the header to activate Recommendations functionality for the other elements on the page. Where: "FAQ".

**Onboarding:**

* **Level:** Intermediate
* **Next:** Include Recommendations inside A/B Test and Experience Targeting (XT) activities: Recommendations as an offer (c-recommendations/recommendations-as-an-offer.md); Use and create criteria: Criteria (c-recommendations/c-algorithms/algorithms.md)

+++

<!-- ai-section-version: 1 | source-hash: 660cb5be -->
