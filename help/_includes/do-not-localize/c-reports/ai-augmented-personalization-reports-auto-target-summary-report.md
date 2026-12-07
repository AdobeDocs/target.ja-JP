---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** The Auto-Target Summary report shows how the personalization algorithm of an Auto-Target activity performs compared with randomly served experiences, and how to display and interpret it.

**Intents:**

* Display the Auto-Target Summary report from the Reports tab of an Auto-Target activity.
* Switch between Table View, Graph View, the Automated Segments report and the Important Attributes report.
* Interpret the rows and columns of the table.
* Interpret the model icons (green check and clock) shown next to experiences.
* Interpret the lift of an experience.
* Evaluate the results of an Auto-Target activity in Adobe Target.

**Glossary:**

* **Auto-Target Summary report** *(product-specific)*: report that compares the performance of the personalization algorithm of an Auto-Target activity with randomly served experiences.
* **Auto-Target** *(product-specific)*: the type of activity whose results this report shows.
* **Table View**: the report shown as a table.
* **Graph View**: the report shown as a graph, with two drop-down lists to choose the metrics, the counting methodology, and more.
* **Green check icon** *(product-specific)*: indicates that a personalized machine-learning model has been generated for that experience.
* **Clock icon** *(product-specific)*: indicates that not enough traffic has been served to build the model.
* **Automated Segments report** *(product-specific)*: shows how automated segments defined by the Target personalization models responded to the offers and experiences in the activity.
* **Important Attributes report** *(product-specific)*: shows the top attributes that influenced the model and their relative importance.
* **Personalization Insights reports**: the two reports opened by the Automated Segments and Important Attributes icons.

**Guardrails:**

* At least two experiences must have built models (green check) for personalization to begin.

**Prerequisites and permissions:**

* Auto-Target is available as part of the Target Premium solution. It is not included with Target Standard without a Target Premium license.

**Terminology:**

* Canonical name: Auto-Target Summary report
* Canonical name: Adobe Target — Acronym: AT

**FAQ:**

* **Where do I find the Auto-Target Summary report?** It is available from the Reports tab of the Auto-Target activity.
* **What do the top two rows of the table show?** The results of an A/B test between the visitors assigned to the control (randomly served experiences) and the visitors assigned to the personalization algorithm.
* **What do the remaining rows show?** Experience-level results. For each experience, they compare the average response of the visitors who were shown that experience as a randomly served control with the average response of the visitors who were shown the experience by the personalization algorithm.
* **What does a clock icon next to an experience mean?** Not enough traffic has been served to build the model for that experience.
* **How many experiences need a built model for personalization to begin?** At least two experiences must have built models (green check).
* **How do I open the Automated Segments and Important Attributes reports?** Select the matching icon after selecting the Reports tab.
* **Can experiences show different model icons?** Yes, the model is built per experience, so some experiences can display a green check and others a clock icon. In this case, additional traffic is sent to the experiences with unbuilt models, to speed up the building of models for all experiences.
* **How do I interpret the highest lift?** Experiences with the highest lift can be understood as having the highest differentiation within the population. That is, the algorithm has found a segment that prefers that particular experience the most.

**Best practices:**

* Be cautious when you interpret the lift of individual experiences, because the personalization algorithm attempts to optimize the success metric over the entire activity, not over each individual experience.

**Related pages:**

* Learn about the Target Premium license: Target Premium license (c-intro/intro.md)
* Filter a long list of activities: Display a report (c-reports/reports.md)
* Open the Automated Segments report: Automated Segments report (c-reports/c-personalization-insights-reports/automated-segments-report.md)
* Open the Important Attributes report: Important Attributes report (c-reports/c-personalization-insights-reports/important-attributes-report.md)
* Interpret the columns of the table: Statistical calculations in A/B tests (c-reports/statistical-methodology/statistical-calculations.md)
* Choose metrics and counting methodology in Graph View: Get started with report settings (c-reports/c-report-settings/report-settings.md)
* Learn more about the two Personalization Insights reports: Personalization Insights reports (c-reports/c-personalization-insights-reports/personalization-insights-reports.md)

**Personas:**

* **marketer:** Can display the Auto-Target Summary report from the Reports tab of an Auto-Target activity and switch between Table View, Graph View, the Automated Segments report and the Important Attributes report. Can interpret the top two table rows, which show an A/B test between the randomly served control and the personalization algorithm, and the experience-level rows. Can read the green check and clock model icons and interpret the lift of each experience. The page states that at least two experiences must have built models (green check) for personalization to begin. Where: "Table View".

**Onboarding:**

* **Level:** Intermediate
* **First minimal step:** From the Activities page, select the Auto-Target activity, then select the Reports tab and the icon of the view that you want to display.
* **Success check:** A green check icon next to an experience indicates that a personalized machine-learning model has been generated for that experience.
* **Previous:** Auto-Target is part of Target Premium and is not included with Target Standard without a Target Premium license: Target Premium license (c-intro/intro.md)
* **Next:** Open the Automated Segments report from the icon in the Auto-Target Summary report: Automated Segments report (c-reports/c-personalization-insights-reports/automated-segments-report.md); Open the Important Attributes report from the icon in the Auto-Target Summary report: Important Attributes report (c-reports/c-personalization-insights-reports/important-attributes-report.md)

+++

<!-- ai-section-version: 1 | source-hash: f3230c8f -->
