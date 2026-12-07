---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** The page explains how to set up Auto-Allocate and Auto-Target activities that use Analytics as the reporting source (A4T), which goal metrics are supported, and which limitations apply.

**Intents:**

* Set up an Auto-Allocate or Auto-Target activity that uses Analytics as the reporting source.
* Choose a Primary Goal metric, either Conversion or Use an Analytics metric.
* Identify which metric types are supported as the primary goal metric.
* Identify the Analytics metrics that are no longer supported in existing activities.
* Understand the limitations that apply to both activity types, to Auto-Allocate only, or to Auto-Target only.
* Find the tutorials for setting up A4T reports in Analysis Workspace.

**Glossary:**

* **A4T** *(product-specific)*: the Adobe Target-to-Adobe Analytics integration, known as Analytics for Target, which supports Auto-Allocate and Auto-Target activities.
* **Auto-Allocate** *(product-specific)*: a multi-armed bandit capability that drives traffic to winning experiences.
* **Auto-Target** *(product-specific)*: an ensemble machine-learning algorithm that chooses the best experience for each visitor, based on the profile, behavior and context of each user.
* **Reporting Source** *(product-specific)*: the setting on the Goals & Settings page where you select Adobe Analytics, then the company and the report suite that correspond to the optimization goal.
* **Primary Goal** *(product-specific)*: the goal metric used for optimization. Choose Conversion to use Adobe Target to specify the goal, or Use an Analytics metric to select a metric from Analytics.
* **Metrics based on binomial events:** metrics based on an event that either does or does not happen, also referred to as Bernoulli, binary or discrete events. Examples: a click, a conversion, an order.
* **Metrics based on continuous events:** metrics also referred to as non-binomial or non-Bernoulli metrics. Examples: revenue, number of products ordered, session duration, number of page views in session.

**Guardrails:**

* The reporting source cannot be changed from Analytics to Target, or the reverse, after an activity has been activated.
* Calculated metrics are not supported as primary goal metrics.
* For Auto-Allocate activities that use A4T, Target uses the Adobe Analytics default attribution model.
* When Analytics is the data source for an Auto-Target activity, sessions end after six hours have elapsed. Conversions that occur after six hours are not counted.
* For Auto-Target, conversion event data that comes from Analytics is delayed by an extra six to 24 hours, so the distribution of traffic by Target trails the latest events recorded in Analytics. The delay has the largest effect in the first 48 hours after an activity is initially activated. After five days have elapsed, the performance of the activity more closely mirrors the Analytics conversion behavior.
* The "No Winner Yet" and "Winner" badges are not available in the A4T panel in Analysis Workspace, and not available when the same report is viewed in Target. A winner "star" badge shown in a Target report for an Auto-Allocate activity that uses A4T should be ignored, because it reflects regular confidence calculations, not the calculations that Auto-Allocate uses.
* As of the Adobe Target Standard/Premium 22.15.1 release (March 8 and 9, 2023), Target continues to support existing activities with the metrics that are now unsupported. After September 9, 2023, these metrics are no longer supported in existing activities, and all activities that use unsupported metrics are discontinued.
* Unsupported in Auto-Allocate activities: averagepagedepth, averagetimespentonsite, bouncerate, bounces, entries, exits, visitors (Conversion Rate, Maximize Metric Value); pageviews, reloads, visits (Maximize Metric Value).
* Unsupported in Auto-Target activities: visitors (Conversion Rate, Maximize Metric Value); cartremovals, pageviews, visits (Maximize Metric Value).

**Prerequisites and permissions:**

* A4T must be implemented for use with A/B Test and Experience Targeting activities.
* When `analyticsLogging = client_side` is used, the `sessionId` value must also be passed to Analytics.

**Terminology:**

* Canonical name: Analytics for Target — Acronym: A4T

**FAQ:**

