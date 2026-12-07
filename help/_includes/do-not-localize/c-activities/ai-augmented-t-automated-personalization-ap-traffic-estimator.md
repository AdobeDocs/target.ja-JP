---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** The page explains how to use the Traffic Estimator in the Visual Experience Composer to check whether an Automated Personalization activity has sufficient traffic to succeed.

**Intents:**

* Check whether the traffic to your page is sufficient for the personalized models of an Automated Personalization activity to be ready in time.
* Specify the typical conversion rate, the estimated activity impressions per day and the test duration in the Traffic Estimator.
* Review the Traffic Estimator results and see what adjustments are necessary to run a successful test.
* Decide what to do when you do not have sufficient traffic.
* Understand why a personalized model is not always deployed, even when traffic is sufficient.

**Glossary:**

* **Traffic Estimator** *(product-specific)*: feature of Adobe Target that gives feedback on whether you have sufficient traffic for an Automated Personalization activity to succeed. It uses statistics about your page and the number of experiences being tested to estimate the amount of traffic and the test duration necessary.
* **Automated Personalization (AP) activity** *(product-specific)*: an activity that uses multiple offer combinations.
* **Number of Offers**: metric calculated automatically based on the number of experiences being created as a part of your activity, after any exclusions.
* **Typical Conversion Rate**: metric expressed as a percentage, based on your estimation or past data from your analytics system.
* **Estimated Visits Per Day**: metric that is the number of visits per day from visitors who are able to view the activity, based on the targeting criteria.
* **Test Duration**: the number of days you want the activity to run.
* **Check mark icon**: icon beside each offer that shows when the model for that offer is ready and Target is able to begin delivering personalized content.
* **Traffic icon**: icon on the Experiences page of the Visual Experience Composer that you select to open the Traffic Estimator.

**Guardrails:**

* Ideally, the correct sample size ensures that personalized content is ready within 50% of the activity duration or 14 days, whichever is less (recommended).
* The Estimated Visits Per Day number must be visits, not unique visitors.
* Target randomly serves experiences until the personalization algorithms are built, and lift is expected only after the models are ready.
* A personalized model is not always deployed, even when your traffic is sufficient: Target deploys the model only if it performs better than a random selection of experiences.

**Terminology:**

* Canonical name: Automated Personalization — Acronym: AP
* Canonical name: Visual Experience Composer — Acronym: VEC

**FAQ:**

* **What does the Traffic Estimator tell me?** It tells you whether you have sufficient traffic for your Automated Personalization activity to succeed, and it estimates the amount of traffic and the test duration necessary.
* **Where do I open the Traffic Estimator?** From your Automated Personalization activity, on the Experiences page of the Visual Experience Composer, using the Traffic icon.
* **How do I know whether the traffic is sufficient?** If the traffic is sufficient, the Traffic icon shows a green check. If it is insufficient, the icon shows a red warning label.
* **What can I do if I do not have sufficient traffic?** Use an Auto-Target activity instead of Automated Personalization, reduce the number of offer combinations within your Automated Personalization activity, or increase the duration of the activity.
* **Why is a personalized model not deployed when my traffic is sufficient?** Target builds and tests the model but deploys it only if it performs better than a random selection of experiences. If the model is not better than random, the offers are probably not different enough from each other.

**Examples:**

* If you are testing many combinations and your conversion rate and impressions are too low, the Traffic Estimator shows how long the test must run to be successful.
* If your traffic is low, the Traffic Estimator could suggest a lower number of offer combinations so you can run the test the desired number of days.

**Related pages:**

* When you do not have sufficient traffic: Auto-Target (c-activities/auto-target/auto-target-to-optimize.md)

**Personas:**

* **marketer:** Can use the Traffic Estimator in the Visual Experience Composer to check whether an Automated Personalization activity has sufficient traffic. Can enter the typical conversion rate, the estimated visits per day and the test duration, review the results, and adjust the numbers until the Traffic icon shows a green check. Can reduce the number of offer combinations, increase the duration of the activity, or use an Auto-Target activity instead if traffic is not sufficient. The page states that ideally personalized content is ready within 50% of the activity duration or 14 days, whichever is less. Where: "Use the Traffic Estimator".

**Onboarding:**

* **Level:** Intermediate
* **First minimal step:** From your Automated Personalization activity, access the Experiences page of the Visual Experience Composer and select the Traffic icon to open the Traffic Estimator.
* **Success check:** If the traffic is sufficient, the Traffic icon shows a green check. If it is insufficient, the icon shows a red warning label.
* **Next:** When you do not have sufficient traffic: Auto-Target (c-activities/auto-target/auto-target-to-optimize.md)

+++

<!-- ai-section-version: 1 | source-hash: 01f033ae -->
