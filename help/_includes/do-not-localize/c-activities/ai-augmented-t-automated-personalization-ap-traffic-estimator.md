---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** The Traffic Estimator in Adobe Target checks whether your Automated Personalization (AP) activity has sufficient traffic to succeed, using the typical conversion rate, the estimated visits per day and the test duration.

**Intents:**

* Check whether the traffic to a page is sufficient for an Automated Personalization activity to succeed.
* Open the Traffic Estimator from the Experiences page of the Visual Experience Composer (VEC).
* Estimate the traffic and the test duration needed to make an Automated Personalization activity successful.
* Understand when the personalized models are ready, using the check mark icon beside each offer.
* Decide what to do when the traffic is not sufficient.

**Glossary:**

* **Traffic Estimator** *(product-specific)*: Provides feedback that lets you know whether you have sufficient traffic for your Automated Personalization activity to succeed. It uses statistics about your page and the number of experiences being tested to estimate the amount of traffic and the test duration necessary to make the activity successful.
* **Automated Personalization (AP) activity** *(product-specific)*: An activity that uses multiple offer combinations.
* **Number of Offers** *(product-specific)*: A Traffic Estimator metric calculated automatically based on the number of experiences being created as a part of your activity, after any exclusions.
* **Typical Conversion Rate** *(product-specific)*: A Traffic Estimator metric expressed as a percentage, based on your estimation or past data from your analytics system.
* **Estimated Visits Per Day** *(product-specific)*: A Traffic Estimator metric that is the number of visits per day from visitors who are able to view the activity, based on the targeting criteria. It could be based on your analytics data.
* **Test Duration** *(product-specific)*: A Traffic Estimator metric that is the number of days you want the activity to run.
* **Traffic icon** *(product-specific)*: The icon you click in the Visual Experience Composer to open the Traffic Estimator. It shows a green check if the traffic is sufficient and a red warning label if it is insufficient.
* **Check mark icon beside each offer** *(product-specific)*: Shows when the model for that offer is ready and Target is able to begin delivering personalized content.

**Guardrails:**

* For Estimated Visits Per Day, the number must be visits, not unique visitors.

**Terminology:**

* Canonical name: Automated Personalization — variants: Automated Personalization activity, AP activity
* Acronym: AP (Automated Personalization)
* Acronym: VEC (Visual Experience Composer)

**FAQ:**

* **How does the Traffic Estimator determine whether there is enough traffic to generate personalized models?** It compares the estimated page impressions and the typical conversion rate for the pages.
* **What do I specify in the Traffic Estimator?** The typical conversion rate (or the conversion rate that you expect from this activity), the Estimated Visits Per Day, and the test duration.
* **What do the Traffic icon states mean?** If the traffic is sufficient, the Traffic icon shows a green check. If it is insufficient, the icon shows a red warning label.
* **What can I do if I do not have sufficient traffic?** Use an Auto-Target activity instead of Automated Personalization to create experiences with several offer changes in one experience variation, reduce the number of offer combinations within your Automated Personalization activity, or increase the duration of the activity.
* **What does Target serve until the personalization algorithms are built?** Target randomly serves experiences until the personalization algorithms are built. Lift is expected only after the models are ready.
* **Is a personalized model always deployed when the traffic is sufficient?** No. Target builds and tests the model, but it deploys the model only if it performs better than a random selection of experiences. If the model is not better than random, the offers are probably not different enough from each other, so make the offers more visually different if the messaging is similar, or change the messaging itself.

**Examples:**

* If you are testing many combinations and your conversion rate and impressions are too low, the Traffic Estimator shows how long the test must run to be successful.
* If your traffic is low, the Traffic Estimator could suggest a lower number of offer combinations so you can run the test the desired number of days.

**Best practices:**

* Ideally, for a successful activity, the correct sample size ensures that personalized content is ready within 50% of the activity duration or 14 days, whichever is less.

**Related pages:**

* When you do not have sufficient traffic and want to create experiences with several offer changes in one experience variation: Auto-Target (c-activities/auto-target/auto-target-to-optimize.md)

**Personas:**

* **marketer:** Can specify the typical conversion rate (or the conversion rate that you expect from this activity), the Estimated Visits Per Day and the test duration in the Traffic Estimator. Can read the Traffic icon, which shows a green check if the traffic is sufficient and a red warning label if it is insufficient. Can use an Auto-Target activity instead of Automated Personalization, reduce the number of offer combinations, or increase the duration of the activity when the traffic is not sufficient. Where: "FAQ".

**Onboarding:**

* **Level:** Intermediate
* **First minimal step:** From your Automated Personalization activity, access the Experiences page of the Visual Experience Composer, then select the Traffic icon to open the Traffic Estimator.
* **Success check:** If the traffic is sufficient, the Traffic icon shows a green check. If it is insufficient, the icon shows a red warning label.
* **Next:** Traffic is not sufficient for an Automated Personalization activity: Auto-Target (c-activities/auto-target/auto-target-to-optimize.md)

+++

<!-- ai-section-version: 1 | source-hash: 84a1cfa1 -->