* **Which metric types can be the primary goal metric for Auto-Allocate and Auto-Target with A4T?** Adobe Target conversion metrics, Adobe Analytics conversion metrics, and Adobe Analytics custom events.
* **How do I view the available Analytics conversion metrics or custom events?** After Use an Analytics Metric is selected, select Maximize Unique Visitor Conversion Rate to view the available Adobe Analytics conversion metrics, and Maximize Metric Value per Visitor to explore Adobe Analytics custom events.
* **Can I use a calculated metric as the primary goal metric?** No. Calculated metrics are not supported as primary goal metrics. The page says the intended result can often be achieved by selecting a custom event as the primary goal metric instead, and that Target automatically normalizes conversion metrics on a per-visit basis, so a calculated metric is not needed to perform normalization.
* **Can I change the reporting source after an activity is activated?** No. The reporting source cannot be changed from Analytics to Target, or the reverse, after an activity has been activated.
* **How often do the models train?** Auto-Allocate models continue to train every hour, as usual. Auto-Target models continue to train every 24 hours, as usual.
* **Why does the Adobe Analytics default report show narrower confidence intervals for an Auto-Allocate activity?** The confidence formula that Auto-Allocate activities use is different from the formula shown by default in the Adobe Analytics A4T panel. Auto-Allocate uses more conservative confidence intervals than regular A/B Test activities, to compensate for repeated evaluations (peeks) at the data.

**Best practices:**

* Consider using Auto-Allocate instead of Auto-Target for short-duration activities in which most traffic occurs within the first five days of the activity (recommendation).

**Related pages:**

* For the Analytics for Target integration that supports Auto-Allocate and Auto-Target: Analytics for Target (c-integrating-target-with-mac/a4t/a4t.md)
* For the Auto-Allocate multi-armed bandit capability and its overview: Auto-Allocate (c-activities/automated-traffic-allocation/automated-traffic-allocation.md)
* For the Auto-Target ensemble machine-learning algorithm and its overview: Auto-Target (c-activities/auto-target/auto-target-to-optimize.md)
* For implementing A4T before you begin: implemented for use with A/B Test and Experience Targeting activities (c-integrating-target-with-mac/a4t/a4timplementation.md)
* For creating the A/B Test activity in which you choose the traffic allocation method: creating an A/B Test activity (c-activities/t-test-ab/t-test-create-ab/test-create-ab.md)
* For step-by-step instructions to create an Auto-Allocate activity: Create an Auto-Allocate activity (c-activities/automated-traffic-allocation/create-auto-allocate-activity.md)
* For step-by-step instructions to create an Auto-Target activity: Create an Auto-Target activity (c-activities/auto-target/create-auto-target.md)
* For the "No Winner Yet" and "Winner" badges: "No Winner Yet" and "Winner" badges (c-activities/automated-traffic-allocation/determine-winner.md)

**Personas:**

* **marketer:** Can set up an Auto-Allocate or Auto-Target activity that uses Analytics as the reporting source (A4T). While creating an A/B Test activity, select Traffic Allocation, then choose Auto-Allocate to best experience or Auto-Target for personalized experiences. On the Goals & Settings page, select Adobe Analytics for the Reporting Source, then the company and the report suite, and specify the tracking server and sandbox. Can choose Conversion or Use an Analytics metric as the Primary Goal, which can be an Adobe Target conversion metric, an Adobe Analytics conversion metric or an Adobe Analytics custom event. Can use the Reports tab and View in Analytics to analyze the data further. The page states that the reporting source cannot be changed from Analytics to Target, or the reverse, after an activity has been activated. Where: "Set up the activity".

**Onboarding:**

* **Level:** Intermediate, Experienced
* **First minimal step:** While creating an A/B Test activity, select the Traffic Allocation control on the Targeting page, then choose Auto-Allocate to best experience or Auto-Target for personalized experiences.
* **Success check:** Use the Reports tab to view the reporting of the activity by the chosen Adobe Analytics metrics, and select View in Analytics to analyze the data further and segment the reporting data.
* **Previous:** Before you begin, A4T must be implemented for use with A/B Test and Experience Targeting activities: implemented for use with A/B Test and Experience Targeting activities (c-integrating-target-with-mac/a4t/a4timplementation.md)
* **Next:** For step-by-step instructions to create an Auto-Allocate activity: Create an Auto-Allocate activity (c-activities/automated-traffic-allocation/create-auto-allocate-activity.md); For step-by-step instructions to create an Auto-Target activity: Create an Auto-Target activity (c-activities/auto-target/create-auto-target.md)

+++

<!-- ai-section-version: 1 | source-hash: 6c599623 -->
