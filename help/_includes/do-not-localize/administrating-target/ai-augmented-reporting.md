---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** The page describes the account-wide reporting settings of Adobe Target: the reporting solution, the time zone and currency for reporting, the IP addresses to exclude, the estimated lift in revenue, and the fine-grained priorities.

**Intents:**

* Open the Reporting configuration page by selecting Administration > Reporting.
* Select Target, Adobe Analytics, or Adobe Customer Journey Analytics as the reporting source for activities.
* Specify the time zone and the currency to use for reporting.
* Add IP addresses to exclude from Target reporting data, for example internal company addresses.
* Enable or disable the estimated lift in revenue.
* Enable fine-grained priorities.

**Glossary:**

* **Reporting solution** *(product-specific)*: The setting that determines what data is used for results and reports. The reporting source can be Target, Adobe Analytics, or Adobe Customer Journey Analytics, and it can also be selected per activity in the three-part guided workflow while creating the activity.
* **Select per activity** *(product-specific)*: The account-level setting to change to when an activity must use a different reporting source than the account-level setting.
* **Show estimated lift in revenue** *(product-specific)*: A setting that lets the estimated lift in revenue be shown when a monetary value is entered for the goal. Target can estimate the revenue lift that would be attained if all users view the winning experience.
* **Enable fine-grained priorities** *(product-specific)*: A setting that allows numerical priority entries instead of the legacy Low, Medium, or High settings. The UI and options for Priority vary depending on the setting.
* **Priority** *(product-specific)*: The value used if multiple activities are assigned to the same location with the same audience. If two or more activities are assigned to the location, the activity with the highest priority displays.
* **Analytics for Target (A4T)** *(product-specific)*: Adobe Analytics as the reporting source for Adobe Target (A4T).

**Guardrails:**

* The reporting settings apply to the entire Target account.
* Fine-grained priorities allow numerical priority entries from 0 to 999.
* The estimated lift feature is disabled by default.
* The account-level setting determines which activities can be created and activated:
  * Adobe Target: activities that use Target reporting.
  * Adobe Analytics: activities that use Analytics (A4T) reporting.
  * Adobe Customer Journey Analytics: activities that use Customer Journey Analytics reporting.
  * Select per activity: any activity that is supported by the reporting source selected for it.

**Prerequisites and permissions:**

* Only Experience Cloud Admin users can enable or disable the estimated lift in revenue feature.

**Applicability:**

* The time zone, currency, and IP addresses to exclude settings apply to activities that use Target reporting.
* The time zone, currency, and IP addresses to exclude settings do not apply to activities that use Analytics for Target (A4T) or Customer Journey Analytics as the reporting source.
* Automated Personalization (AP): creation and activation are allowed irrespective of the reporting source selected. AP activities are not supported when Analytics (A4T) or Customer Journey Analytics is chosen for an activity. Even when either of them is specified as the reporting source, Target is used as the reporting source for AP activities.
* Auto-Target: creation and activation are allowed irrespective of the reporting source selected at the account level. Auto-Target activities are not supported when Customer Journey Analytics is chosen as the reporting source for an activity. When Customer Journey Analytics is specified as the reporting source for Auto-Target activities, Target or Analytics can be used as the reporting source.
* Auto-Allocate: these activities can use Customer Journey Analytics as the reporting source.

**Terminology:**

* Canonical name: Adobe Target — Acronym: AT — variants: Target.
* Acronym: A4T — Analytics for Target, also written "Adobe Analytics as the reporting source for Adobe Target (A4T)".
* Acronym: AP — Automated Personalization.
* Do not confuse: the legacy priority settings of Low, Medium, or High ≠ fine-grained priorities (numerical entries).

**FAQ:**

* **Where do I find the reporting settings?** Select Administration > Reporting to open the Reporting configuration page.
* **Which reporting sources can I use?** Target, Adobe Analytics, or Adobe Customer Journey Analytics. The reporting source can also be selected per activity in the three-part guided workflow while creating the activity.
* **How do I use an activity with a different reporting source than the account-level setting?** Change the setting to Select per activity.
* **Does the time zone setting apply to every activity?** No. It applies to activities that use Target reporting, not to activities that use A4T or Customer Journey Analytics as the reporting source.
* **Does disabling the estimated lift in revenue delete data?** No. Disabling the feature does not result in a loss of data, including the data used for the estimates, because the estimates are based on data that is collected whether or not the feature is enabled. When estimated lift is disabled, the corresponding fields do not appear in the interface.
* **How do I enter several IP addresses to exclude?** Enter each IP address on a new line.

**Related pages:**

* For more information on the estimated lift in revenue: Estimate lift in revenue (administrating-target/r-target-account-preferences/estimating-lift-in-revenue.md)
* For Adobe Analytics as the reporting source for Adobe Target (A4T): Analytics for Target (A4T) (c-integrating-target-with-mac/a4t/a4t.md)
* For Customer Journey Analytics as the reporting source: Adobe Customer Journey Analytics as the reporting source (c-integrating-target-with-mac/cja/target-reporting-in-cja.md)

**Personas:**

* **admin:** Can select Target, Adobe Analytics, or Adobe Customer Journey Analytics as the reporting source, set the time zone and currency for reporting, and enter IP addresses to exclude, one per line. Can enable fine-grained priorities from 0 to 999. Only Experience Cloud Admin users can enable or disable the estimated lift in revenue, which is disabled by default. The page states that the time zone, currency, and IP exclusion settings do not apply to activities that use A4T or Customer Journey Analytics as the reporting source. Where: "Guardrails".

**Onboarding:**

* **Level:** Intermediate
* **First minimal step:** Select Administration > Reporting to open the Reporting configuration page.
* **Success check:** When estimated lift is disabled, the corresponding fields do not appear in the interface. When fine-grained priorities are enabled, the Priority options accept numerical entries from 0 to 999 instead of Low, Medium, or High.
* **Next:** For more information on the estimated lift in revenue: Estimate lift in revenue (administrating-target/r-target-account-preferences/estimating-lift-in-revenue.md); For Adobe Customer Journey Analytics as the reporting source: Adobe Customer Journey Analytics as the reporting source (c-integrating-target-with-mac/cja/target-reporting-in-cja.md)

+++

<!-- ai-section-version: 1 | source-hash: 989c5294 -->
