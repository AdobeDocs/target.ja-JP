---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** Describes the general settings on the Reporting configuration page that apply to the entire Target account: the reporting source, time zone, currency, IP addresses to exclude, estimated lift in revenue, and fine-grained priorities.

**Intents:**

* Open the Reporting configuration page (Administration > Reporting).
* Choose Target, Adobe Analytics, or Adobe Customer Journey Analytics as the reporting source, or select the reporting source per activity.
* Specify the time zone and the currency to use for reporting.
* Specify IP addresses to exclude from Target reporting data.
* Show the estimated lift in revenue in reporting.
* Enable fine-grained priorities.

**Glossary:**

* **Select per activity** *(product-specific)*: the reporting source option that lets the reporting source be chosen for each activity, as part of the three-part guided workflow while creating the activity.
* **Estimated lift in revenue**: the revenue lift Target can estimate you would attain if all users view the winning experience. It requires a monetary value entered for the goal and is disabled by default.
* **Fine-grained priorities** *(product-specific)*: numerical entries for priority ranging from 0-999. The alternative is the legacy settings of Low, Medium, or High.

**Guardrails:**

* If the reporting source is set to Target on this page, you are not allowed to create or activate an activity that uses Analytics or Customer Journey Analytics as the reporting source. You must change the reporting source to Select per activity.
* If the reporting source is set to Analytics on this page, you are not allowed to create or activate an activity that uses Target or Customer Journey Analytics as the reporting source. You must change the reporting source to Select per activity.
* If the reporting source is set to Customer Journey Analytics on this page, you are not allowed to create or activate an activity that uses Target or Analytics as the reporting source. You must change the reporting source to Select per activity.
* Automated Personalization (AP) activity creation and activation are allowed irrespective of the reporting source selected. Automated Personalization activities are not supported when you choose Adobe Analytics as the reporting source for Adobe Target (A4T). Even if you specify Analytics as your reporting source, Target is used as the reporting source for Automated Personalization activities.
* Automated Personalization and Auto-Target activity creation and activation are allowed irrespective of the reporting source selected at the account level. These activity types are not supported when you choose Adobe Customer Journey Analytics as the reporting source for an activity. Even if you specify Customer Journey Analytics as your reporting source at the account level, Target is used as the reporting source for Automated Personalization activities.
* Auto-Allocate activities can use Customer Journey Analytics as the reporting source.

**Prerequisites and permissions:**

* Only Experience Cloud Admin users can enable or disable the estimated lift in revenue feature.

**Applicability:**

* The time zone, currency, and IP addresses to exclude settings apply to activities that use Target reporting.
* The time zone, currency, and IP addresses to exclude settings do not apply to activities that use Analytics for Target (A4T) or Customer Journey Analytics as the reporting source.

**Terminology:**

* Canonical name: Adobe Target — variant: Target
* Canonical name: Adobe Analytics — variant: Analytics
* Acronym: A4T (Analytics for Target)
* Acronym: AP (Automated Personalization)

**FAQ:**

* **Where do I open the Reporting configuration page?** Click Administration > Reporting.
* **What happens if the reporting source is set to Target on this page?** You are not allowed to create or activate an activity that uses Analytics or Customer Journey Analytics as the reporting source, and you must change the reporting source to Select per activity.
* **Which reporting source is used for Automated Personalization activities when Analytics is specified as the reporting source?** Target is used as the reporting source for Automated Personalization activities.
* **Does disabling the estimated lift in revenue feature result in a loss of data?** No. Disabling the feature does not result in a loss of data, including the data used for your estimates. The estimates are based on data that is collected whether or not the feature is enabled. If estimated lift is disabled, the corresponding fields do not appear in the interface.
* **How do I enter the IP addresses to exclude from reporting?** Enter each IP address on a new line.
* **When is the priority used?** The priority is used if multiple activities are assigned to the same location with the same audience. If two or more activities are assigned to the location, the activity with the highest priority displays.

**Examples:**

* IP addresses to exclude from Target reporting data: excluding internal company addresses is a good way to ensure that your reporting data reflects customer interactions on your website.

**Related pages:**

* For a matrix of supported activities using Analytics as the reporting source (A4T): Supported activity types (c-integrating-target-with-mac/a4t/a4t.md)
* For a matrix of supported activities using Target reporting in Customer Journey Analytics: Supported activity types (c-integrating-target-with-mac/cja/target-reporting-in-cja.md)
* For creating an Auto-Allocate activity that uses Customer Journey Analytics as the reporting source: Create an activity that uses Customer Journey Analytics as the reporting source (c-integrating-target-with-mac/cja/target-reporting-in-cja.md)
* For detailed information on the estimated lift in revenue: Estimating Lift in Revenue (administrating-target/r-target-account-preferences/estimating-lift-in-revenue.md)

**Personas:**

* **admin:** Can select the reporting source for the account, either Target, Adobe Analytics or Adobe Customer Journey Analytics, or choose Select per activity so the source is chosen when each activity is created. The page states that if the source is set to one of the three here, you are not allowed to create or activate an activity that uses either of the other two, and you must change the reporting source to Select per activity. Where: "Reporting Cloud Solution".

**Onboarding:**

* **Level:** Intermediate
* **First minimal step:** Select Administration > Reporting to open the Reporting configuration page.

+++

<!-- ai-section-version: 1 | source-hash: c1e4f644 -->
