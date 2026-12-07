---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** This page explains how to use Customer Journey Analytics as the reporting source for Target activities, covering the requirements, the supported activity types, the connection and data view setup, and the activity reports in the Experimentation panel.

**Intents:**

* Check the requirements that must be met before Customer Journey Analytics is used as the reporting source for Target activities.
* Find out which activity types support Customer Journey Analytics as the reporting source and which of them support a data view.
* Create a Target activity that uses Customer Journey Analytics as the reporting source.
* Set up a Customer Journey Analytics connection and data views so Target data can be analyzed.
* View activity reports with the Experimentation panel in Customer Journey Analytics.

**Glossary:**

* **Reporting source** *(product-specific)*: the solution from which a Target activity reports. It is selected on the Goals & Settings page of the activity and can also be set for all activities at the account level (Administration > Reporting > Reporting Experience Cloud Solution).
* **Sandbox:** the Adobe Experience Platform sandbox that matches the data used for Customer Journey Analytics reporting.
* **Data view:** a Customer Journey Analytics element that functions like an Analytics report suite for Customer Journey Analytics reporting.
* **Use a Customer Journey Analytics metric** *(product-specific)*: a goal metric option that uses a Customer Journey Analytics metric or calculated metric from the selected data view as the optimization criterion.
* **Adobe Target Classification Events:** the lookup dataset added to the Customer Journey Analytics connection, in addition to the event dataset.
* **Persistence:** a setting configured for the Activity Name and Activity ID dimensions so that Customer Journey Analytics attributes metrics to the correct Target experience across the visitor journey.
* **Context labels:** labels set on Target dimensions so they can be used in the Experimentation panel ("Experimentation Experiment" for Activity Name and "Experimentation Variant" for Experience Name).
* **Experimentation panel:** the Customer Journey Analytics panel in which the activity is selected from the Experiment drop-down menu and the success metric is chosen; lift and confidence are calculated from the selected Customer Journey Analytics metric.

**Guardrails:**

* Use one reporting source or the other. Data for a single activity cannot be collected to multiple reporting sources.
* The reporting source cannot be changed after a Target activity goes live.
* Any existing Target activities continue to use Target data collection and are not affected by enabling this integration.
* The data view and the Customer Journey Analytics metric are required for Auto-Allocate activities. They are optional for A/B activities with manual traffic split. When a metric is chosen, a data view must also be selected.
* During configuration, only the sandboxes and data views to which the user has access are shown.
* When an Adobe Analytics source connection is used, reports are available in both Adobe Analytics and Customer Journey Analytics, but the results are not likely to match because the algorithms differ between the two solutions.
* The View in Customer Journey Analytics link on the Reports tab currently redirects to the Customer Journey Analytics home landing page.

**Prerequisites and permissions:**

* Access: both the user and the company must have access to Customer Journey Analytics and to Target.
* Target role: the Approver or Editor role in Target is required to create Target activities with Customer Journey Analytics reporting.
* Adobe Experience Platform role: the user must be part of a role in Adobe Experience Platform to set up a Target activity with Customer Journey Analytics as the reporting source.

**Applicability:**

* Applies: A/B activity with manual traffic split (data view supported), A/B activity with Auto-Allocate (data view supported).
* Applies: Experience Targeting (XT), Multivariate test (MVT) and Recommendations activity (data view not supported). The data view and metric selection options are not available for them.
* Does not apply: A/B activity with Auto-Target and Automated Personalization (AP) activity. These activities do not yet support Customer Journey Analytics as the reporting source.
* The supported activity types apply when the Adobe Experience Platform Web SDK or the at.js JavaScript library is used.

**Terminology:**

* Canonical name: Customer Journey Analytics (Adobe Customer Journey Analytics).
* Acronyms: A4T (Adobe Analytics for Target), XT (Experience Targeting), MVT (Multivariate test), AP (Automated Personalization).
* Do not confuse: "Customer Journey Analytics as the reporting source for Target" ≠ "Adobe Analytics for Target (A4T)". The implementation and supported activity types are different, and this integration does not include a prebuilt report like A4T.

**FAQ:**

