---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** Analytics for Target (A4T) is a cross-solution integration that lets Target activities rely on Analytics conversion metrics and audience segments and lets the results be examined in Analytics reports.

**Intents:**

* Understand what Analytics for Target (A4T) is and what it brings to activity reporting.
* Identify the three primary benefits of using Analytics data in Target.
* Review the considerations before using A4T as the reporting source of an activity.
* Check which activity types support A4T.
* Find where A4T reports are displayed in Target and how to open them in Analytics.

**Glossary:**

* **Analytics for Target (A4T)** *(product-specific)*: A cross-solution integration that allows Target activities to rely on Analytics conversion metrics and audience segments, and allows the results to be examined in Analytics reports.
* **Reporting source** *(product-specific)*: The source of the data used to report on an activity. It is set for each activity.
* **Report suite** *(product-specific)*: The suite selected when the activity was set up. All metrics, segments and values in the reports come from it.
* **Entrants**: The current name of the Target **Visitors** metric.
* **Reporting Source drop-down list**: A list at the top of the **Activities** page that displays only the activities that use A4T.
* **Table View and Graph View**: The two views of an A4T report. An icon at the upper right of the report toggles between them.

**Guardrails:**

* Each activity uses a single reporting source. Data cannot be collected for the same activity from both sources.
* An activity can use only one mbox-based metric with A4T.
* The calculated metrics for **Lift & Confidence** are not supported. All other Analytics metrics, including custom and calculated metrics, are available in Target and in the **Target Activities** report in Analytics.
* For the Multivariate test (MVT) activity type, the **Element Contribution** report requires an mbox-based goal metric. It does not currently support Analytics metrics.
* When Analytics is the reporting source of an activity, the reporting and segmentation of that activity depend entirely on Analytics data collection.
* With A4T, all the success metrics available to an activity are Analytics metrics. With at.js, however, the goal metric can be based on an mbox call.

**Prerequisites and permissions:**

* Using Analytics as the reporting source for Target requires that both the user and the company have access to Analytics and to Target.

**Applicability:**

* Applies: A/B activity with manual traffic split, A/B activity with Auto-Allocate, A/B activity with Auto-Target, Experience Targeting (XT), Multivariate test (MVT), Recommendations activity and any activity using a redirect offer, with the Adobe Experience Platform Web SDK or at.js.
* Does not apply: Automated Personalization (AP) activity (A4T compatible: No).

**Terminology:**

* Canonical name: Analytics for Target — Acronym: A4T — variants: Adobe Analytics for Target, Analytics for Adobe Target, Analytics and Target integration.
* Platform Web SDK = Adobe Experience Platform Web SDK.
* Do not confuse: the Analytics **Visitor** metric displayed in the reporting of an A4T activity ≠ the Target **Visitors** metric, which is now called **Entrants**.

**FAQ:**

* **What does A4T allow?** It allows Target activities to rely on Analytics conversion metrics and audience segments, and allows the results to be examined in Analytics reports.
* **What are the three primary benefits of using Analytics data in Target?** Marketers can apply Analytics success metrics or reporting segments to Target activity reports at any time. A single source of data removes the variance that occurs when data is collected in two separate systems. The existing Analytics implementation collects all the required data, so mboxes do not need to be implemented on pages solely to collect data for reports.
* **Can an activity use both Analytics and Target as reporting sources?** No. Each activity uses a single reporting source, and data cannot be collected for the same activity from both sources.
* **Can a metric or an audience be applied after the activity has started?** Yes. A metric or an audience can be applied to the report in Target after the activity has started, or even after it has completed.
* **When does data appear in the reports?** Once the classification period has passed, data appears in these reports approximately one hour after it is collected from the website.
* **Does A4T add server calls?** No. A server-to-server call from Target to Analytics sends the activity and experience information to Analytics, and the integration does not add server calls for either Target or Analytics.
* **How do I view an A4T report?** In Target, select Activities, select an activity that uses Analytics as its reporting source, then select the Reports tab. To view the report in Analytics instead, select View in Analytics at the top of the report.

**Troubleshooting:**

* In some situations, the classification from Target to Analytics fails, so activities do not show data in Analytics. For troubleshooting, see the Troubleshoot the Analytics and Target integration (A4T) page.

**Best practices:**

* Not all activity types support A4T yet, so keep or implement the important conversion mboxes, such as the `orderConfirmPage` mbox.

**Related pages:**

* Implementation of A4T with at.js and the Adobe Experience Platform Web SDK: Analytics for Target implementation (c-integrating-target-with-mac/a4t/a4timplementation.md)
* Troubleshooting when activities do not show data in Analytics: Troubleshoot the Analytics and Target integration (A4T) (c-integrating-target-with-mac/a4t/c-a4t-troubleshooting/a4t-troubleshooting.md)
* A4T support for an A/B activity with Auto-Allocate: A4T support for Auto-Allocate and Auto-Target activities (c-integrating-target-with-mac/a4t/a4t-at-aa.md)
* A4T with an activity using a redirect offer: Redirect offers - A4T FAQ (c-integrating-target-with-mac/a4t/r-a4t-faq/a4t-faq-redirect-offers.md)
* A/B activity with manual traffic split: A/B activity with manual traffic split (c-activities/t-test-ab/test-ab.md)
* A/B activity with Auto-Allocate: A/B activity with Auto-Allocate (c-activities/automated-traffic-allocation/automated-traffic-allocation.md)
* A/B activity with Auto-Target: A/B activity with Auto-Target (c-activities/auto-target/auto-target-to-optimize.md)
* Experience Targeting activity: Experience Targeting (XT) (c-activities/t-experience-target/experience-target.md)
* Multivariate test activity: Multivariate test (MVT) (c-activities/c-multivariate-testing/multivariate-testing.md)
* Automated Personalization activity: Automated Personalization (AP) activity (c-activities/t-automated-personalization/automated-personalization.md)
* Recommendations activity: Recommendations activity (c-recommendations/recommendations.md)

**Personas:**

* **marketer:** Can apply Analytics success metrics or reporting segments to Target activity reports at any time, including after the activity has started or completed. Can view A4T reports in Target by selecting Activities, selecting an activity that uses Analytics as its reporting source, then selecting the Reports tab. Can toggle between Table View and Graph View and select View in Analytics to open the report in Analytics. The page states that an activity can use only one mbox-based metric with A4T, and that the calculated metrics for Lift & Confidence are not supported. Where: "Examples of A4T reports".
* **admin:** Can use Analytics as the reporting source of an activity, which requires that both the user and the company have access to Analytics and to Target. All metrics, segments and values in the reports come from the report suite selected when the activity was set up. The page states that Automated Personalization (AP) activities are not A4T compatible and that data cannot be collected for the same activity from both sources. Where: "Considerations".

**Onboarding:**

* **Level:** Beginner, Intermediate
* **First minimal step:** Review the considerations before using A4T as the reporting source of an activity, including the access requirement for Analytics and Target.
* **Success check:** In Target, the Reports tab of an activity that uses Analytics as its reporting source displays the A4T report in Table View or Graph View, with Analytics data.
* **Next:** Implementation of A4T with at.js and the Platform Web SDK: Analytics for Target implementation (c-integrating-target-with-mac/a4t/a4timplementation.md); Activities do not show data in Analytics: Troubleshoot the Analytics and Target integration (A4T) (c-integrating-target-with-mac/a4t/c-a4t-troubleshooting/a4t-troubleshooting.md)

+++

<!-- ai-section-version: 1 | source-hash: f4b8a31b -->
