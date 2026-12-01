---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** An Auto-Allocate activity in Adobe Target identifies a winner among two or more experiences and automatically reallocates more traffic to the winner; the page explains when to use it, how the algorithm works, and what to consider before using it.

**Intents:**

* Understand how an Auto-Allocate activity identifies a winning experience and reallocates traffic to it.
* Decide between Auto-Allocate, A/B Test, and Automated Personalization activities according to your goal.
* Understand how the multi-armed bandit algorithm allocates traffic round by round.
* Identify the operations and advanced metric settings that are not supported with Auto-Allocate.
* Understand the caveats of Auto-Allocate before using it.

**Glossary:**

* **Auto-Allocate activity** *(product-specific)*: an activity in Adobe Target that monitors the goal metric performance of all experiences and sends proportionally more new entrants to the high-performing experiences, while enough traffic is reserved to explore the other experiences.
* **Multi-armed bandit**: the approach of the Auto-Allocate algorithm, which balances exploratory learning and exploitation of that learning and incorporates both measured performance (such as conversion rate) and the confidence intervals of the cumulative data. 80% of visitors are allocated using the logic of the algorithm and 20% of visitors are randomly assigned across all experiences to adapt to changing visitor behavior. The models update at least once an hour.
* **Warm-up round (0)**: the first round, in which each experience gets equal traffic until each experience in the activity has a minimum of 1,000 visitors and 50 conversions. After that, Target starts the automated traffic allocation.
* **Round**: allocations happen in rounds, and two experiences are picked for each round. The two experiences that move forward are allocated 80% of the traffic equally, and the other experiences are served only as part of the 20% random traffic allocation. All allocations are updated every hour, and after each round the cumulative data is compared.
* **True winner**: the result of Auto-Allocate performing all implicit comparisons across experiences (for example B versus C), which a normal A/B test in Target does not perform automatically. There is no notion of a "control" experience in the test. An experience is labeled the winner when the confidence interval of the experience with the highest conversion rate does not overlap with the confidence interval of any other experience.
* **Winner badge**: a badge that displays on the winning activity's page and in the Activity list when an experience is labeled the winner. The algorithm guarantees a 95% confidence or 5% false-positive rate if you wait until the winner badge appears. If the confidence interval of the winner begins to overlap again, the algorithm reverts to the behavior of round 4 of the illustration.
* **Bernstein Inequality**: the basis of the confidence intervals used by the algorithm. When it stops, provided that there is no substantial time-dependence to the visitors who arrive at the page, there is at least a 95% chance that it returns an experience whose true response is no worse than 1% (relative) less than the true response of the winning experience.
* **Sticky decisioning**: Auto-Allocate uses sticky decisioning for the same reasons that A/B Test activities are sticky; the traffic allocation works for new visitors only.

**Guardrails:**

* After an Auto-Allocate activity is activated, the following operations are not allowed in the Target UI: switching the Traffic Allocation mode to Manual, and changing options in the Advanced Settings panel.
* Auto-Allocate works with only one advanced metric setting: Increment Count and Keep User in Activity. The following advanced metric settings are not supported: Increment Count, Release User, Allow Reentry and Increment Count, and Release User and Bar from Reentry.
* Auto-Allocate considers the performance of the entire activity; it cannot adjust the lookback window over the course of a test.
* Auto-Allocate builds models based on the traffic and conversion behavior recorded in the default environment only. If a hit occurs in another (non-default) environment, traffic is distributed according to the observed conversion behavior in the default environment, and the result of that hit is recorded for reporting purposes but is not considered in the Auto-Allocate model. The default environment cannot be set on a per-activity basis.
* Auto-Allocate is good at differentiating between high-performing experiences (and finding a winner); there could be times when you do not have enough differentiation among the underperforming experiences.
* Frequent return visitors can inflate conversion rates: if a visitor who sees experience A returns frequently and converts several times, the conversion rate (CR) of experience A is artificially increased, so new visitors are more likely to be allocated to A.
* Factors that can be ignored during a standard A/B test can affect experience performance unequally in an Auto-Allocate activity: experiences with varying contextual (time, location, gender, and so on) relevance, and experiences with varying delays in conversion. Using experiences with varying contextual relevance can skew the results in an Auto-Allocate test more than in an A/B test, because the A/B test analyzes the results over a longer period.
* For activities with long conversion delays, as long as all experiences being optimized face similar delays, the behavior is the same as for an activity with a faster conversion cycle, but it takes longer to reach the 50-conversion threshold before the traffic allocation process begins.

**Terminology:**

* Canonical name: Auto-Allocate activity (option on the Targeting page: Auto-Allocate to best experience)
* Acronym: A4T (Analytics for Target)
* Acronym: CR (conversion rate)
* Do not confuse: "Auto-Allocate" ≠ "Automated Personalization": Auto-Allocate looks at the aggregate behavior of experiences (just like standard A/B tests) and does not differentiate between visitors, and it produces an aggregate winner (the most popular experience, but not necessarily the most effective experience for each visitor); Automated Personalization uses each visitor's profile attributes to determine the best experience.
* Do not confuse: "Auto-Allocate" ≠ "A/B Test": use Auto-Allocate to optimize your activity from the beginning, and use an A/B test to characterize the performance of all experiences before optimizing your site, because an A/B test helps you rank all of your experiences.

**FAQ:**

