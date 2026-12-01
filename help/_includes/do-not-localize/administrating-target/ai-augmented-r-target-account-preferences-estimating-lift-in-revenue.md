---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** Adobe Target can estimate the revenue lift you would attain if all users view the winning experience, calculated from the Revenue Per Visit (RPV) of the Primary Goal metric and the total number of visitors in the activity.

**Intents:**

* Estimate the revenue lift if all users view the winning experience.
* Enable or disable the estimated lift feature in the account preferences.
* Calculate the estimated lift with the formula and interpret the result.
* Understand when the estimated lift in revenue field is shown as "---".
* Set the Estimated Value field when setting up the goals of an activity.

**Glossary:**

* **Estimated lift** *(product-specific)*: the lift you might achieve if every visitor sees the winning experience, if the trends continue as they have during the test.
* **Revenue Per Visit (RPV)** *(product-specific)*: the value obtained from the Primary Goal metric on which the estimated lift in revenue is based.
* **Estimated Value field** *(product-specific)*: the field that provides a value for your goal when you set up the goals of an activity, which enables Target to calculate the estimated lift in revenue. It is optional, its data type is currency, and it is progressively shown after the user indicates the action taken to satisfy the goal.

**Guardrails:**

* The estimated lift is only an estimate; its accuracy depends on a number of factors, including projected figures if current trends continue.
* The values are estimates based on past performance and should not be used for financial guidance. Future results may vary.
* Incremental revenue for any non-revenue metric cannot be calculated without the Estimated Value field.

**Prerequisites and permissions:**

* The estimated lift feature is turned off by default and can be enabled in your account preferences.
* Only Experience Cloud Admin users can enable or disable the feature.

**Applicability:**

* Does not apply: Experience Targeting (XT) activities, for which estimated lift is not available at this time.

**Terminology:**

* Canonical name: Estimated lift in revenue
* Variants: estimated lift
* Acronym: RPV (Revenue Per Visit)
* Acronym: XT (Experience Targeting)

**FAQ:**

* Where does the estimated revenue appear? The estimated revenue if 100% of visitors view the winning experience appears at the top of your Target reports.
* How is the estimated lift calculated? It is calculated with the formula (winning experience RPV - control experience RPV) * total number of visitors in the activity.
* What happens to the data when the estimated lift feature is disabled? Disabling the feature does not result in a loss of data, including the data used for your estimates, because the estimates are based on data that is collected whether or not the feature is enabled.
* What happens to the corresponding fields when estimated lift is disabled? The corresponding fields do not appear in the interface.
* Is the Estimated Value field required? No, the field is optional.

**Troubleshooting:**

* The estimated lift in revenue field is shown as "---": this happens if there have not been enough visitors to calculate a reasonable estimate, if the estimated value of the metric has not been provided on the metric setup page, or if the best performing experience is the control.

**Examples:**

* If your winning experience shows a lift of $0.59 and your control experience shows a lift of $0.15, the estimate calculates a lift of $0.44 per visitor. With 75,000 visitors, the resulting lift in revenue would be $33,000 if all visitors see the winning experience and current trends continue.
* If your winning experience shows a lift of $0.17 over the control experience and you have had 192,000 visitors during the life of the test, you could expect a revenue lift of $32,640 if current trends continue.
* The resulting number is rounded to one decimal place, maximum, if the condensed form has only a single digit before the decimal; for example: $1.6M, $60K, $900, $8.5K, $205K.

**Personas:**

* **admin:** Can enable or disable the estimated lift feature in the account preferences, where it is turned off by default. If it is disabled, the corresponding fields do not appear in the interface, and no data is lost. The page states that only Experience Cloud Admin users can enable or disable this feature. Where: "Estimate lift in revenue".

**Onboarding:**

* **Level:** Intermediate
* **First minimal step:** Enable the estimated lift feature in your account preferences, as an Experience Cloud Admin user.

+++

<!-- ai-section-version: 1 | source-hash: f3a67226 -->
