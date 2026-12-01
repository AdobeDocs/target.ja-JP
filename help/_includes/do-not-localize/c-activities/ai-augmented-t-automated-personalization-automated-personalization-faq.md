---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** Answers frequently asked questions about Automated Personalization (AP) activities in Adobe Target: how to set them up, how the personalization models are built, how traffic is allocated, and how to read the results.

**Intents:**

* Set up an Automated Personalization activity by following the best practices.
* Find the limits that apply to Automated Personalization and Auto-Target activities.
* Choose the allocation between the control and the targeted traffic.
* Understand how Automated Personalization builds models and allocates traffic.
* Find out when to look at results and what to do when an activity does not show lift.
* Decide how to manage a live Automated Personalization activity.

**Glossary:**

* **Activity shape** *(product-specific)*: the number of locations × number of offers. The cartesian combinations of locations and offers affect authoring-time performance more than the raw number of experiences.
* **Specific Experience** *(product-specific)*: a control option for which you select one experience as the control. That traffic is not spread across every offer or experience in the activity. It routes the entire control traffic to that experience, based on the traffic allocation percentage configured in the activity, so that you can evaluate the performance reports of the personalized traffic against the control traffic to that one experience. You can select it while creating an Automated Personalization (AP) or Auto-Target activity.

**Guardrails:**

* Target has a limit of 30,000 experiences (hard limit), but it functions at its best when fewer than 10,000 experiences are created. The same limit applies when the activity has the Disallow Duplicates option enabled.
* Limit Automated Personalization and Auto-Target activities to 4–6 locations with 4–6 offers per location (recommended). Larger configurations are not recommended and can lead to slow loading or editing in the Visual Experience Composer.
* In the current Target UI, Automated Personalization and Auto-Target activities are configured directly in the Experiences step. Target may display inline warnings or prevent you from saving an activity when the configuration exceeds the supported thresholds, and it re-validates the activity shape on Next, Save, and Publish.
* Never put all offers in an activity into a single reporting group. Doing so causes all offers to be uniformly randomly served to all visitors in the activity.

**Terminology:**

* Canonical name: Automated Personalization
* Acronym: AP (Automated Personalization)
* Acronym: XT (Experience Targeting), the name of an activity type

**FAQ:**

* **What are some limits in Automated Personalization?** Target has a hard limit of 30,000 experiences, but it functions at its best when fewer than 10,000 experiences are created. For optimal performance and manageability, limit Automated Personalization and Auto-Target activities to 4–6 locations with 4–6 offers per location.
* **How is Automated Personalization allocating my activity's traffic?** Automated Personalization routes visitors to the experience that has the highest forecasted success metric, based on the most recent Random Forest models. This forecast is based on the specific information and visit context of the visitor.
* **How does Automated Personalization build models with regard to environments?** One model is built to identify the performance of the personalized strategy versus randomly served traffic versus sending all traffic to the overall winning experience, and it considers hits and conversions in the default environment only. A second set of models is built for each reporting group (Automated Personalization) or experience (Auto-Target), and each of these models considers hits and conversions across all environments. Requests are therefore served with the same model, regardless of environment. However, the plurality of traffic should come from the default environment to ensure that the identified overall winning experience is consistent with real-world behavior.
* **One model is built within my Automated Personalization activity. Are the visits to that experience personalized?** No. At least two models must be built within your activity for personalization to begin.
* **When can I look at the results of my Automated Personalization activity?** You can begin to look at the results after at least two experiences have models built, indicated by a green checkmark.
* **How can I compare Automated Personalization to a default experience?** There is no turnkey option to compare Automated Personalization to a default experience. As a workaround, if a default offer or experience exists as part of the activity, click the Control segment in reports and locate that offer in the resulting offer-level report. The conversion rate recorded for this offer can be compared with the conversion rate of the entire "Random Forest" segment. This comparison shows how the model performs compared to the default offer.

**Troubleshooting:**

* **Why is my Automated Personalization activity not showing lift?** Four factors are required for an Automated Personalization activity to generate lift: the offers in each location must be different enough to influence visitors; the locations must be somewhere that makes a difference to the optimization goal; there must be enough traffic and statistical power in the activity to detect the lift; and the personalization algorithm must work well.
* **Why are visitors seeing experiences for an Automated Personalization activity that they should not see?** Automated Personalization activities are evaluated once per session. If there are active sessions that have qualified for a particular experience and new offers have since been added to it, visitors see the new content along with the previously shown offers. These visitors previously qualified for those experiences, so they still see those experiences during the session. To evaluate the activity at every page visit, change to the Experience Targeting (XT) activity type.

**Examples:**

* Traffic allocation, to illustrate how Automated Personalization routes a visitor: an activity has two locations with two offers each. In the first location, Offer A has a forecasted conversion rate of 3% for a specific visitor, and Offer B has a forecasted conversion rate of 1%. In the second location, Offer C has a forecasted conversion rate of 2% for the same visitor, and Offer D has a forecasted conversion rate of 5%. Automated Personalization therefore serves this visitor an experience with Offer A and Offer D.

**Best practices:**

