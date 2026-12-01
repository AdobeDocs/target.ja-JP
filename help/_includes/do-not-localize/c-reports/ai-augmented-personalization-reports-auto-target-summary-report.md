---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** The page explains how to display and interpret the Auto-Target Summary reports in Adobe Target, and how to switch to the Automated Segments and Important Attributes reports.

**Intents:**

* Display the Auto-Target Summary reports for an Auto-Target activity.
* Interpret the top two rows of the Table View, which compare the control with the personalization algorithm.
* Interpret the experience-level rows and the green check and clock icons of the Table View.
* Choose metrics and the counting methodology in the Graph View.
* Switch to the Automated Segments report or the Important Attributes report.

**Glossary:**

* **Control** *(product-specific)*: the visitors who are served experiences randomly.
* **Personalization algorithm** *(product-specific)*: the algorithm that serves experiences in an intelligent way, as opposed to the random way of the control.
* **Green check icon**: indicates that a personalized machine-learning model has been generated for that experience.
* **Clock icon**: indicates that not enough traffic has been served to build the model.
* **Automated Segments** *(product-specific)*: the segments defined by the Target personalization models; the Automated Segments report shows how they responded to the offers/experiences in the activity.
* **Important Attributes** *(product-specific)*: the top attributes that influenced the model, with their relative importance.

**Guardrails:**

* There must be at least two experiences with built models (green checkmark) for personalization to begin.

**Prerequisites and permissions:**

* Auto-Target is available as part of the Target Premium solution. It is not included with Target Standard without a Target Premium license.

**Terminology:**

* Canonical name: Auto-Target Summary report
* Related reports reachable from it: Automated Segments report, Important Attributes report

**FAQ:**

* **What do the top two rows of the table on the reporting page show?** They show the results of an A/B test between the visitors who were assigned to the control (randomly served experiences) and the visitors who were assigned to the personalization algorithm, which measures how the personalization algorithm performed compared to the randomly served control.
* **What do the remaining rows of the table show?** They show experience-level results: for each experience, a comparison between the average response of visitors who were shown that experience as a randomly served control and the average response of visitors who were shown the experience using the personalization algorithm.
* **Why can some experiences show a green check icon and others a clock icon?** The model is built per experience, so it is possible to see a model for some experiences and not for others. To increase the speed of the activity having models built for all experiences, additional traffic is sent to experiences with unbuilt models.
* **What can be understood from the experiences with the highest lift?** They can be understood as having the highest differentiation within the population, that is, the algorithm has found a segment that likes that particular experience the most.
* **Which columns does the table show?** The number of visits, conversion rate, average lift and confidence level, and confidence.
* **How do I filter the list of activities?** Click the Filter icon to filter the list by selecting options from the Type, Status, Reporting Source, Experience Composer, Metrics Type, and Activity Source drop-down lists.

**Best practices:**

* Comparing the conversion rate of experience A with that of experience B is not the right comparison in Auto-Target. The question is whether experience A performs better when served in an intelligent way versus a random way (in other words, versus the control).
* Marketers should use caution about interpreting the lifts of individual experiences because the personalization algorithm is attempting to optimize for the success metric over the entire activity, not over each individual experience.

**Related pages:**

* Target Premium license for Auto-Target: Target Premium license (c-intro/intro.md)
* Columns of the table (visits, conversion rate, average lift, confidence level, confidence): Statistical calculations in A/B tests (c-reports/statistical-methodology/statistical-calculations.md)
* Metrics and counting methodology in the Graph View: Report settings overview (c-reports/c-report-settings/report-settings.md)
* Automated Segments report: Automated Segments report (c-reports/c-personalization-insights-reports/automated-segments-report.md)
* Important Attributes report: Important Attributes report (c-reports/c-personalization-insights-reports/important-attributes-report.md)

**Personas:**

* **marketer:** Can interpret the Table View of the Auto-Target Summary reports. The top two rows show an A/B test between visitors assigned to the control (randomly served experiences) and visitors assigned to the personalization algorithm. The remaining rows show experience-level results. A green check icon indicates that a personalized machine-learning model has been generated for that experience, and a clock icon indicates that not enough traffic has been served to build the model. The page states that there must be at least two experiences with built models (green checkmark) for personalization to begin. Where: "Table View".

**Onboarding:**

* **Level:** Intermediate
* **First minimal step:** From the Activities page, select the desired Auto-Target activity, then select the Reports tab.
* **Next:** See how automated segments responded to the offers or experiences in the activity: Automated Segments report (c-reports/c-personalization-insights-reports/automated-segments-report.md); See the top attributes that influenced the model and their relative importance: Important Attributes report (c-reports/c-personalization-insights-reports/important-attributes-report.md)

+++

<!-- ai-section-version: 1 | source-hash: 3e1d9be3 -->
