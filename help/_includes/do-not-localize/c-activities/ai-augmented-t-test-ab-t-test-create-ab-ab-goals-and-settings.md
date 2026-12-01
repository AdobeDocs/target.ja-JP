---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** The Goals & Settings page of an A/B, Experience Targeting (XT), or Multivariate Test (MVT) activity in Adobe Target is where you specify the activity settings, the reporting settings, the advanced settings, the statistical methodology, and any information about your activity that is useful to keep on hand.

**Intents:**

* Set the objective, priority, and duration of an activity.
* Choose the reporting source, the goal metric, the additional metrics, and the audiences for reporting.
* Make a success metric dependent on other success metrics.
* Choose what happens after a visitor reaches the goal and how the count is incremented.
* Choose the statistical methodology of an A/B activity and configure the Bayesian options.

**Glossary:**

* **Goals & Settings page** *(product-specific)*: the page where you specify information about the goals of the activity.
* **Objective**: optional information that helps you and your team members identify the activity.
* **Priority**: the value used when multiple activities are assigned to the same location with the same audience; the activity with the highest priority displays.
* **Legacy priorities** *(product-specific)*: the default priority option, in which you specify Low, Medium, or High.
* **Fine-grained priorities** *(product-specific)*: the priority option in which you specify a value from 0 through 999, where 0 = Low and 999 = High.
* **Reporting Source**: the solution that data is collected from: Adobe Target, Adobe Analytics, or Adobe Customer Journey Analytics.
* **Goal Metric**: the action taken by a visitor to achieve the goal.
* **Estimated Value of the Conversion**: a field that provides a value for your goal, but not for other metrics, so that Target can calculate an estimated lift in revenue.
* **Additional Metrics**: a Reporting Settings option.
* **Audiences for Reporting**: report audiences that show information about only specific audiences; by default, reports show results for all qualified visitors.
* **Dependencies**: an advanced setting that counts a visitor as reaching a success metric only if the visitor has previously reached a different success metric. Each dependency is set to Reached or Not Reached.
* **Increment Count & Keep User in Activity**: an option for what happens after a visitor reaches the goal metric; it lets you specify how the count is incremented.
* **Increment Count, Release User & Allow Reentry**: an option for what happens after a visitor reaches the goal metric; it lets you specify the experience that the visitor sees on reentry: the same experience (default), a random experience, or an unseen experience.
* **Increment Count, Release User & Bar from Reentry**: an option for what happens after a visitor reaches the goal metric; it lets you specify what the visitor sees instead of the activity content: the same experience without tracking (default), or default content or other activity content.
* **Count increment** options: Once per Entrant (default), On Every Impression (Excluding page refreshes), and On Every Impression.
* **Bayesian** *(product-specific)*: probability-based decisioning that updates beliefs as data arrives and supports continuous monitoring and smaller sample sizes. Results are expressed as the probability that one variant is better than another. Reports show Chance to Beat Control and a credible interval instead of the frequentist Confidence column.
* **Welch's t-test (Frequentist)** *(product-specific)*: the existing, traditional hypothesis-testing methodology. It uses p-values and requires a fixed sample size. Reports show a Confidence percentage and confidence interval.
* **Bayesian Configuration**: the setting that is displayed only when Bayesian is selected as the Statistical Methodology.
* **Credible Interval**: sets the range within which the true effect is expected to fall.
* **Decision Threshold**: sets the minimum probability a variant must reach, relative to Control, before it can be declared a winner.
* **Use prior knowledge from past tests?**: a toggle that provides prior knowledge from past performance to inform the Bayesian calculation.
* **Other Metadata**: any information about your activity that is useful to keep on hand for yourself or other team members.

**Guardrails:**

* You cannot change your reporting source after the activity goes live, to keep reports consistent.
* If a reporting source is specified in your account settings, the specified source is used and the Reporting Source setting is not visible.
* Only report suites that are provisioned to connect to Adobe Target are available for selection when Analytics is the reporting source. If the report suite is still missing from the list after you log out and log back in to the Adobe Experience Cloud, contact Customer Care.
* Analytics for Target (A4T) requires a tracking server to report results correctly. If you use more than one tracking server, ensure you include the correct tracking server in the Tracking Server field.
* The Estimated Value of the Conversion field is optional; however, incremental revenue for any non-revenue metric cannot be calculated without it. The field is not available for the Page Score metrics. For all revenue metrics (Revenue per Visitor, Average Order Value, Total Sales, and Orders), the estimate uses Revenue per Visitor; the data type is currency.
* Before you can disable fine-grained priorities after using them, all priorities must be set back to 0, 5, and 10.
* The time picker for the duration uses a 24-hour clock, with 00:00 being midnight. The time zone is set to the time zone configured in your browser; to use a different time zone, set your browser to another time zone and restart the browser.
* Statistical Methodology is only available for activities whose primary goal metric is Conversion. Activities with a Revenue or Engagement primary goal always use Welch's t-test.