* Can an activity report to Customer Journey Analytics and to another reporting source? No. Data for a single activity cannot be collected to multiple reporting sources.
* Can the reporting source be changed after the activity is live? No. The reporting source cannot be changed after a Target activity goes live.
* Are Auto-Target and Automated Personalization activities supported? No. They do not yet support Customer Journey Analytics as the reporting source.
* Is a data view required? It is required for Auto-Allocate activities and optional for A/B activities with manual traffic split.
* Are existing Target activities affected when the integration is enabled? No. They continue to use Target data collection.
* Is there a prebuilt report like A4T? No. Activity reports must be built in Customer Journey Analytics.

**Troubleshooting:**

* The sandbox is missing from the drop-down list: the list shows only the sandboxes to which the user has access. Verify the access to the sandbox, and contact Customer Care if the issue continues.
* The activity does not appear in the Experiment drop-down list: verify that the correct data view is selected and that the Target dimensions include the required context labels.
* The Experimentation panel shows 0 for the success metric, Conversion, Lift and Confidence columns: the success metric might not occur in the same event as the Target activity. Review whether persistence is enabled for the Target dimensions and whether it is appropriate for the use case.

**Examples:**

* Without persistence configured, Customer Journey Analytics links only metrics that occur on the same event as the Target experience. If a visitor sees a Target experience on the homepage, the revenue metric of that visitor from a purchase on a later page is not attributed to the Target activity.

**Best practices:**

* The preferred implementation method is to have Adobe Experience Platform and Target implemented through the Adobe Experience Platform Web SDK (stated as a preference, not a requirement).

**Related pages:**

* To compare with the other integration: Adobe Analytics for Target (c-integrating-target-with-mac/a4t/a4t.md)
* For Target Standard account roles: Target Standard (c-intro/intro.md)
* For Target Standard account roles and permissions: Specify roles and permissions (administrating-target/c-user-management/c-user-management/user-management.md)
* For Target Premium account roles and permissions: Roles and permissions (administrating-target/c-user-management/property-channel/property-channel.md)
* For an A/B activity with manual traffic split: A/B activity with manual traffic split (c-activities/t-test-ab/test-ab.md)
* For an A/B activity with Auto-Allocate: A/B activity with Auto-Allocate (c-activities/automated-traffic-allocation/automated-traffic-allocation.md)
* For an A/B activity with Auto-Target: A/B activity with Auto-Target (c-activities/auto-target/auto-target-to-optimize.md)
* For an Experience Targeting activity: Experience Targeting (XT) (c-activities/t-experience-target/experience-target.md)
* For a Multivariate test: Multivariate test (MVT) (c-activities/c-multivariate-testing/multivariate-testing.md)
* For an Automated Personalization activity: Automated Personalization (AP) activity (c-activities/t-automated-personalization/automated-personalization.md)
* For a Recommendations activity: Recommendations activity (c-recommendations/recommendations.md)
* For changing the reporting at the activity or organization level: Reporting Cloud Solution (administrating-target/reporting.md)
* For choosing the Conversion goal metric: Success metrics (c-activities/r-success-metrics/success-metrics.md)

**Personas:**

* **marketer:** Can create a Target activity that uses Customer Journey Analytics as the reporting source. Can select the reporting source on the Goals & Settings page, then the sandbox, a Data view and a goal metric (Conversion or Use a Customer Journey Analytics metric). Can build an Experimentation panel, select the activity from the Experiment drop-down menu and select Build. The page states that the reporting source cannot be changed after a Target activity goes live. Where: "Supported activity types".
* **admin:** Can check the requirements, which are access to Customer Journey Analytics and Target for both the user and the company, the Approver or Editor role in Target, and a role in Adobe Experience Platform. Can set up the connection with the Adobe Target Classification Events lookup dataset and set up data views with the Experience Name, Experience ID, Activity Name and Activity ID dimensions, persistence and context labels. Where: "Set up data views".

**Onboarding:**

* **Level:** Intermediate, Experienced
* **First minimal step:** From the Activities list in Target, select Create Activity, select a supported activity type, and on the Goals & Settings page select Customer Journey Analytics as the reporting source.
* **Success check:** After the activity is live and the connection and data view setup is complete, reporting data is available in Customer Journey Analytics. The Experimentation panel returns data and visualizations about how the experiments are performing.

+++

<!-- ai-section-version: 1 | source-hash: b6aac236 -->
