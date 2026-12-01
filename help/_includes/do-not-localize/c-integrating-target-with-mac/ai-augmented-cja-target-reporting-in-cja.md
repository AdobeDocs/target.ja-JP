---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** Explains how to use Adobe Customer Journey Analytics (CJA) as the reporting source for Target activities: the considerations, the supported activity types, the activity setup, the CJA connection and data view setup, and the creation of activity reports in CJA.

**Intents:**

* Check the considerations and the supported activity types before using Customer Journey Analytics as the reporting source for Target.
* Create a Target activity that uses Customer Journey Analytics as the reporting source.
* Set up a Customer Journey Analytics connection for Target data.
* Set up data views for Target dimensions and for the Experimentation panel.
* View and build activity reports in the Experimentation panel in Customer Journey Analytics.

**Glossary:**

* **Reporting source:** The solution that collects the data for a Target activity. Customer Journey Analytics is selected as the reporting source on the Goals & Settings page of the activity. *(product-specific)*
* **Data view:** Functions like an Analytics report suite for Customer Journey Analytics reporting. *(product-specific)*
* **Use a Customer Journey Analytics metric:** A goal metric option that uses a Customer Journey Analytics metric or calculated metric from the selected data view as the optimization criterion. *(product-specific)*
* **Adobe Target Classification Events:** The lookup dataset that is added to the Customer Journey Analytics connection. *(product-specific)*
* **Persistence:** A setting configured for the Activity Name and Activity ID dimensions so that Customer Journey Analytics attributes metrics to the correct Target experience across the visitor journey.
* **Context labels:** Labels set on Target dimensions so that they can be used in the Experimentation panel.

**Guardrails:**

* Use one reporting source or the other. You cannot collect data for a single activity to multiple reporting sources.
* The reporting source cannot be changed after a Target activity goes live.

**Prerequisites and permissions:**

* You and your company must both have access to Customer Journey Analytics and to Target.
* To create Target activities with Customer Journey Analytics reporting, you must have either the "Approver" or "Editor" role in Target.
* You must be part of a role in Adobe Experience Platform to set up a Target activity with Customer Journey Analytics as the reporting source.
* To report on the activity, a Customer Journey Analytics connection and a data view must be set up, and the activity must be live.

**Applicability:**

* Supported activity types, when using the Adobe Experience Platform Web SDK or the at.js JavaScript library: A/B activity with manual traffic split (data view supported), A/B activity with Auto-Allocate (data view supported), Experience Targeting (XT) (data view not supported), Multivariate test (MVT) (data view not supported), Recommendations activity (data view not supported).
* Not supported: A/B activity with Auto-Target and Automated Personalization (AP) activity. Auto-Target and Automated Personalization activities do not yet support Customer Journey Analytics as the reporting source.
* The data view is required for Auto-Allocate activities and optional for A/B activities with manual traffic split. The Customer Journey Analytics metric is required for Auto-Allocate activities and optional for A/B activities with manual traffic split; if you choose a metric, you must also select a data view.
* Existing Target activities continue to use Target data collection and are not affected by enabling this integration.

**Terminology:**

* Canonical name: Target reporting in Adobe Customer Journey Analytics
* Acronym: CJA (Customer Journey Analytics)
* Acronym: A4T (Adobe Analytics for Target)
* Acronym: XT (Experience Targeting)
* Acronym: MVT (Multivariate test)
* Acronym: AP (Automated Personalization)
* Do not confuse: "Target reporting in Customer Journey Analytics" ≠ "Adobe Analytics for Target (A4T)". The implementation and supported activity types are different, and the Target and Customer Journey Analytics integration does not include a pre-built report like A4T, so activity reports must be built in Customer Journey Analytics.

**FAQ:**