**Applicability:**

* The available settings depend on whether you use Target or Analytics as the reporting source.
* The same settings apply to Experience Targeting (XT) and Multivariate Test (MVT) activities as to A/B activities, except for Statistical Methodology, which is available only for A/B activities.
* When the reporting solution is set to Analytics: the only available goal metric is Conversion (Analytics metrics cannot be selected as a goal); Additional Metrics is not available (the metrics defined for the Analytics report suite are applied); Audiences for Reporting is not available (the audience defined for the Analytics report suite is applied); the advanced settings option is not available (settings are managed by the Analytics server).

**Terminology:**

* Canonical name: Goals & Settings page
* Acronym: XT (Experience Targeting)
* Acronym: MVT (Multivariate Test)
* Acronym: A4T (Analytics for Target)
* Synonyms: "reporting source" = "reporting solution"; "Welch's t-test (Frequentist)" = "Welch's t-test"

**FAQ:**

* What happens after a visitor reaches the goal? The visitor continues to see the activity content, unless that visitor qualifies for a higher-priority activity. If the visitor reaches the goal again, it is counted as another conversion. This differs from the default behavior in Target Classic, which counted visitors as new when they saw the activity again.
* What happens to the priority of activities created in previous versions of Target? Low priority is converted to 0, Medium is converted to 5, and High is converted to 10. You can adjust these values as necessary.
* When can the activity start and end? The activity can start when approved, or you can set a specific date and time. Likewise, the activity can either end when it is deactivated or you can set a date and time.
* Can I choose Bayesian for any activity? No. The Statistical Methodology setting is only available for activities whose primary goal metric is Conversion, and activities with a Revenue or Engagement primary goal always use Welch's t-test.
* What is a dependency on a success metric? It counts a visitor as reaching a success metric only if the visitor has previously reached a different success metric, and each dependency is set to Reached or Not Reached.
* What are the Count increment options? Once per Entrant (default), On Every Impression (Excluding page refreshes), and On Every Impression.

**Best practices:**

* Define all the success metrics before you make one dependent on another.
* Bayesian is best suited for smaller sample sizes, continuous monitoring, stakeholders who prefer probabilities, or when you have prior knowledge from past tests to apply. It is not ideal when you require strict regulatory or compliance sign-off, or need traditional p-values.

**Related pages:**

* Differences between the reporting solutions and the advantages of each, and the settings that depend on whether you use Target or Analytics as the reporting source: Adobe Analytics as the Reporting Source for Target (c-integrating-target-with-mac/a4t/a4t.md)
* Tracking server to include in the Tracking Server field when you use more than one tracking server: Using an Analytics Tracking Server (c-integrating-target-with-mac/a4t/analytics-tracking-server.md)
* Supported activity types, sandbox and data view selection, goal metrics, and reporting setup when Customer Journey Analytics is the reporting source: Target reporting in Adobe Customer Journey Analytics (c-integrating-target-with-mac/cja/target-reporting-in-cja.md)
* Account settings and enabling fine-grained priorities: fine-grained priorities (administrating-target/reporting.md)
* Setting metrics for the goal metric: Set Metrics (c-activities/t-test-ab/t-test-create-ab/ab-set-metrics.md)
* Cases in which dependencies are not supported, and more information about advanced settings: Success Metrics (c-activities/r-success-metrics/success-metrics.md)
* How each statistical methodology is calculated and reported: Statistical calculations in A/Bn tests (c-reports/statistical-methodology/statistical-calculations.md)

**Personas:**

* **marketer:** Can set an optional objective, a priority, and a duration for an A/B, Experience Targeting (XT), or Multivariate Test (MVT) activity on the Goals & Settings page. Can choose the reporting source (Adobe Target, Adobe Analytics, or Adobe Customer Journey Analytics), unless a reporting source is specified in the account settings, in which case that source is used and the setting is not visible. Can select a goal metric; if the reporting solution is Analytics, the only available goal metric is Conversion. Can add dependencies and choose what happens after a visitor reaches the goal through the Advanced Settings option, which is not available if Adobe Analytics is the reporting source. Can choose Bayesian or Welch's t-test (Frequentist) as the Statistical Methodology of an A/B activity whose primary goal metric is Conversion. The page states that you cannot change your reporting source after the activity goes live. Where: "Goals and settings".

**Onboarding:**

* **Level:** Intermediate, Experienced
* **First minimal step:** Type an optional objective in the Activity Settings section of the Goals & Settings page to help you and your team members identify the activity.
* **Next:** To set the parameters of the goal metric: Set Metrics (c-activities/t-test-ab/t-test-create-ab/ab-set-metrics.md); To learn how each statistical methodology is calculated and reported: Statistical calculations in A/Bn tests (c-reports/statistical-methodology/statistical-calculations.md)

+++

<!-- ai-section-version: 1 | source-hash: 9f989183 -->
