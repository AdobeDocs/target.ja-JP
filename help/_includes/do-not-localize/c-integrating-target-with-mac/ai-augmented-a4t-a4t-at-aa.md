---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** The page explains that Analytics for Target (A4T) supports Auto-Allocate and Auto-Target activities, and describes how to set them up with Adobe Analytics as the reporting source, which goal metrics are supported, and which limitations apply.

**Intents:**

* Find out whether A4T supports Auto-Allocate and Auto-Target activities.
* Choose a traffic allocation method (Manual (Default), Auto-Allocate to best experience, Auto-Target for personalized experiences) for an activity that uses Adobe Analytics as the reporting source.
* Select a Primary Goal metric (an Adobe Target conversion metric, an Adobe Analytics conversion metric or an Adobe Analytics custom event) for optimization.
* Check which metrics are no longer supported in existing Auto-Allocate and Auto-Target activities.
* Understand the limitations that apply to both activity types, to Auto-Allocate only, or to Auto-Target only.
* Know that modifications to the default Analytics for Target panel in Analysis Workspace are needed to interpret these activities.

**Glossary:**

* **A4T (Analytics for Target)** *(product-specific)*: the Adobe Target-to-Adobe Analytics integration.
* **Auto-Allocate** *(product-specific)*: a multi-armed bandit capability that drives traffic to winning experiences. Most entrants are automatically directed to higher-performing experiences, and some visitors are allocated to all experiences to maintain exploration of experiences and to recognize changes in performance trends.
* **Auto-Target** *(product-specific)*: an ensemble machine-learning algorithm that chooses the best experience for each visitor, based on each user's profile, behavior, and context, using an Adobe Analytics goal metric.
* **Traffic Allocation** *(product-specific)*: the control on the Targeting page of an A/B Test activity where the traffic allocation method is chosen in the right pane.
* **Manual (Default)**: traffic allocation method where you specify the percentage of entrants that see each experience.
* **Auto-Allocate to best experience**: traffic allocation method for Auto-Allocate.
* **Auto-Target for personalized experiences**: traffic allocation method for Auto-Target.
* **Reporting Source**: setting on the Goals & Settings page where Adobe Analytics is selected, together with the company and report suite.
* **Primary Goal**: the metric used as the optimization goal. Choose Conversion to use Adobe Target to specify the goal, or Use an Analytics metric to select an Adobe Analytics metric.
* **Maximize Unique Visitor Conversion Rate**: option shown after selecting Use an Analytics Metric, to view available Adobe Analytics conversion metrics.
* **Maximize Metric Value per Visitor**: option shown after selecting Use an Analytics Metric, to explore Adobe Analytics custom events.
* **Metrics based on binomial events**: metrics for events that either do or do not happen, such as a click, a conversion or an order.
* **Metrics based on continuous events**: metrics such as revenue, number of products ordered, session duration, or number of page views in session.
* **View in Analytics**: button on the Reports tab to dive deep and further segment reporting data.
* **Analytics for Target panel**: the default panel in Adobe Analytics Analysis Workspace, which needs modifications to interpret Auto-Allocate and Auto-Target activities.

**Guardrails:**

* Manual (Default) traffic allocation: the total for all experiences must equal 100%.
* The reporting source cannot be changed from Analytics to Target or vice versa after an activity has been activated.
* Calculated metrics are not supported as primary goal metrics.
* As of the Adobe Target Standard/Premium 22.15.1 release (March 8 & 9, 2023), Target continues to support existing activities with the metrics that are now unsupported. The page states that after September 9, 2023, these metrics will no longer be supported in existing activities and all activities using non-supported metrics will be discontinued.
* Auto-Allocate, metrics no longer supported (in Conversion Rate and Maximize Metric Value): averagepagedepth, averagetimespentonsite, bouncerate, bounces, entries, exits, visitors. No longer supported in Maximize Metric Value only: pageviews, reloads, visits.
* Auto-Target, metrics no longer supported: visitors (in Conversion Rate and Maximize Metric Value); cartremovals, pageviews, visits (in Maximize Metric Value only).
* Auto-Allocate: models continue to train every hour. Target uses the Adobe Analytics default attribution model.
* Auto-Allocate: the confidence formula differs from the one shown by default in the Adobe Analytics A4T panel. Auto-Allocate uses more conservative confidence intervals than regular A/B Test activities, so the default report in Adobe Analytics shows narrower confidence intervals than those used by the Auto-Allocate algorithm.
* Auto-Allocate: the "No Winner Yet" and "Winner" badges are not available in the A4T panel in Analysis Workspace, nor if the same report is viewed in Target. A winner "star" badge shown in a Target report for an Auto-Allocate activity using A4T should be ignored, because it reflects regular confidence calculations, not those used by Auto-Allocate.
* Auto-Target: models continue to train every 24 hours. Conversion event data coming from Analytics is delayed by an extra six to 24 hours, so the distribution of traffic by Target trails the latest events recorded in Analytics. This delay has the largest effect in the first 48 hours after activation, and the activity's performance more closely mirrors Analytics conversion behavior after five days.
* Auto-Target with Analytics as the data source: sessions end after six hours, and conversions occurring after six hours are not counted.
* Modifications to the default Analytics for Target panel are required to correctly interpret Auto-Allocate and Auto-Target activities, because of differences between experimentation activities (manual A/B and Auto-Allocate) and personalization activities (Auto-Target).

