---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** The Traffic Estimator uses statistics about your page and the number of experiences being tested to estimate the traffic and the test duration needed for a Multivariate Test activity to succeed, and tells you whether you have sufficient traffic for the test that you designed.

**Intents:**

* Understand why a multivariate test needs enough traffic to provide meaningful results.
* Open and hide the Traffic Estimator from the Experiences page of the Visual Experience Composer in a Multivariate activity.
* (Optional) Enter the typical conversion rate, the estimated visitors per day and the test duration to see what adjustments are needed.
* Interpret the statistics that the Traffic Estimator predicts the sample size for: 95% confidence, 80% statistical power and 25% minimum reliably detectable lift.
* Decide what to do when you do not have sufficient traffic.

**Glossary:**

* **Traffic Estimator** *(product-specific)*: the tool that estimates the amount of traffic and the test duration needed to make a Multivariate Test activity successful, and that indicates whether you have sufficient traffic.
* **95% confidence:** the chance of reporting a false positive if there is no real lift is 5% (100% - confidence level).
* **80% statistical power:** the test has an 80% probability of detecting a true lift of 25% or more.
* **25% minimum reliably detectable lift:** Target computes the amount of traffic required to have an 80% chance of detecting a true lift of 25% or more.
* **Bonferroni correction:** the method that the test uses to correct for multiple comparisons; it is known for being conservative, which is balanced out by enforcing a relatively large minimum reliably detectable lift.
* **Number of Content Combinations:** calculated automatically, based on the number of experiences being created as a part of your activity, after any exclusions.
* **Typical Conversion Rate:** expressed as a percentage, based on your estimation or past data from your analytics system.
* **Estimated Visitors Per Day:** the number of visitors who are likely to view this page, based on the targeting criteria; this number could be based on your analytics data.
* **Test Duration:** the number of days that you want the activity to run.

**Terminology:**

* Canonical name: Traffic Estimator (opened with the Traffic icon in the top left corner of the Experiences page of the Visual Experience Composer).

**FAQ:**

* **Why is it important to know how much traffic is required for a multivariate test?** A multivariate test compares multiple experiences, so it is important to know how much traffic is required to provide meaningful results.
* **How do I open the Traffic Estimator?** From the Experiences page of the Visual Experience Composer in a Multivariate activity, click the Traffic icon in the top left corner of the page; click the icon again to hide it.
* **Which values can I provide to the Traffic Estimator?** Optionally, the typical conversion rate, the estimated visitors per day and the test duration.
* **What can I do if I do not have sufficient traffic?** Reduce the number of combinations of offers and the number of locations, increase the duration of the test, or do both.
* **When do I stop adjusting the numbers?** Adjust the numbers until the Traffic Estimator indicates that you have sufficient traffic, then design your test accordingly.

**Examples:**

* If you are testing many experiences and your conversion rate and impressions are too low, the Traffic Estimator shows how long the test must run to be successful.
* If your traffic is low, the Traffic Estimator might suggest a lower number of experiences so that you can run the test for the desired number of days.

**Personas:**

* **marketer:** Can open the Traffic Estimator by selecting the Traffic icon in the top left corner of the Experiences page of the Visual Experience Composer in a Multivariate activity. Can optionally provide the typical conversion rate, the estimated visitors per day and the test duration, then review the results. If traffic is not sufficient, can reduce the number of combinations of offers and the number of locations, or increase the duration of the test. Where: "Use the Traffic Estimator".

**Onboarding:**

* **Level:** Intermediate
* **First minimal step:** From the Experiences page of the Visual Experience Composer in a Multivariate activity, select the Traffic icon in the top left corner of the page to open the Traffic Estimator.
* **Success check:** The Traffic Estimator indicates that you have sufficient traffic.

+++

<!-- ai-section-version: 1 | source-hash: dbcbfbb6 -->
