---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** This page explains how to select the criteria, which are rules that determine which products to recommend based on a predetermined set of visitor behaviors, to use in an Adobe Target Recommendations activity.

**Intents:**

* Select one or more criteria for an Adobe Target Recommendations activity.
* Test multiple recommendation types against each other by adding more than one criteria.
* Search for an existing criteria when many criteria cards display.
* Filter the list of criteria with the Industry Type filter, the Page Type filter and the Compatible checkbox.
* Change the default industry vertical in the Recommendations settings.
* Create a new criteria by clicking Create Criteria > Create Criteria.

**Glossary:**

* **Criteria** *(product-specific)*: rules that determine which products to recommend based on a predetermined set of visitor behaviors. Some criteria are supplied with Recommendations, and you and your team can also create your own custom criteria.
* **Industry Type** *(product-specific)*: a filter used to help categorize Recommendations criteria.
* **Page Type** *(product-specific)*: a filter that helps categorize your recommendations. Built-in criteria can be chosen for each page type.
* **Compatible** *(product-specific)*: a checkbox that shows only those criteria where the selected page passes the required data. For the current item or current category recommendations to be compatible, the page or mbox needs to pass in `entity.id` or `entity.categoryId`.

**Guardrails:**

* There is no option to change the percentages of traffic for each criteria when you select multiple criteria.
* Not every criteria runs correctly on every page.

**Terminology:**

* Canonical name: criteria (the page uses "criteria" for both one criteria and several criteria)
* Product name: Adobe Target Recommendations

**FAQ:**

* **How is traffic split when I select multiple criteria?** Traffic is split evenly between the selected criteria, and there is no option to change the percentages for each criteria.
* **How do I test multiple recommendation types against each other?** You can test multiple recommendation types against each other by adding more than one criteria.
* **How do I change my default industry vertical?** Click Recommendations > Settings and select your desired default Industry Vertical setting.
* **When should I clear the Compatible check box?** Clear it if you want incompatible criteria to be available for the activity.
* **Where can I enable or disable the Compatible option?** This option can be disabled or enabled in your settings: Recommendations > Settings.

**Examples:**

* Traffic split across two criteria: if you have selected two criteria and your activity is designed to display default content to 20% of activity entrants, then 40% of activity entrants will see the recommendations controlled by each criteria.

**Best practices:**

* In general, it is best to show only compatible criteria.

**Related pages:**

* For information about creating new criteria: Create a New Criteria (c-recommendations/c-algorithms/create-new-algorithm.md)
* Where the Select Criteria dialog box appears, while creating a new recommendation: creating a new recommendation (c-recommendations/t-create-recs-activity/create-recs-activity.md)
* After selecting criteria, to continue to the Select Design dialog box: Select Design (c-recommendations/c-design-overview/design-overview.md)

**Personas:**

* **marketer:** Can select one or more criteria in the Select Criteria dialog box while creating a new recommendation, search for an existing criteria, and filter the list with the Industry Type filter, the Page Type filter and the Compatible checkbox. Can also create a new criteria with Create Criteria > Create Criteria. The page states that if you select multiple criteria, traffic is split evenly between them and there is no option to change the percentages for each criteria. Where: "Select criteria".

**Onboarding:**

* **Level:** Intermediate
* **First minimal step:** While creating a new recommendation, in the Select Criteria dialog box, locate and select one or more criteria.
* **Previous:** Where the Select Criteria dialog box appears: creating a new recommendation (c-recommendations/t-create-recs-activity/create-recs-activity.md)
* **Next:** After selecting criteria, to continue to the Select Design dialog box: Select Design (c-recommendations/c-design-overview/design-overview.md)

+++

<!-- ai-section-version: 1 | source-hash: a2c84e12 -->
