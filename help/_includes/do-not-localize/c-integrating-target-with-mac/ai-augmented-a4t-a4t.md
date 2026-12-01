---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** Analytics for Target (A4T) is a cross-solution integration that lets you create Target activities based on Analytics conversion metrics and audience segments and use Analytics reports to examine the results.

**Intents:**

* Understand what A4T is and what the three primary benefits of using Analytics data in Target are.
* Decide whether to use Analytics or Target as the reporting source for an activity.
* Check which activity types are A4T compatible.
* Find where to view A4T reports in Target and in Analytics.
* Find the implementation page for at.js and the Platform Web SDK, and the troubleshooting page for the integration.

**Glossary:**

* **Analytics for Target (A4T)** *(product-specific)*: a cross-solution integration that lets you create activities based on Analytics conversion metrics and audience segments and use Analytics reports to examine your results.
* **Reporting source** *(product-specific)*: the solution (Analytics or Target) that collects the data used for the reporting and segmentation of an activity. It is set for each activity. When Analytics is the reporting source, all reporting and segmentation for that activity is based on Analytics data collection.
* **Report suite**: the source of all metrics, segments, and values in the A4T reports. It is the one you selected when you set up the activity.
* **Goal metric**: with A4T, your goal metric can be based on an mbox call if you use at.js.
* **Table View** and **Graph View**: the two views of an A4T report. You toggle between them with the icon at the top-right side of the report.
* **View in Analytics**: the option along the top of the report that opens the report in Analytics instead of Target.
* **Reporting Source drop-down list**: the list at the top of the Activities page that displays only the activities that use A4T.

**Guardrails:**

* You cannot collect data for a single activity from both reporting sources: use one reporting source or the other.
* Only one mbox-based metric is allowed when using A4T.
* When using A4T, all success metrics available to your activities are Analytics metrics.
* The calculated metrics for Lift & Confidence are not supported.
* The Multivariate test (MVT) activity requires an mbox-based goal metric to get the Element Contribution report. The Element Contribution report does not currently support Analytics metrics.
* Existing Target activities continue to use Target data collection and are not affected by enabling A4T.

**Prerequisites and permissions:**

* Both you and your company must have access to Analytics and to Target to use Analytics as the reporting source for Target.

**Applicability:**

* Applies: A/B activity with manual traffic split, A/B activity with Auto-Allocate, A/B activity with Auto-Target, Experience Targeting (XT), Multivariate test (MVT), Recommendations activity, and any activity using a redirect offer, when using the Adobe Experience Platform Web SDK or at.js.
* Auto-Target: A4T support for Auto-Target activities is supported for both the Platform Web SDK and at.js.
* Does not apply: Automated Personalization (AP) activity.

**Terminology:**

* Canonical name: Analytics for Target — Acronym: A4T — variants: Adobe Analytics for Target, Analytics for Adobe Target, Analytics / Adobe Target Integration, the Analytics and Target integration.
* Canonical name: Adobe Experience Platform Web SDK — variants: Platform Web SDK.
* Synonyms: "Adobe Experience Platform Web SDK" = "Platform Web SDK".
* Do not confuse: the Analytics "Visitor" metric ≠ the Target "Visitors" metric, which is now called "Entrants". When you use the Visitor metric in Target for an A4T activity, you are using the Analytics Visitor metric. The difference is especially important for basic traffic metrics (Visitors, Visits, Page Views) and conversion metrics.

**FAQ:**

* **What are the three primary benefits of using Analytics data in Target?** Marketers can dynamically apply Analytics success metrics or reporting segments to Target activity reports at any time, without specifying everything before running the activity. A single source of data eliminates the variance that occurs when collecting data in two separate systems. Your existing Analytics implementation collects all required data, so there is no need to implement mboxes on pages for the sole purpose of collecting data for reports.
* **When can I apply a metric or an audience to the report?** You can apply the metric or audience to the report in Target after the activity has started, or even after the activity has completed.
* **Are all Analytics segments available?** Any segment available in Analytics can be applied to both solutions.
* **When does data appear in the reports?** After the classification period, data appears in these reports approximately an hour after it is collected from the website.
* **Does A4T add server calls?** A server-to-server call from Target to Analytics sends activity and experience information to Analytics. This integration does not result in extra server calls for either Target or Analytics.
* **Can I still base an activity on data collected by Target?** Yes. The reporting source is set for each activity, Target continues to collect data to use in reporting, and Target data is still available if you prefer to base an activity on data collected by Target.
* **Can I use Target click tracking with A4T?** Yes. Your goal metric can be based on an mbox call if you use at.js, so you can use the out-of-the-box click-tracking capabilities of Target instead of implementing Analytics click-tracking code.

**Troubleshooting:**

* Symptom: in some situations, the classifications from Target to Analytics fail and activities do not show data in Analytics. For resolution, see the A4T troubleshooting page (linked under Related pages) or contact Client Care.

**Best practices:**

* Recommendation: because all activity types do not yet support A4T, keep or implement important conversion mboxes, such as the `orderConfirmPage` mbox.

**Related pages:**

* For implementing A4T with at.js and the Platform Web SDK: Analytics for Target implementation (c-integrating-target-with-mac/a4t/a4timplementation.md)
* For troubleshooting when activities do not show data in Analytics: Troubleshoot the Analytics and Target integration (A4T) (c-integrating-target-with-mac/a4t/c-a4t-troubleshooting/a4t-troubleshooting.md)
* For A4T support for Auto-Allocate and Auto-Target activities: A4T support for Auto-Allocate and Auto-Target activities (c-integrating-target-with-mac/a4t/a4t-at-aa.md)
* For redirect offers with A4T: Redirect offers - A4T FAQ (c-integrating-target-with-mac/a4t/r-a4t-faq/a4t-faq-redirect-offers.md)
* For the activity types listed as compatible: A/B activity with manual traffic split (c-activities/t-test-ab/test-ab.md); A/B activity with Auto-Allocate (c-activities/automated-traffic-allocation/automated-traffic-allocation.md); A/B activity with Auto-Target (c-activities/auto-target/auto-target-to-optimize.md); Experience Targeting (XT) (c-activities/t-experience-target/experience-target.md); Multivariate test (MVT) (c-activities/c-multivariate-testing/multivariate-testing.md); Recommendations activity (c-recommendations/recommendations.md)
* For the activity type listed as not compatible: Automated Personalization (AP) activity (c-activities/t-automated-personalization/automated-personalization.md)

**Personas:**

* **marketer:** Can view A4T reports in Target from the Activities list and the Reports tab of an activity that uses Analytics as its reporting source. Can toggle between Table View and Graph View, and select View in Analytics to see the report in Analytics. Where: "Examples of A4T reports".
* **admin:** Can apply the A4T guardrails: use one reporting source or the other for a single activity, and use only one mbox-based metric. The page states that the calculated metrics for Lift & Confidence are not supported. Where: "Guardrails".

**Onboarding:**

* **Level:** Beginner, Intermediate
* **First minimal step:** In Target, select Activities, select an activity that uses Analytics as its reporting source, then select the Reports tab.
* **Success check:** After the classification period, data appears in the reports approximately an hour after it is collected from the website.
* **Next:** You need to implement A4T with at.js or the Platform Web SDK: Analytics for Target implementation (c-integrating-target-with-mac/a4t/a4timplementation.md); Activities do not show data in Analytics: Troubleshoot the Analytics and Target integration (A4T) (c-integrating-target-with-mac/a4t/c-a4t-troubleshooting/a4t-troubleshooting.md)

+++

<!-- ai-section-version: 1 | source-hash: ecbbdb65 -->
