---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** The Goals & Settings page of an A/B activity is where you set the activity settings (objective, priority, duration), the reporting settings (reporting source, goal metric, additional metrics, audiences), the advanced settings (dependencies, what happens after the goal is reached, count increment), the statistical methodology, and other metadata.

**Intents:**

* Set an optional objective, a priority, and a start and end for the activity.
* Choose the reporting source: Adobe Target, Adobe Analytics, or Adobe Customer Journey Analytics.
* Choose a goal metric and, optionally, an estimated value of the conversion.
* Make a success metric depend on other success metrics.
* Choose what happens after a visitor reaches the goal and how the count is incremented.
* Choose the statistical methodology (Bayesian or Welch's t-test (Frequentist)) and configure the Bayesian options.

**Glossary:**

* **Objective:** Optional information that helps you and your team members identify the activity.
* **Priority:** Decides which activity displays when two or more activities are assigned to the same location with the same audience; the activity with the highest priority displays.
* **Legacy priorities (default):** Priority values Low, Medium, or High.
* **Fine-grained priorities:** Priority values from 0 through 999, where 0 = Low and 999 = High.
* **Reporting Source:** The solution that data is collected from.
* **Goal Metric:** The action taken by a visitor to achieve the goal, for example a Conversion metric with parameters that determine when success is achieved.
* **Estimated Value of the Conversion:** An optional field, if enabled, that gives a value for your goal and enables Target to calculate an estimated lift in revenue. *(product-specific)*
* **Audiences for Reporting:** Report audiences that show information about only specific audiences; by default, reports show results for all qualified visitors.
* **Dependencies:** An option that counts a visitor as reaching a success metric only if the visitor has previously reached a different success metric. Each metric the success metric depends on is set to Reached or Not Reached.
* **Increment Count & Keep User in Activity:** Option for what happens after a visitor reaches the goal metric: you specify how the count is incremented.
* **Increment Count, Release User & Allow Reentry:** After the goal, you specify the experience that the visitor sees on reentry: the same experience (default), a random experience, or an unseen experience.
* **Increment Count, Release User & Bar from Reentry:** After the goal, you specify what the visitor sees instead of the activity content: the same experience without tracking (default), or default content or other activity content.
* **Count increment options:** Once per Entrant (default), On Every Impression (Excluding page refreshes), and On Every Impression.
* **Bayesian:** Probability-based decisioning that updates beliefs as data arrives and supports continuous monitoring and smaller sample sizes; results are expressed as the probability that one variant is better than another. Reports show Chance to Beat Control and a credible interval instead of the Confidence column.
* **Welch's t-test (Frequentist):** The existing, traditional hypothesis-testing methodology. It uses p-values and requires a fixed sample size; reports show a Confidence percentage and confidence interval.
* **Credible Interval, Decision Threshold, Use prior knowledge from past tests?:** The three Bayesian Configuration options. Credible Interval sets the range within which the true effect is expected to fall. Decision Threshold sets the minimum probability a variant must reach, relative to Control, before it can be declared a winner. Use prior knowledge from past tests? provides prior knowledge from past performance to inform the Bayesian calculation.

**Guardrails:**

* You cannot change your reporting source after the activity goes live, to keep reports consistent.
* If a reporting source is specified in your account settings, the specified source is used and the Reporting Source setting is not visible.
* If the reporting solution is Analytics, the only available goal metric is Conversion, and Analytics metrics cannot be selected as a goal.
* If the reporting solution is Analytics, Additional Metrics and Audiences for Reporting are not available: the metrics and the audience defined for the Analytics report suite are applied.
* If you use Adobe Analytics as your reporting source, settings are managed by the Analytics server and the advanced settings option is not available.
* Before you can disable fine-grained priorities after using them, all priorities must be set back to 0, 5, and 10.
* For activities created in previous versions of Target, Low priority is converted to 0, Medium is converted to 5, and High is converted to 10; you can adjust these values as necessary.
* The Estimated Value of the Conversion field is optional; however, incremental revenue for any non-revenue metric cannot be calculated without it. The field is not available for the Page Score metrics. For all revenue metrics (Revenue per Visitor, Average Order Value, Total Sales, and Orders), the estimate uses Revenue per Visitor, and the data type is currency.
* The Statistical Methodology setting is only available for activities whose primary goal metric is Conversion; activities with a Revenue or Engagement primary goal always use Welch's t-test.
* The Bayesian Configuration setting is displayed only when Bayesian is selected as the Statistical Methodology.
* The time picker uses a 24-hour clock, with 00:00 being midnight, and the time zone is the one configured in your browser; to use a different time zone, set your browser to another time zone and restart the browser.

**Prerequisites and permissions:**

* To use fine-grained priorities, access Administration > Reporting, then toggle the Enable Fine-Grained Priorities option.
* To use Analytics as the reporting source, you select an Analytics report suite to receive Target activity data. Only report suites that are provisioned to connect to Adobe Target are available for selection.
* Analytics for Target (A4T) requires a tracking server to report results correctly. A default tracking server displays in the Tracking Server field; if you use more than one tracking server, ensure you include the correct tracking server in this field.

**Applicability:**

* The same settings apply to Experience Targeting (XT) and Multivariate Test (MVT) activities, except for Statistical Methodology, which is available only for A/B activities.

**Terminology:**

* Canonical name: Goals & Settings page (page heading: Goals and settings); sections: Activity Settings, Reporting Settings, Advanced Settings, Statistical Methodology, Other Metadata.
* Acronyms used on the page: XT = Experience Targeting; MVT = Multivariate Test; A4T = Analytics for Target.
* Do not confuse: "Legacy priorities" (Low, Medium, High) ≠ "Fine-grained priorities" (0 through 999).
* Do not confuse: "Reached" ≠ "Not Reached" (the two states of a dependency).
* Do not confuse: "Increment Count & Keep User in Activity" ≠ "Increment Count, Release User & Allow Reentry" ≠ "Increment Count, Release User & Bar from Reentry".
* Do not confuse: "Bayesian" (reports Chance to Beat Control and a credible interval) ≠ "Welch's t-test (Frequentist)" (reports Confidence and a confidence interval).

**FAQ:**

* **What happens if two activities are assigned to the same location with the same audience?** The activity with the highest priority displays.
* **Can I change the reporting source after the activity goes live?** No. You cannot change your reporting source after the activity goes live, to keep reports consistent.
* **Why can I not see the Reporting Source setting?** If a reporting source is specified in your account settings, the specified source is used and this setting is not visible.
* **What goal metric is available if the reporting solution is Analytics?** Only Conversion; Analytics metrics cannot be selected as a goal.
* **What happens after a visitor reaches the goal?** The visitor continues to see the activity content unless the visitor qualifies for a higher-priority activity, and if the visitor reaches the goal again it is counted as another conversion. You can also choose one of the three options for what happens after a visitor reaches the goal metric.
* **When can I choose the Bayesian methodology?** Only for activities whose primary goal metric is Conversion, and only for A/B activities.

**Troubleshooting:**

* The report suites that you expect are not in the list: first try logging out and logging back in to the Adobe Experience Cloud and try again. If the report suite is still missing from the list, contact Customer Care.

**Examples:**

* Dependency: an activity conversion might be valid only if the visitor clicks the offer or reaches a particular page before converting.
* Bayesian result: "92% probability that Variant B beats Control".

**Related pages:**

* Differences between the reporting solutions and the advantages of each: Adobe Analytics as the Reporting Source for Target (c-integrating-target-with-mac/a4t/a4t.md)
* Enabling fine-grained priorities and the reporting source specified in your account settings: fine-grained priorities (administrating-target/reporting.md)
* More about the Analytics tracking server: Using an Analytics Tracking Server (c-integrating-target-with-mac/a4t/analytics-tracking-server.md)
* Supported activity types, sandbox and data view selection, goal metrics, and reporting setup with Customer Journey Analytics: Target reporting in Adobe Customer Journey Analytics (c-integrating-target-with-mac/cja/target-reporting-in-cja.md)
* More about setting metrics: Set Metrics (c-activities/t-test-ab/t-test-create-ab/ab-set-metrics.md)
* Cases in which dependencies are not supported: Add dependency (c-activities/r-success-metrics/success-metrics.md)
* More about advanced settings: Success Metrics (c-activities/r-success-metrics/success-metrics.md)
* How each statistical methodology is calculated and reported: Statistical calculations in A/Bn tests (c-reports/statistical-methodology/statistical-calculations.md)

**Personas:**

* **marketer:** Can set an optional objective, a priority (Low, Medium or High, or 0 through 999 with fine-grained priorities) and a start and end for the activity on the Goals & Settings page. Can choose the reporting source (Adobe Target, Adobe Analytics or Adobe Customer Journey Analytics), a goal metric and an optional Estimated Value of the Conversion. Can add report audiences, add a dependency (Reached or Not Reached), choose what happens after a visitor reaches the goal and the count increment, and choose Bayesian or Welch's t-test (Frequentist). The page states that you cannot change your reporting source after the activity goes live. Where: "Goals and settings".

**Onboarding:**

* **Level:** Intermediate, Experienced
* **First minimal step:** Select the More icon in the My Primary Goal section, then select Advanced Settings to specify dependencies and what happens after a visitor reaches the goal.

+++

<!-- ai-section-version: 1 | source-hash: 3b65ac89 -->