**Prerequisites and permissions:**

* Make sure that A4T is implemented for use with A/B Test and Experience Targeting activities.
* If you use `analyticsLogging = client_side`, you must also pass the `sessionId` value to Analytics.

**Terminology:**

* Canonical name: Analytics for Target — Acronym: A4T — variants: Adobe Target-to-Adobe Analytics integration.
* Synonyms (binomial events): "binomial" = Bernoulli = binary = discrete.
* Synonyms (continuous events): "continuous" = non-binomial = non-Bernoulli.
* Do not confuse: "Metrics based on binomial events" ≠ "Metrics based on continuous events".
* Do not confuse: "Auto-Allocate" (experimentation activity, with manual A/B) ≠ "Auto-Target" (personalization activity).
* Do not confuse: "Maximize Unique Visitor Conversion Rate" (view available Adobe Analytics conversion metrics) ≠ "Maximize Metric Value per Visitor" (explore Adobe Analytics custom events).
* Do not confuse: "Conversion" (use Adobe Target to specify the optimization goal) ≠ "Use an Analytics metric" (select an Adobe Analytics metric).

**FAQ:**

* **Does A4T support Auto-Allocate and Auto-Target activities?** Yes, the A4T integration supports both.
* **Which metric types can be the primary goal metric?** Adobe Target conversion metrics, Adobe Analytics conversion metrics and Adobe Analytics custom events.
* **Are calculated metrics supported as primary goal metrics?** No. The page says it is often possible to select a custom event instead.
* **Can the reporting source be changed after activation?** No, it cannot be changed from Analytics to Target or vice versa after an activity has been activated.
* **How often do the models train?** Auto-Allocate models train every hour, and Auto-Target models train every 24 hours.
* **Why does Auto-Target trail Analytics events?** Conversion event data coming from Analytics is delayed by an extra six to 24 hours.

**Examples:**

* To optimize for a metric such as "form completions per visitor", select a custom event corresponding to "form completions" as the primary goal metric. Target automatically normalizes conversion metrics on a per-visit basis, so a calculated metric is not needed for normalization.

**Best practices:**

* Recommendation (Auto-Allocate and Auto-Target with Analytics as the reporting source): you should always view reports in Analytics.
* Recommendation (Auto-Target): consider using Auto-Allocate instead of Auto-Target for short-duration activities in which most traffic occurs within the first five days of the activity's life.

**Related pages:**

* For the Analytics for Target integration overview: Analytics for Target (c-integrating-target-with-mac/a4t/a4t.md)
* To implement A4T before using these activities: implemented A4T for use with A/B Test and Experience Targeting activities (c-integrating-target-with-mac/a4t/a4timplementation.md)
* To create the activity and choose the traffic allocation method: creating an A/B Test activity (c-activities/t-test-ab/t-test-create-ab/test-create-ab.md)
* For the Auto-Allocate capability: Auto-Allocate (c-activities/automated-traffic-allocation/automated-traffic-allocation.md)
* For the Auto-Allocate to best experience method: Auto-Allocate overview (c-activities/automated-traffic-allocation/automated-traffic-allocation.md)
* For the Auto-Target algorithm and method: Auto-Target overview (c-activities/auto-target/auto-target-to-optimize.md)
* For step-by-step Auto-Allocate setup: Create an Auto-Allocate activity (c-activities/automated-traffic-allocation/create-auto-allocate-activity.md)
* For step-by-step Auto-Target setup: Create an Auto-Target activity (c-activities/auto-target/create-auto-target.md)
* For the Auto-Allocate winner badges: "No Winner Yet" and "Winner" badges (c-activities/automated-traffic-allocation/determine-winner.md)

**Personas:**

* **marketer:** Can choose a traffic allocation method (Manual (Default), Auto-Allocate to best experience or Auto-Target for personalized experiences) with the Traffic Allocation control on the Targeting page of an A/B Test activity. Can select Adobe Analytics as the Reporting Source on the Goals & Settings page, together with the company and report suite. Can choose a Primary Goal: Conversion, or Use an Analytics metric. Can use View in Analytics on the Reports tab to segment reporting data. Where: "Glossary".

**Onboarding:**

* **Level:** Intermediate, Experienced
* **First minimal step:** While creating an A/B Test activity, select the Traffic Allocation control on the Targeting page and choose the traffic allocation method in the right pane.
* **Success check:** Use the Reports tab to view your activity's reporting by your choice of Adobe Analytics metrics, and select View in Analytics to segment the reporting data further.
* **Previous:** Before using these activities, make sure that A4T is implemented for A/B Test and Experience Targeting activities: implemented A4T for use with A/B Test and Experience Targeting activities (c-integrating-target-with-mac/a4t/a4timplementation.md)
* **Next:** For step-by-step instructions on Auto-Allocate activities: Create an Auto-Allocate activity (c-activities/automated-traffic-allocation/create-auto-allocate-activity.md); For step-by-step instructions on Auto-Target activities: Create an Auto-Target activity (c-activities/auto-target/create-auto-target.md)

+++

<!-- ai-section-version: 1 | source-hash: 508a6193 -->
