---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** Explains how to exclude extreme values from affecting reports in Adobe Target so a few unusual orders do not affect activity results.

**Intents:**

* Exclude extreme values from affecting reports in Adobe Target.
* Understand when a value is considered extreme.
* Understand when an activity has its extreme values excluded.
* Understand what happens to the order value when a value is marked extreme.
* Turn the Exclude Extreme Values toggle on or off in the Report Settings of an activity.

**Glossary:**

* **Extreme value** *(product-specific)*: a value that is more than +/- 3 standard deviations from the average order value, using the last month of data (up to the point in time in which the calculation was made).
* **Exclude Extreme Values** *(product-specific)*: the flag, set with a toggle in the Settings dialog box of the Reports tab, that lets you toggle between seeing and excluding the extreme values from your reports.

**Applicability:**

* The Exclude Extreme Values flag applies to activities with Revenue and Engagement metric types only.

**Terminology:**

* Canonical name: Exclude extreme values
* Variants: extreme value filter, extreme order filter

**FAQ:**

* **When does an activity have its extreme values excluded?** An activity will have its extreme values excluded after the activity has run for an hour or after 15 orders, whichever comes first.
* **How are extreme values flagged?** Extreme values are automatically flagged: a value is considered extreme if it is more than +/- 3 standard deviations from the average order value, using the last month of data (up to the point in time in which the calculation was made). You can toggle between seeing and excluding the extreme values from your reports.
* **What happens to the order value when a value is marked extreme?** Its order value is replaced with the average order value of the experience for the last month, excluding the extremes.
* **Where is an extreme order marked?** An order whose value is marked extreme is also marked as extreme in the Order Details report and in the CSV download for daily results.
* **Which activities does the Exclude Extreme Values flag apply to?** It applies to activities with Revenue and Engagement metric types only.

**Examples:**

* An example of an unusual order is a coach buying uniforms for an entire team instead of individual shoppers buying individual uniforms.
* The extreme value filter is often useful when using RPV, which combines conversion rate and average order value and often exposes the volatility of those metrics. If you use RPV and determine that orders do not appear to be distributed normally, you might see more normal results if you apply the extreme order filter.

**Personas:**

* **marketer:** Can toggle between seeing and excluding extreme values in the reports of an activity, by sliding the Exclude Extreme Values toggle on or off in the Settings dialog box of the Reports tab and selecting Save. The page states that the Exclude Extreme Values flag applies to activities with Revenue and Engagement metric types only. Where: "Exclude extreme values".

**Onboarding:**

* **Level:** Intermediate
* **First minimal step:** Open an activity that includes Revenue or Engagement metric types, then select the Reports tab.

+++

<!-- ai-section-version: 1 | source-hash: 5bb49cc8 -->
