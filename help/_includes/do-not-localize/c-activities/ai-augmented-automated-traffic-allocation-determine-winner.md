---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** Explains how to identify the winning experience of an Auto-Allocate A/B activity in Adobe Target, which statistical guarantees Auto-Allocate provides, and how to read the lift and confidence figures in the report.

**Intents:**

* Identify the winning experience of an Auto-Allocate activity.
* Understand the statistical guarantees of Auto-Allocate.
* Understand how Confidence in an Auto-Allocate activity differs from the confidence of normal A/B tests.
* Read the lift, Confidence Interval, winner and Confidence figures on the Reports tab of an Auto-Allocate activity.
* Understand why all Confidence values can show 0%.

**Glossary:**

* **Auto-Allocate** *(product-specific)*: feature whose activities are designed to find the best experience among all options, not only to make pairwise comparisons with the control.
* **"No Winner Yet" badge**: badge displayed at the top of the activity page until the activity reaches the minimum number of conversions with sufficient confidence.
* **"Winner: Experience *X*" badge**: badge displayed at the top of the activity page when a clear winner is declared. The winner badge also appears in the information pop-up of an activity in the Activities list.
* **Effective false-positive rate**: at the end of an A/B activity, Auto-Allocate guarantees that the determined winner has an effective false-positive rate of 5%, which means that only 5% of the time the determined winner is not actually the best experience among all the experiences in the activity.
* **Control experience**: the first experience (named Experience A by default), always defined as the "Control" experience on the Reports tab. It is not treated as a true statistical control in the modeling used to determine the performance of experiences, but it is treated as a reference or baseline for some figures in the report.
* **Lift**: value, with its 95% bounds, calculated for each experience with reference to the defined "Control" experience. The "Control" experience cannot have lift relative to itself, so the report shows a blank "---" value for this experience.
* **Confidence Interval**: bars that represent the 95% confidence interval around the mean estimate of the conversion rate of an experience, color-coded with respect to the defined "Control" experience: the bar of the "Control" experience is always gray, the portions of confidence intervals below the confidence interval of the "Control" experience are red, and the portions above it are green.
* **Winner**: a winner is found when the 95% Confidence Interval of the leading experience does not overlap with any other experience. The winning experience is designated with a green star badge to the left of the experience name and in the "Winner" banner. When no star is visible, the banner reads "No Winner Yet".
* **Confidence** (Auto-Allocate): probability of an experience being the winner within a 1% margin of error. The algorithm uses a minimum detectable effect of 1% between the best and the second-best conversion rates, and it uses the Bernstein Inequality to compute this probability.
* **Confidence number**: figure reported next to the currently leading or winning experience. With two experiences in the Auto-Allocate activity, it represents the confidence level that the experience is performing better than the other experience. With more than two experiences, it represents the confidence level that the experience is performing better than the defined "Control" experience. If the "Control" experience is winning, no "Confidence" figure is reported.

**Guardrails:**

* Target might display a winner earlier than warranted based on a minimum number of conversions, because Target does not consider the base conversion rates of a site and other important aspects that are fed into the Adobe Target Sample Size Calculator to determine the duration of the activity.
* In Auto-Allocate tests, if an experience performs worse than the defined control, a negative lift value is not reported; "---" is displayed instead.
* The "No Winner Yet" and "Winner" badges do not appear in the A4T panel in Analysis Workspace or when the same report is viewed in Target for an Auto-Allocate activity that uses Analytics as the reporting source (A4T). If a Target report for an A4T Auto-Allocate activity shows a winner "star" badge, ignore it.
* For an A/A test (with identical experiences), the expected behavior is to run indefinitely, so the winner badge should never appear. Target concludes an A/A test less than 5% of the time.

**Terminology:**

* Canonical name: Auto-Allocate
* Acronym: AT (Adobe Target)
* Acronym: A4T (Analytics as the reporting source)
* Variants: "Target" = "Adobe Target"
* Do not confuse: "Confidence" in an Auto-Allocate activity (probability of an experience being the winner within a 1% margin of error) ≠ confidence in normal A/B tests (based on p-values, which loosely compute the probability that a given experience is different from the control).

**FAQ:**

* **How is the winning experience of an Auto-Allocate activity found?** A winner is found when the 95% Confidence Interval of the leading experience does not overlap with any other experience.
* **Does Target use p-value-based confidence for Auto-Allocate?** No. The Confidence column in an Auto-Allocate activity displays the probability of an experience being the winner within a 1% margin of error.
* **What statistical guarantee does Auto-Allocate provide?** At the end of an A/B activity, Auto-Allocate guarantees that the determined winner has an effective false-positive rate of 5%.
* **It has been a few days into the activity. Why are all confidence values still showing 0%?** Manual A/B tests and Auto-Allocate use different statistics to display Confidence values. Auto-Allocate shows the probability of a given experience being a true winner across all experiences in the activity, so only a winning experience (which is most likely to be the winner) has a non-zero confidence value, and all others display 0%. Typically, confidence starts showing after each experience has amassed at least 50% of the required samples per experience, which can be estimated with the Adobe Target Sample Size Calculator. If the report shows 0% across the board, it is likely too early in the activity.
* **Are the "No Winner," "Winner," and "star" badges available for Auto-Allocate activities that use Analytics as the reporting source (A4T)?** The "No Winner Yet" and "Winner" badges appear in the activity information pop-up in the Activities list. They do not appear in the A4T panel in Analysis Workspace or when the same report is viewed in Target.

**Best practices:**

* The final decision to pick the winner should always be based on the results of the Adobe Target Sample Size Calculator.

**Related pages:**

* General information about declaring a winner: Ten common A/B testing pitfalls and how to avoid them (c-activities/t-test-ab/common-ab-testing-pitfalls.md)
* For information about an A/A test (with identical experiences): A/A test (c-activities/t-test-ab/aa-testing.md)
* Final decision to pick the winner and the duration of the activity: Sample Size Calculator (c-activities/t-test-ab/sample-size-determination.md)
* Limitations and notes for A4T Auto-Allocate activities: Auto-Allocate (c-integrating-target-with-mac/a4t/a4t-at-aa.md)

**Personas:**

* **marketer:** Can read the Control experience, Lift, Confidence Interval, Winner and Confidence number figures on the Reports tab of an Auto-Allocate activity. The page states that a winner is found when the 95% Confidence Interval of the leading experience does not overlap with any other experience. Where: "Understand lift and confidence reporting".

**Onboarding:**

* **Level:** Intermediate, Experienced
* **First minimal step:** Check the badge at the top of the Auto-Allocate activity page to see whether it indicates No Winner Yet or Winner: Experience X.
* **Success check:** When a clear winner is declared, Target displays the Winner: Experience X badge.
* **Next:** The final decision to pick the winner should always be based on the Sample Size Calculator results: Sample Size Calculator (c-activities/t-test-ab/sample-size-determination.md); Check limitations for Auto-Allocate activities that use Analytics as reporting source: Auto-Allocate (c-integrating-target-with-mac/a4t/a4t-at-aa.md)

+++

<!-- ai-section-version: 1 | source-hash: 73ae407b -->