* Pay close attention to the activity shape, not only to the total experience count.
* To personalize a lower-traffic page, or to make structural changes to the experience that you are personalizing, consider using an Auto-Target activity instead of Automated Personalization.
* Consider running an A/B Test activity between the offers and locations that you plan to use in your Automated Personalization activity, to confirm that the locations and offers have an impact on the optimization goal. If the A/B Test activity fails to demonstrate a significant difference, Automated Personalization likely also fails to generate lift.
* If an A/B…N test shows no statistically significant differences between experiences, one or more of the following situations is probably responsible: the offers are likely not sufficiently different from each other; the locations that you selected do not impact the success metric; the optimization goal is too far in the conversion funnel to be affected by your chosen offers.
* Use the Traffic Estimator to get a sense of how long it takes for personalization models to build in your Automated Personalization activity. The time it takes typically depends on the traffic to your selected activity locations and on your activity success metric.
* To decrease the time needed for models to build, review your activity setup for changes that improve the speed at which models build. For example, change an RPV success metric to conversion, choose a success metric that is closer to your activity experiences in the sales funnel, drop some experiences from the activity, or use a higher-traffic page.
* Decide on the allocation between the control and the targeted traffic before beginning the activity, based on your goals:
  * Random Experiences as the control, and the goal is to test the effectiveness of the personalization algorithm: 50% to the control. This goal requires a more accurate picture of lift. You also most likely want to compare the conversion rate of your experiences or offers with the rate that a simple A/B Test (a randomly served control) would give.
  * Random Experiences as the control, and the goal is to maximize personalized traffic: 10% to 30% to the control. Use this option if you are comfortable with the algorithm and want the maximum amount of traffic personalized. The tradeoff is the accuracy of your lift information: the confidence intervals of the control traffic are larger, as less traffic flows to them.
  * Specific Experience as the control, with either goal: 10% to 30% to the control. Use this option to compare a specific marketer-driven experience to the personalization models.
* Use targeting rules as sparingly as possible, as they can interfere with the ability of the model to optimize. The offer-level targeting rules determine the set of offers that the visitor can see, and the algorithm then chooses, from among those offers, the offer that the model predicts has the best expected revenue or chance of conversion.
* Reporting groups can limit the success of your Automated Personalization activity, so use them only under specific conditions. Use reporting groups only if all of the following conditions are met: you plan to replace or add offers while the activity is running; the offers in the reporting group appeal to the same visitors; the offers in the reporting group have about the same overall response rate. There is no personalization between offers in a reporting group, because the personalization model treats all the offers as the same.
* Automated Personalization can be used as "always on" personalization that constantly optimizes. Especially for evergreen content, there is no need to stop your Automated Personalization activity. If you want to make substantial changes to the content that are not similar to the offers currently in your activity, the best practice is to start a new activity, which helps other users who review reports to avoid confusing or relating past results with different content.
* Adobe does not recommend that you change the goal metric midway through an activity; always start a new activity instead. Although it is possible to change the goal metric during an activity by using the Target UI, Adobe does not guarantee what happens if you change it after the activity is running. This recommendation applies to Auto-Allocate, Auto-Target, and Automated Personalization activities that use either Target or Analytics (A4T) as the reporting source.
* Adobe does not recommend using the Reset Report Data option for Automated Personalization activities. Although it removes the visible reporting data, this option does not remove all training records from the Automated Personalization model. Instead, create a new activity and deactivate the original activity. This guidance also applies to Auto-Allocate and Auto-Target activities.

**Related pages:**

* To personalize a lower-traffic page or to make structural changes to the experience: Auto-Target activity (c-activities/auto-target/auto-target-to-optimize.md)
* To get a sense of how long it takes for personalization models to build: Traffic Estimator (c-activities/t-automated-personalization/ap-traffic-estimator.md)
* For targeting rules and offer-level targeting: Target Automated Personalization offers (c-activities/t-automated-personalization/ap-target-offers.md)
* For the conditions under which to use reporting groups: Offer reporting groups in Automated Personalization (c-activities/t-automated-personalization/offer-reporting-groups-in-automated-personalization.md)
* For character limits and other limits (offer size, audiences, profiles, values, parameters, and so forth) that affect activities and other elements in Target: Limits (r-troubleshooting-target/target-limits.md)
* For selecting the control experience: Select the control experience (c-activities/t-automated-personalization/experience-as-control.md)
* For the models used to allocate traffic: Random Forest (c-activities/t-automated-personalization/algo-random-forest.md)
* For changes that decrease model build time and for the complete procedure when an activity is not showing lift: Troubleshoot Automated Personalization (c-activities/t-automated-personalization/ap-trouble.md)

**Personas:**

* **marketer:** Can look at the results of an Automated Personalization activity after at least two experiences have models built, indicated by a green checkmark. There is no turnkey option to compare Automated Personalization to a default experience. As a workaround, if a default offer or experience exists as part of the activity, can select the Control segment in reports and locate that offer in the resulting offer-level report. Can then compare the conversion rate recorded for this offer with the conversion rate of the entire "Random Forest" segment. The page states that at least two models must be built within the activity for personalization to begin. Where: "FAQ".

**Onboarding:**

* **Level:** Intermediate, Experienced
* **First minimal step:** Use the Traffic Estimator to get a sense of how long it takes for personalization models to build in your Automated Personalization activity.
* **Next:** Activity is not showing lift: Troubleshoot Automated Personalization (c-activities/t-automated-personalization/ap-trouble.md)

+++

<!-- ai-section-version: 1 | source-hash: 9bfc2afa -->
