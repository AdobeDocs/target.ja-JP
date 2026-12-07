---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** The Automated Segments report shows how the automated segments defined by the Target personalization models responded to the offers and experiences of an Automated Personalization (AP) or Auto-Target (AT) activity, and this page explains how to access and interpret it.

**Intents:**

* Access the Automated Segments report for an AP or AT activity.
* Interpret the elements of the report: the left-hand side panel, the center graph, the pie charts, the dual-axis bar chart, the pink bar, the blue bar and the grey dotted line.
* Understand how automated segments are defined and how they are ordered.
* Read an automated segment defined by one attribute or by two attributes.
* Explain why only some offers or experiences appear in the report, or why its traffic differs from the Summary report.

**Glossary:**

* **Automated Segments report:** One of the two Personalization Insights reports available to users of AP and AT activities. It shows how different automated segments defined by the Target personalization models responded to the offers and experiences of the activity. *(product-specific)*
* **Automated segment:** Like an audience, but defined by the Target personalization models instead of by the marketer. It is made up of specific values (or value ranges) of specific attributes. Automated segments can overlap, so they are not mutually exclusive. *(product-specific)*
* **Personalized visits:** Visits in the activity for which the Target personalization model selected the offer or experience. The size of a segment is based only on personalized visits. *(product-specific)*
* **Pink bar:** Represents the conversion rate and uses the bottom axis of the graph.
* **Blue bar:** Represents the number of visits and uses the top axis of the graph.
* **Grey dotted line:** Represents the conversion rate for all personalized visits in the activity, across all offers or experiences and automated segments.
* **Any Card Clicked:** A success metric that records one conversion when a visitor clicks at least one card in the experience. *(product-specific)*

**Guardrails:**

* The left-hand side panel lists up to 100 of the largest automated segments identified by the Target personalization models for the activity.
* The report is not available until at least 15 days after you have activated the activity.
* The available date ranges are 15 days, 30 days, and 60 days.
* The CSV download includes additional automated segments beyond the top segments included in the UI, along with how those segments performed against your offers or experiences.
* An automated segment can be defined by one, two, three, or four attributes.

**Terminology:**

* Canonical name: Automated Segments report
* Acronyms: AP = Automated Personalization; AT = Auto-Target (the activities that use this report)
* Do not confuse: "personalized traffic" ≠ "targeted traffic". The Personalization Insights reports include only personalized traffic, which is traffic that saw content selected by the Target personalization models. The summary performance report in AP and AT includes control versus targeted traffic.
* Do not confuse: "Personalization Insights" reports ≠ the "Summary" report of the activity.

**FAQ:**

* **What is an automated segment?** It is like an audience, but it is defined by the Target personalization models instead of by the marketer. It is made up of specific values (or value ranges) of specific attributes, and automated segments overlap.
* **What decides the order of the automated segments?** A score is computed for each segment, based on its size and how differently it performed to the content in your activity. Larger segments with larger differences in how they responded to the different content appear closer to the top of the list. The order of the attributes within a segment card is not based on any logic.
* **Why do all cards in a multi-card AP experience show the same conversion rate when using "Any Card Clicked"?** Optimization and reporting are evaluated at the experience level, so the click is attributed to the experience as a whole. This behavior is expected.
* **Why are only some of my offers or experiences showing up in the report?** It is likely that models are not built for those specific offers or experiences.
* **Why does the total visitor traffic in the report not match my AP or AT Summary report?** The Personalization Insights reports include only personalized traffic, while the summary performance report includes control versus targeted traffic.

**Examples:**

* **Automated segment defined by one attribute:** Visitors in this segment saw the AP activity on a weekday outside of typical working hours or on a weekend.
* **Automated segment defined by two attributes:** Visitors in this segment had fewer than three page views in their current visit and were geographically based within the Latitude 42.57 and 47.29 (approximately between New Hampshire/Oregon and Washington/Maine for a US-based company).

**Related pages:**

* To see the requirements an activity must meet to display the report: Considerations (c-reports/c-personalization-insights-reports/personalization-insights-reports.md)
* To follow the steps that open the reports: Access the reports (c-reports/c-personalization-insights-reports/personalization-insights-reports.md)
* To learn more about the Target personalization models and the Random Forest personalization algorithm: Random Forest Algorithm (c-activities/t-automated-personalization/algo-random-forest.md)
* To learn more about the attributes the models use to create the automated segments: Data Collection for Target's Personalization Algorithms (c-activities/t-automated-personalization/ap-data.md)
* For the questions that apply to both Personalization Insights reports: Frequently asked questions (c-reports/c-personalization-insights-reports/personalization-insights-reports.md)

**Personas:**

* **marketer:** Can open the Automated Segments report for an AP or AT activity. Can read up to 100 of the largest automated segments in the left-hand side panel. Can select a segment to update the center graphs. The graphs show the pie charts, the pink bar for conversion rate, the blue bar for visits and the grey dotted line for the conversion rate of all personalized visits. Can download the report in CSV format to get additional automated segments beyond the top segments in the UI. The page states that the report is not available until at least 15 days after you have activated the activity. Where: "Interpret the report".

**Onboarding:**

* **Level:** Intermediate
* **First minimal step:** Follow the steps in Access the reports and select the Automated Segments icon to open the report.
* **Success check:** The left-hand side panel lists the largest automated segments, and selecting a segment updates the center graphs with the pie charts and the dual-axis bar chart.
* **Previous:** To see the requirements that an activity must meet to display the report: Considerations (c-reports/c-personalization-insights-reports/personalization-insights-reports.md)
* **Next:** To learn more about the Target personalization models: Random Forest Algorithm (c-activities/t-automated-personalization/algo-random-forest.md); To learn more about the attributes the models use to create the automated segments: Data Collection for Target's Personalization Algorithms (c-activities/t-automated-personalization/ap-data.md)

+++

<!-- ai-section-version: 1 | source-hash: 23522e60 -->
