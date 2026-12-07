---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** Explains how Adobe Target flags extreme order values in reports and how to turn on the Exclude Extreme Values toggle in the report settings of an activity so that a few unusual orders do not affect the results.

**Intents:**

* Understand why excluding extreme values prevents a few unusual orders from affecting the results of an activity in Adobe Target reports.
* Understand how Target flags extreme values automatically.
* Decide when to use the filter, in particular with RPV.
* Find where an extreme order is marked in the Order Details report and in the CSV download for daily results.
* Switch between displaying and excluding the flagged values in reports by setting the Exclude Extreme Values toggle to On or Off.

**Glossary:**

* **Extreme value** *(product-specific)*: an order value that is more than 3 standard deviations above or below the average order value. The calculation uses the last month of data, up to the time at which it is made.
* **Unusual order:** an order that can affect the results of an activity in Adobe Target reports. The page gives the example of a coach who buys uniforms for an entire team, as opposed to individual shoppers who buy individual uniforms.
* **Flagged order** *(product-specific)*: an order whose value Target flagged as extreme. Its order value is replaced with the average order value of the experience for the last month, excluding the extremes.
* **Exclude Extreme Values** *(product-specific)*: the flag and toggle that you set to On or Off in the Settings dialog box, which you open from the Report Settings icon of the Reports tab.
* **Order Details report** *(product-specific)*: the report in which a flagged order is marked as extreme.

**Guardrails:**

* The Exclude Extreme Values flag is available only for activities with the Revenue and Engagement metric types.
* The extreme values of an activity are excluded once the activity has run for one hour or has received 15 orders, whichever comes first.

**Terminology:**

* Canonical name: Exclude Extreme Values (toggle in the Settings dialog box) — variants: "extreme values", "extreme order filter", "the filter".
* Canonical name: Adobe Target — Acronym: AT — variants: "Target".
* Do not confuse: "displaying" flagged values ≠ "excluding" flagged values. You can switch between the two in your reports.

**FAQ:**

* **Why exclude extreme values?** Excluding extreme values prevents a few unusual orders from affecting the results of an activity in Adobe Target reports.
* **Which activities can use the Exclude Extreme Values flag?** The flag is available only for activities with the Revenue and Engagement metric types.
* **When does Target start excluding extreme values?** The extreme values of an activity are excluded once the activity has run for one hour or has received 15 orders, whichever comes first.
* **What makes a value extreme?** A value is extreme when it is more than 3 standard deviations above or below the average order value, using the last month of data up to the time at which the calculation is made.
* **What happens to the value of a flagged order?** It is replaced with the average order value of the experience for the last month, excluding the extremes. The order is also marked as extreme in the Order Details report and in the CSV download for daily results.
* **When is the filter particularly useful?** The filter is particularly useful with RPV. If you use RPV and the orders do not appear to be normally distributed, applying the extreme order filter can produce more normal results.

**Personas:**

* **marketer:** Can turn the Exclude Extreme Values toggle On or Off in the Settings dialog box. The dialog box opens from the Report Settings icon of the Reports tab. Excluding extreme values prevents a few unusual orders from affecting the results of an activity. The page states that the flag is available only for activities with the Revenue and Engagement metric types. Where: "Exclude extreme values from your reports".

**Onboarding:**

* **Level:** Intermediate
* **First minimal step:** Open an activity with the Revenue or Engagement metric type, select the Reports tab, then select the Report Settings icon to open the Settings dialog box.
* **Success check:** A flagged order is marked as extreme in the Order Details report and in the CSV download for daily results.

+++

<!-- ai-section-version: 1 | source-hash: a6a2f92b -->