* **What are the main benefits of using Customer Journey Analytics as the reporting source for Target?** Marketers can dynamically apply Customer Journey Analytics success metrics to Target activity reports at any time, can use Customer Journey Analytics features such as the Experimentation Panel, and can have a single source of reporting for Adobe Journey Optimizer and Target.
* **Can I apply Customer Journey Analytics success metrics to Target activity reports after the activity is running?** Yes. Marketers can dynamically apply Customer Journey Analytics success metrics to Target activity reports at any time. It is not required to specify everything before running the activity.
* **Which implementation method is preferred?** Having Adobe Experience Platform and Target implemented through the Adobe Experience Platform Web SDK.
* **What can I do if I do not have the Adobe Experience Platform Web SDK implemented?** You can also create an Adobe Analytics source connection to bring the data into Adobe Experience Platform. In that case, you must select an Analytics report suite alongside the Adobe Experience Platform sandbox that you use with Customer Journey Analytics.
* **Will Adobe Analytics and Customer Journey Analytics reports match if I use an Adobe Analytics source connection?** The results are not likely to match, because of different algorithms between the two solutions.
* **Can I set Customer Journey Analytics as the reporting source for all activities?** Yes. You can specify that Target uses reporting in Customer Journey Analytics for all activities created in your account (Administration > Reporting > Reporting Experience Cloud Solution). Depending on your settings, reporting can also be changed per activity or at an organization level.

**Troubleshooting:**

* One or more of the sandboxes you have access to is missing from the Adobe Experience Platform sandbox drop-down list in the activity: verify that you have access to the sandbox. Contact Customer Care if you continue to see issues.
* The activity does not appear in the Experiment drop-down list of the Experimentation panel: verify that the correct data view is selected and that the Target dimensions include the required context labels.
* The Experimentation panel shows 0 for the success metric, Conversion, Lift, and Confidence columns: the success metric might not occur in the same event as the Target activity. Review whether persistence is enabled for your Target dimensions and whether it is appropriate for your use case.

**Examples:**

* Lookup dataset configuration, used when setting up the Customer Journey Analytics connection: the Key field is "key" and the Matching key field is `_experience.decisioning.propositions.scopeDetails.correlationID`.
* Context labels, used to make Target dimensions available in the Experimentation panel: "Experimentation Experiment" for Activity Name and "Experimentation Variant" for Experience Name.

**Best practices:**

* The preferred implementation method for this integration is having Adobe Experience Platform and Target implemented through the Adobe Experience Platform Web SDK.

**Related pages:**

* Integration that is not the same as this one, to read before using this integration: Adobe Analytics for Target (c-integrating-target-with-mac/a4t/a4t.md)
* Roles and permissions for a Target Standard account: Specify roles and permissions (administrating-target/c-user-management/c-user-management/user-management.md)
* Roles and permissions for a Target Premium account: Roles and permissions (administrating-target/c-user-management/property-channel/property-channel.md)
* Reporting can be changed per activity or at an organization level: Reporting Cloud Solution (administrating-target/reporting.md)
* Goal metric Conversion: success metrics (c-activities/r-success-metrics/success-metrics.md)
* Supported activity type: A/B activity with manual traffic split (c-activities/t-test-ab/test-ab.md)
* Supported activity type: A/B activity with Auto-Allocate (c-activities/automated-traffic-allocation/automated-traffic-allocation.md)
* Activity type that is not supported: A/B activity with Auto-Target (c-activities/auto-target/auto-target-to-optimize.md)
* Supported activity type: Experience Targeting (XT) (c-activities/t-experience-target/experience-target.md)
* Supported activity type: Multivariate test (MVT) (c-activities/c-multivariate-testing/multivariate-testing.md)
* Activity type that is not supported: Automated Personalization (AP) activity (c-activities/t-automated-personalization/automated-personalization.md)
* Supported activity type: Recommendations activity (c-recommendations/recommendations.md)

**Personas:**

* **marketer:** Can set up A/B activities with manual traffic split or Auto-Allocate with a data view and a Customer Journey Analytics metric. The data view and the metric are required for Auto-Allocate activities and optional for A/B activities with manual traffic split. If you choose a metric, you must also select a data view. Where: "Applicability".
* **admin:** Can set up a data view that points to the connection, add Experience Name, Experience ID, Activity Name and Activity ID from the lookup dataset as dimensions, and configure persistence for the Activity Name and Activity ID dimensions. Can set the context labels "Experimentation Experiment" for Activity Name and "Experimentation Variant" for Experience Name. The page states that without persistence, Customer Journey Analytics links only metrics that occur on the same event as the Target experience. Where: "Set up data views".

**Onboarding:**

* **Level:** Intermediate, Experienced
* **First minimal step:** Select Customer Journey Analytics as the reporting source on the Goals & Settings page when you create a supported Target activity.

+++

<!-- ai-section-version: 1 | source-hash: e19a264f -->