* Does Analytics for Target (A4T) support Auto-Allocate activities? Yes.
* Are returning visitors automatically reallocated to high-performing experiences? No. Only new visitors are automatically allocated; returning visitors continue to see their original experience to protect the validity of the A/B test.
* When does Auto-Allocate start allocating traffic? After all experiences in the activity have a minimum of 1,000 visitors and 50 conversions.
* Are losing experiences shown at all? Yes. The multi-armed bandit ensures that at least 20% of traffic is reserved to explore changing patterns or conversion rates across all experiences.
* Should I remove an underperforming experience from an Auto-Allocate activity to speed up the process of determining a winner? There is no real reason to remove an underperforming experience, because Auto-Allocate automatically serves high-performing experiences more often and underperforming experiences less often, and the amount of traffic served to an underperforming experience is minimal (20% divided by the number of experiences).
* How does Auto-Allocate build models with regard to environments? It builds models based on the traffic and conversion behavior recorded in the default environment only, which is Production by default.

**Examples:**

* Illustration of the algorithm with four experiences (A, B, C, and D): during the warm-up round each experience gets 25% of traffic; in each following round two experiences move forward and get 40% each while all four experiences get 5% each from the 20% random allocation; when experience C is picked as the clear winner, C gets 80% of traffic plus its share of the 20% random traffic, 85% in total.
* Activity with only two experiences: both experiences get equal traffic until Target finds a winning experience with 75% confidence, then two-thirds of the traffic is allocated to the winner and one-third to the loser. When an experience reaches 95% confidence, 90% of traffic is allocated to the winner and 10% to the loser. Target always sends some traffic to the "losing" experience to maintain some exploration.
* Contextual relevance, as examples of experiences that can skew the results in an Auto-Allocate test: "Thank God it is Friday" results in higher conversions on Friday; "Jump-start your Monday" has higher conversion on Monday; "Gear up for an East-coast winter" provides higher conversion in East-coast or winter-afflicted locations.
* Varying delays in conversion, as an example of experiences that can skew the results in an Auto-Allocate test: "30% sale ends today" signals the visitor to convert today, but "50% off first purchase" does not create the same sense of urgency.

**Best practices:**

* Wait until the algorithm determines the winning experience (best practice), because if you manually chose a winner earlier in the process, it would be easy to choose the wrong experience.
* To mitigate the effect of frequent return visitors on conversion rates, consider changing the counting method of the goal metric to count only once per entrant.
* If you want to produce statistically significant differentiation between all experiences, consider using the manual traffic allocation mode.
* Adobe does not recommend that you change the reporting source midway through an activity (from Target to A4T or the opposite way), although it is possible in the Target UI; you should always start a new activity. This recommendation applies to Auto-Allocate, Auto-Target, and Automated Personalization activities that use either Target or Analytics (A4T) as the reporting source.
* Using the Reset Report Data option for Auto-Allocate activities is not suggested, because it does not remove all training records from the Auto-Allocate model; create a new activity and deactivate the original activity instead. This guidance also applies to Auto-Target and Automated Personalization activities.
* Using the Sample Size Calculator with Auto-Allocate is optional, because Auto-Allocate declares a winner for you; as with traditional A/B testing, apply the Bonferroni correction if you are testing more than two offers or more than one conversion metric or hypothesis.

**Related pages:**

* For the steps to create an Auto-Allocate activity: Create an Auto-Allocate activity (c-activities/automated-traffic-allocation/create-auto-allocate-activity.md)
* To see where the winner badge displays on the winning activity's page: badge displays on the winning activity's page (c-activities/automated-traffic-allocation/determine-winner.md)
* For more information on how Auto-Allocate compares with a manual test: How Auto-Allocate outperforms a manual test (c-activities/automated-traffic-allocation/faster-results-higher-revenue.md)
* When you want to characterize the performance of all experiences before optimizing your site: A/B Test (c-activities/t-test-ab/test-ab.md)
* When you want optimization algorithms of the highest complexity, such as machine-learning models based on individual profile attributes: Automated Personalization (c-activities/t-automated-personalization/automated-personalization.md)
* For A4T support for Auto-Allocate activities: A4T support for Auto-Allocate and Auto-Target activities (c-integrating-target-with-mac/a4t/a4t-at-aa.md)
* To estimate how long the test runs: Sample Size Calculator (c-activities/t-test-ab/sample-size-determination.md)
* To change the default environment: Administration > Environments (administrating-target/environments.md)

**Personas:**

* **marketer:** Can use Auto-Allocate activities with Analytics for Target (A4T). Can rely on the fact that only new visitors are automatically allocated, while returning visitors continue to see their original experience. The page states that at least 20% of traffic is reserved to explore changing patterns or conversion rates across all experiences. Where: "FAQ".

**Onboarding:**

* **Level:** Intermediate, Experienced
* **First minimal step:** Choose the Auto-Allocate to best experience option on the Targeting page (step 2) of the three-step guided workflow of an A/B activity.
* **Next:** To follow the steps for creating an Auto-Allocate activity: Create an Auto-Allocate activity (c-activities/automated-traffic-allocation/create-auto-allocate-activity.md); To see where the winner badge displays on the winning activity: badge displays on the winning activity's page (c-activities/automated-traffic-allocation/determine-winner.md)

+++

<!-- ai-section-version: 1 | source-hash: 329d3fb1 -->
