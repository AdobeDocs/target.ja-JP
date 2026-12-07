---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** This page explains how to select one or more criteria (rules that determine which products to recommend based on a predetermined set of visitor behaviors) for an Adobe Target Recommendations activity.

**Intents:**

* Select one or more criteria for a Recommendations activity.
* Test multiple recommendation types against each other by adding more than one criteria.
* Understand how traffic is split when several criteria are selected.
* Search for an existing criteria or start the creation of a new criteria.
* Filter the list of criteria with the Industry Type filter, the Page Type filter, and the Compatible checkbox.
* Change the default industry vertical used for the Industry Type filter.

**Glossary:**

* **Criteria** *(product-specific)*: Rules that determine which products to recommend based on a predetermined set of visitor behaviors. Some criteria are supplied with Recommendations, and you and your team can also create your own custom criteria.
* **Industry Type** *(product-specific)*: A filter used to help categorize Recommendations criteria.
* **Page Type** *(product-specific)*: A filter that helps you categorize your recommendations. Built-in criteria can be chosen for each page type.
* **Compatible** *(product-specific)*: A checkbox that shows only the criteria where the selected page passes the required data. The page or mbox needs to pass in `entity.id` or `entity.categoryId` for the current item/current category recommendations to be compatible.
* **Select Criteria dialog box:** The dialog box in which you locate and select one or more criteria while creating a new recommendation.

**Guardrails:**

* If you select multiple criteria, traffic is split evenly between the selected criteria.
* There is no option to change the percentages for each criteria.
* Not every criteria runs correctly on every page.

**Terminology:**

* Canonical name: criteria (the page uses "criteria" for both the singular and the plural, for example "a new criteria")
* Canonical name: Adobe Target Recommendations — variants: Recommendations

**FAQ:**

* **Can I test several recommendation types in one activity?** Yes. You can test multiple recommendation types against each other by adding more than one criteria.
* **How is traffic divided when I select several criteria?** Traffic is split evenly between the selected criteria. There is no option to change the percentages for each criteria.
* **Where do I find an existing criteria when many criteria cards display?** Type in the search field until the desired criteria appears, then select the criteria and click Done.
* **Can I create my own criteria?** Yes. Click Create Criteria > Create Criteria, then fill in the information for the new criteria. Some criteria are also supplied with Recommendations.
* **How do I change the default industry vertical?** Click Recommendations > Settings and select your desired default Industry Vertical setting.
* **Can I show incompatible criteria?** Yes. Clear the Compatible check box. This option can be disabled or enabled in your settings: Recommendations > Settings.

**Examples:**

* Two criteria are selected and the activity is designed to display default content to 20% of activity entrants: 40% of activity entrants see the recommendations controlled by each criteria.

**Best practices:**

* In general, it is best to show only compatible criteria.

**Related pages:**

* For information about the rules that determine which products to recommend: criteria (c-recommendations/c-algorithms/algorithms.md)
* For information about creating new criteria: Create a New Criteria (c-recommendations/c-algorithms/create-new-algorithm.md)
* To select criteria while creating a new recommendation: creating a new recommendation (c-recommendations/t-create-recs-activity/create-recs-activity.md)
* To display the Select Design dialog box: Select Design (c-recommendations/c-design-overview/design-overview.md)

**Personas:**

* **marketer:** Can select one or more criteria in the Select Criteria dialog box while creating a recommendation, and test multiple recommendation types against each other by adding more than one criteria. Can search for an existing criteria, create a new criteria with Create Criteria > Create Criteria, and filter the list with the Industry Type filter, the Page Type filter, and the Compatible checkbox. The page states that traffic is split evenly between the selected criteria and that there is no option to change the percentages for each criteria. Where: "Select criteria".

**Onboarding:**

* **Level:** Intermediate
* **First minimal step:** While creating a new recommendation, in the Select Criteria dialog box, locate and select one or more criteria.
* **Previous:** To select criteria while creating a new recommendation: creating a new recommendation (c-recommendations/t-create-recs-activity/create-recs-activity.md)
* **Next:** To display the Select Design dialog box: Select Design (c-recommendations/c-design-overview/design-overview.md)

+++

<!-- ai-section-version: 1 | source-hash: e0677a47 -->
