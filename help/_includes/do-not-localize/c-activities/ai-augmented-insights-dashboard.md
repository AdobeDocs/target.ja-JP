---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** The Adobe Target Dashboard gives a high-level view of how your organization uses Adobe Target over time, with KPIs, an activity type breakdown, A/B testing metrics, and an Activities Over Time graph for a selected time range.

**Intents:**

* Read the Adobe Target Dashboard to understand adoption, activity volume, and experimentation usage at a glance.
* Select a time range to scope the data shown on the dashboard.
* Interpret the KPI cards: Total live activities, Activities live or modified, Ended activities, and Published activities.
* Identify which Target capabilities your organization relies on most with the Activity Type chart, and how frequently A/B testing is used with the A/B testing metrics.
* Identify trends, spikes, or quiet periods with the Activities Over Time graph.
* Export a snapshot of the dashboard with Download as PNG.

**Glossary:**

* **Adobe Target Dashboard** *(product-specific)*: a high-level view of how your organization uses Adobe Target over time.
* **Experimentation Accelerator** *(product-specific)*: reached from the banner on the dashboard, a lightweight entry point to tools that streamline experimentation workflows and simplify experiment setup, analysis, and decision-making.
* **Total live activities** *(product-specific)*: the number of activities that were live at any point during the selected time range. An activity is considered live if it was actively serving traffic, even if it started before or ended after the selected period.
* **Activities live or modified** *(product-specific)*: the total number of activities in your organization that were live, created, or modified within the selected time frame.
* **Ended activities** *(product-specific)*: the number of activities that reached a completion or stop date during the selected time range.
* **Published activities** *(product-specific)*: the number of activities that were published during the selected time range. An activity is considered published when it is made live for the first time. If an activity is made live, stopped, and then made live again, only the first occurrence is counted in this metric.
* **Activity Type** chart *(product-specific)*: shows the distribution of live activities by type during the selected time range, including A/B Test, Experience Targeting, Recommendations, Automated Personalization, and Multivariate Test.
* **Total live A/B Test activities** *(product-specific)*: the number of A/B Test activities that were live at any point during the selected time range.
* **Total A/B Tests published** *(product-specific)*: the number of A/B Test activities that were published during the selected time range.
* **Activities Over Time** graph *(product-specific)*: tracks the number of activities created, modified, and published across the selected time range.

**Guardrails:**

* Metrics might include activities that started before or ended after the selected time range.
* An activity can be counted in multiple metrics depending on its lifecycle (for example, both published and completed).
* The dashboard focuses on usage and adoption, not performance outcomes.
* The selected time range applies consistently across all metrics and charts on the dashboard.
* Some metrics reflect activities that were live at any point during the time range; others reflect activities that were created, published, or completed within the time range. As a result, totals across metrics might not add up exactly (for example, many activities can be started and completed within the same time frame).

**Terminology:**

* Canonical name: Adobe Target Dashboard (the page title is Adobe Target Insights Dashboard).
* Variant: dashboard.

**FAQ:**

* **Which time ranges can I select?** You select a time range to scope the data shown on the dashboard, for example, the last week, last year, or all time.
* **Does the selected time range apply to every chart?** Yes, the selected time range applies consistently across all metrics and charts on the dashboard.
* **Why might totals across metrics not add up exactly?** Some metrics reflect activities that were live at any point during the time range, while others reflect activities that were created, published, or completed within the time range.
* **Is an activity counted more than once in Published activities if it is made live again?** No, only the first occurrence is counted in this metric.
* **Where do I find lift or statistical performance?** In the individual activity reports within Adobe Target, because the dashboard focuses on usage and adoption, not performance outcomes.
* **How do I export a snapshot of the dashboard?** Select Download as PNG from the advanced menu.

**Related pages:**

* For detailed results, lift, or statistical performance: individual activity reports (c-reports/reports.md)

**Personas:**

* **marketer:** Can select a time range, for example the last week, last year, or all time, to scope the data shown on the dashboard. Can export a snapshot of the dashboard by selecting Download as PNG from the advanced menu. The page states that the selected time range applies consistently across all metrics and charts on the dashboard. Where: "Time range selection".
* **decision-maker:** Can use the dashboard to view usage and adoption for a selected time range. The page states that the dashboard focuses on usage and adoption, not performance outcomes, and that metrics might include activities that started before or ended after the selected time range. Where: "Guardrails".

**Onboarding:**

* **Level:** Beginner
* **First minimal step:** Select a time range, for example the last week, last year, or all time, to scope the data shown on the dashboard.
* **Next:** Review detailed results, lift, or statistical performance: individual activity reports (c-reports/reports.md)

+++

<!-- ai-section-version: 1 | source-hash: 5232bc05 -->
