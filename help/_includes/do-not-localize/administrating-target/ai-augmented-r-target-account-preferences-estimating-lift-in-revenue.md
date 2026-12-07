---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** Adobe Target can estimate the revenue lift that would be attained if all visitors see the winning experience and the trends continue as they did during the test, and the page explains the formula, the Estimated Value field and when the estimate shows "---".

**Intents:**

* Understand what the estimated lift in revenue represents.
* Understand how the estimated lift in revenue is calculated from the Revenue Per Visit (RPV) of the Primary Goal metric.
* Identify who can enable or disable the estimated lift feature.
* Understand the role of the Estimated Value field when setting up the goals of an activity.
* Identify the circumstances in which the estimated lift in revenue field shows "---".

**Glossary:**

* **Estimated lift in revenue** *(product-specific)*: The revenue lift that would be attained if all visitors see the winning experience and the trends continue as they did during the test. It is based on the lift achieved by the winning experience and on the total number of visitors over the life of the activity.
* **Revenue Per Visit (RPV)**: The basis of the estimated lift in revenue, taken from the Primary Goal metric.
* **Primary Goal** *(product-specific)*: The metric whose RPV is used in the formula.
* **Estimated Value** *(product-specific)*: A field, shown when setting up the goals of an activity, that provides a monetary value for the goal. The data type is currency. It enables Target to calculate the estimated lift in revenue.
* **Formula**: `(<winning experience RPV> - <control experience RPV>) * <total number of visitors in the activity>`
* **Condensed and rounded result**: The result is condensed and rounded to a maximum of one decimal place when the condensed form has only one digit before the decimal (for example $1.6M, $60K, $900, $8.5K, $205K).

**Guardrails:**

* The estimated lift is only an estimate. Its accuracy depends on a number of factors, including projected figures if current trends continue.
* The values are based on past performance and should not be used for financial guidance. Future results may vary.
* The incremental revenue of any non-revenue metric cannot be calculated without an Estimated Value.

**Prerequisites and permissions:**

* Only Experience Cloud Admin users can enable or disable the estimated lift feature in the account preferences.

**Applicability:**

* Does not apply: Experience Targeting (XT) activities. Estimated lift is not available for them at this time.

**Terminology:**

* Canonical name: Adobe Target — Acronym: AT — variants: Target
* Canonical name: Estimated lift in revenue — variants: estimated lift, estimated lift feature
* Canonical name: Revenue Per Visit — Acronym: RPV
* Canonical name: Experience Targeting — Acronym: XT
* Do not confuse: "Estimated lift in revenue" (the result of the formula) ≠ "Estimated Value" (the field that provides a monetary value for the goal).

**FAQ:**

* **Is the estimated lift feature turned on by default?** No. It is turned off by default. Only Experience Cloud Admin users can enable or disable it in the account preferences.
* **What happens to the data when the feature is disabled?** The corresponding fields do not appear in the interface. Disabling it does not result in a loss of data, including the data used for the estimates, because that data is collected whether or not the feature is enabled.
* **How is the estimated lift in revenue calculated?** It is based on the RPV of the Primary Goal metric, using this formula: `(<winning experience RPV> - <control experience RPV>) * <total number of visitors in the activity>`.
* **Is the Estimated Value field required?** No, the field is optional, but the incremental revenue of any non-revenue metric cannot be calculated without it.
* **Is the estimated lift available for Experience Targeting (XT) activities?** No. It is not available at this time.
* **Where does the estimated revenue appear?** The estimated revenue if 100% of visitors view the winning experience appears at the top of the Target reports.

**Troubleshooting:**

* The estimated lift in revenue field shows "---": there have not been enough visitors to calculate a reasonable estimate, no estimated value has been provided for the metric on the metric setup page, or the best performing experience is the control.

**Examples:**

* The winning experience shows a lift of $0.59 and the control experience shows a lift of $0.15, a difference of $0.44 per visitor. With 75,000 visitors, the lift in revenue is $33,000 if all visitors see the winning experience and current trends continue.
* The winning experience shows a lift of $0.17 over the control experience, and the test has had 192,000 visitors. The expected revenue lift is $32,640 if current trends continue.

**Related pages:**

* Enabling or disabling the estimated lift feature in the account preferences: Configure reporting (administrating-target/reporting.md)

**Personas:**

* **admin:** Can enable or disable the estimated lift feature in the account preferences, where it is turned off by default, as an Experience Cloud Admin user. The page states that disabling it does not result in a loss of data, including the data used for the estimates, because that data is collected whether or not the feature is enabled. Where: "Estimate lift in revenue".

**Onboarding:**

* **Level:** Intermediate
* **First minimal step:** Enable the estimated lift feature in the account preferences as an Experience Cloud Admin user.
* **Success check:** The estimated revenue if 100% of visitors view the winning experience appears at the top of the Target reports.

+++

<!-- ai-section-version: 1 | source-hash: c01f5e83 -->
