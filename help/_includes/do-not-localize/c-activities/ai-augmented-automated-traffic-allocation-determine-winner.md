---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** Explains how to identify the winning experience of an Auto-Allocate A/B activity in Adobe Target, which statistical guarantees Auto-Allocate provides, and how to read the lift and confidence figures in the report.

**Intents:**

* Identify whether an Auto-Allocate activity has a winner by reading the "No Winner Yet" and "Winner: Experience X" badges.
* Understand the statistical guarantees of Auto-Allocate, including the effective false-positive rate.
* Understand how Confidence in an Auto-Allocate activity differs from the confidence of manual A/B tests.
* Read the Control experience, Lift, Confidence Interval, Winner and Confidence number figures on the Reports tab.
* Understand why all Confidence values can show 0%.

**Glossary:**

* **Auto-Allocate** *(product-specific)*: activity type designed to find the best experience among all options, not only to make pairwise comparisons with the control.
* **"No Winner Yet" badge**: badge displayed at the top of the activity page until the activity reaches the minimum number of conversions with sufficient confidence.
* **"Winner: Experience X" badge**: badge displayed at the top of the activity page when a clear winner is declared.
* **Effective false-positive rate**: at the end of an A/B activity, Auto-Allocate guarantees that the determined winner has an effective false-positive rate of 5%, which means that only 5% of the time the determined winner is not actually the best experience among all the experiences in the activity.
* **Confidence** (Auto-Allocate): probability of an experience being the winner within a 1% margin of error. The algorithm uses a minimum detectable effect of 1% between the best and the second-best conversion rates.
* **Control experience**: the first experience (named Experience A by default), always defined as the "Control" experience on the Reports tab. It is not treated as a true statistical control in the modeling, but it is treated as a reference or baseline for some figures in the report.
* **Lift**: value, with its 95% bounds, calculated for each experience with reference to the defined "Control" experience.
* **Confidence Interval**: bars that represent the 95% confidence interval around the mean estimate of the conversion rate of an experience. The bar of the "Control" experience is gray, the portions below the confidence interval of the "Control" experience are red, and the portions above it are green.
* **Winner**: a winner is found when the 95% Confidence Interval of the leading experience does not overlap with any other experience. It is designated with a green star badge to the left of the experience name and in the "Winner" banner.
* **Confidence number**: figure reported next to the currently leading or winning experience. With two experiences, it is the confidence level that the experience is performing better than the other experience. With more than two experiences, it is the confidence level that the experience is performing better than the defined "Control" experience.

**Guardrails:**

* Target shows a winner after a predefined minimum number of conversions, but does not consider the base conversion rates of a site and other important aspects that are fed into the Adobe Target Sample Size Calculator to determine the duration of the activity. As a result, Target might display a winner earlier than warranted.
* In Auto-Allocate tests, a negative lift value is not reported when an experience performs worse than the defined control; "---" is displayed instead.
* The "Control" experience cannot have lift relative to itself, so the report shows a blank "---" value for it.
* If the "Control" experience is winning, no "Confidence" figure is reported.

**Applicability:**

* Applies: Auto-Allocate A/B activities, including the winner badge in the information pop-up of an activity in the Activities list.
* Does not apply: the "No Winner Yet" and "Winner" badges do not appear in the A4T panel in Analysis Workspace or when you view the same report in Target, for Auto-Allocate activities that use Analytics as the reporting source (A4T).
* Applies: for an A/A test, the winner badge should never appear, because the expected behavior is to run indefinitely.

**Terminology:**

* Canonical name: Adobe Target — variants: Target
* Acronym: A4T (used on the page for activities that use Analytics as the reporting source)
* Do not confuse: "Confidence" in an Auto-Allocate activity (probability of an experience being the winner within a 1% margin of error) ≠ confidence in manual A/B tests.
* Do not confuse: the "Control" experience on the Reports tab (a reference or baseline for some figures) ≠ a true statistical control.

**FAQ:**

* **Why are all confidence values still showing 0% a few days into the activity?** Manual A/B tests and Auto-Allocate use different statistics to display Confidence values. Auto-Allocate starts showing confidence only after the winning experience gathers 60% confidence. If the report shows 0% across the board, it is likely too early in the activity.
* **Which experiences have a non-zero confidence value?** Only a winning experience (which is most likely to be the winner) has a non-zero confidence value. All others display 0%.
* **When do confidence levels typically appear?** In about half the time that a normal A/B test would take to complete, although this time frame is not guaranteed. Typically, confidence starts showing after each experience has amassed at least 50% of the required samples per experience.
* **Are the "No Winner," "Winner," and "star" badges available for Auto-Allocate activities that use Analytics as the reporting source (A4T)?** No, they do not appear in the A4T panel in Analysis Workspace or when the same report is viewed in Target.
* **How often is the determined winner not actually the best experience?** Only 5% of the time, at the end of an A/B activity.

**Troubleshooting:**

* **A winner "star" badge in a Target report for an A4T Auto-Allocate activity:** ignore it.

**Best practices:**

* The final decision to pick the winner should always be based on the results of the Adobe Target Sample Size Calculator.

**Related pages:**

* General information about declaring a winner: Ten common A/B testing pitfalls and how to avoid them (c-activities/t-test-ab/common-ab-testing-pitfalls.md)
* Expected behavior of an A/A test with identical experiences: A/A test (c-activities/t-test-ab/aa-testing.md)
* Deciding on the winner and activity duration: Sample Size Calculator (c-activities/t-test-ab/sample-size-determination.md)
* Limitations and notes for A4T Auto-Allocate activities: Auto-Allocate (c-integrating-target-with-mac/a4t/a4t-at-aa.md)

**Personas:**

* **marketer:** Can identify the winning experience of an Auto-Allocate A/B activity by reading the "No Winner Yet" and "Winner: Experience X" badges, which also appear in the information pop-up of an activity in the Activities list. Can read the Control experience, Lift, Confidence Interval, Winner and Confidence number figures on the Reports tab, including the 95% bounds of Lift and the 95% Confidence Interval bars. The page states that the final decision to pick the winner should always be based on the results of the Adobe Target Sample Size Calculator. Where: "Understand lift and confidence reporting".

**Onboarding:**

* **Level:** Intermediate, Experienced
* **First minimal step:** Check the badge at the top of the activity page for "No Winner Yet" or "Winner: Experience X".
* **Success check:** The "Winner: Experience X" badge appears, and a green star badge shows to the left of the winning experience name.
* **Next:** To decide the winner and the activity duration: Sample Size Calculator (c-activities/t-test-ab/sample-size-determination.md); For limitations and notes about Auto-Allocate activities that use Analytics as the reporting source (A4T): Auto-Allocate (c-integrating-target-with-mac/a4t/a4t-at-aa.md)

+++

<!-- ai-section-version: 1 | source-hash: 5f9a5e53 -->
