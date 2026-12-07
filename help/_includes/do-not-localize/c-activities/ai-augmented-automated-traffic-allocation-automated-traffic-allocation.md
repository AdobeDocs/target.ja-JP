---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** An Auto-Allocate activity in Adobe Target identifies a winner among two or more experiences and automatically reallocates more traffic to the winner while the test continues to run and learn.

**Intents:**

* Understand why to use an Auto-Allocate activity instead of a standard A/B test.
* Understand how Auto-Allocate identifies a winner among experiences.
* Choose between Auto-Allocate, A/B Test, and Automated Personalization activities according to a goal.
* Understand how the algorithm allocates traffic across rounds, including the 80% and 20% split.
* Identify what is not allowed or not supported before using Auto-Allocate.
* Interpret the caveats that can skew allocation or inflate conversion rates.

**Glossary:**

* **Auto-Allocate activity** *(product-specific)*: An activity in Adobe Target that identifies a winner among two or more experiences and automatically reallocates more traffic to the winner. It is created with the three-step guided workflow of an A/B activity by choosing the Auto-Allocate to best experience option on the Targeting page (step 2).
* **Multi-armed bandit**: The approach used by the Auto-Allocate algorithm to balance exploratory learning and exploitation of that learning. It incorporates both measured performance (such as conversion rate) and the confidence intervals of the cumulative data.
* **80% / 20% allocation**: 80% of visitors are allocated using the algorithm logic. 20% of visitors are randomly assigned across all experiences to adapt to changing visitor behavior.
* **Round**: An allocation step in which two experiences are picked to move forward. Moving forward means that the two experiences are allocated 80% of the traffic equally. All allocations are updated every hour.
* **Winner**: The experience labeled as the winner when the confidence interval of the experience with the highest conversion rate does not overlap with the confidence interval of any other experience. A badge displays on the winning activity's page and in the Activity list.

**Guardrails:**

* The automated traffic allocation starts after each experience reaches a minimum of 1,000 visitors and 50 conversions. Until then, each experience gets equal traffic.
* Auto-Allocate works with only one advanced metric setting: Increment Count and Keep User in Activity. The following advanced metric settings are not supported: Increment Count, Release User, Allow Reentry and Increment Count, and Release User and Bar from Reentry.
* After an Auto-Allocate activity is activated, the following operations are not allowed in the Target UI: switching the Traffic Allocation mode to Manual, changing the goal metric type, and changing options in the Advanced Settings panel.
* Auto-Allocate builds models based on the traffic and conversion behavior recorded in the default environment only. The default environment cannot be set on a per-activity basis.
* An Auto-Allocate activity considers the performance of the entire activity. It cannot adjust the lookback window over the course of a test.
* Auto-Allocate is good at differentiating between high-performing experiences. It does not guarantee differentiation among the lower performers.

**Applicability:**

* Analytics for Target (A4T): applies. A4T supports Auto-Allocate activities.

**Terminology:**

* Canonical name: Auto-Allocate activity — variants: Auto-Allocate.
* Do not confuse: "Auto-Allocate" ≠ "A/B Test" (an A/B test helps you rank all of your experiences, whereas Auto-Allocate finds top performers).
* Do not confuse: "Auto-Allocate" ≠ "Automated Personalization" (Auto-Allocate looks at the aggregate behavior of experiences and does not differentiate between visitors, whereas Automated Personalization uses each visitor's profile attributes).

**FAQ:**

* **Does Analytics for Target (A4T) support Auto-Allocate activities?** Yes.
* **Are returning visitors automatically reallocated to high-performing experiences?** No. Only new visitors are automatically allocated. Returning visitors continue to see their original experience to protect the validity of the A/B test.
* **When does Auto-Allocate start allocating traffic?** The algorithm starts working after all experiences in the activity have a minimum of 1,000 visitors and 50 conversions.
* **Are losing experiences shown at all?** Yes. The multi-armed bandit ensures that at least 20% of traffic is reserved to explore changing patterns or conversion rates across all experiences.
* **What happens when an activity has only two experiences?** Both experiences get equal traffic until Target finds a winning experience with 75% confidence. Then two-thirds of the traffic is allocated to the winner and one-third to the loser. When an experience reaches 95% confidence, 90% of traffic is allocated to the winner and 10% to the loser.

**Examples:**

* Four experiences (A, B, C, and D): in the warm-up round each experience gets 25% of traffic. In rounds 1 to 4, two experiences are allocated 40% each and each of the four experiences gets 5% from the 20% random allocation. When experience C is the clear winner, the algorithm serves 80% of traffic to C, while 20% of traffic continues to be served randomly to all experiences (A, B, C, and D). In total, C gets 85% of traffic.

**Related pages:**

* To create an Auto-Allocate activity: Create an Auto-Allocate activity (c-activities/automated-traffic-allocation/create-auto-allocate-activity.md)
* When you want to characterize the performance of all experiences before optimizing your site: A/B Test (c-activities/t-test-ab/test-ab.md)
* When you want optimization algorithms of the highest complexity, such as machine-learning models: Automated Personalization (c-activities/t-automated-personalization/automated-personalization.md)
* For A4T support: A4T support for Auto-Allocate and Auto-Target activities (c-integrating-target-with-mac/a4t/a4t-at-aa.md)
* To estimate how long the test runs: Sample Size Calculator (c-activities/t-test-ab/sample-size-determination.md)

**Personas:**

* **marketer:** Can create an Auto-Allocate activity with the three-step guided workflow of an A/B activity by choosing the Auto-Allocate to best experience option on the Targeting page (step 2). Can use it to identify a winner among two or more experiences and automatically reallocate more traffic to the winner while the test continues to run and learn. Can see a badge on the winning activity's page and in the Activity list. Can choose between Auto-Allocate, A/B Test, and Automated Personalization according to a goal. Can set the counting method of the goal metric to count only once per entrant to mitigate the effect of frequent return visitors. The page states that after activation, switching the Traffic Allocation mode to Manual, changing the goal metric type, and changing options in the Advanced Settings panel are not allowed. The page also states that only the Increment Count and Keep User in Activity advanced metric setting is supported. Where: "Caveats".

**Onboarding:**

* **Level:** Intermediate, Experienced
* **First minimal step:** Create an Auto-Allocate activity by choosing the Auto-Allocate to best experience option on the Targeting page (step 2) of the three-step guided workflow of an A/B activity.
* **Success check:** A badge displays on the winning activity's page and in the Activity list. The winner is labeled when the confidence interval of the experience with the highest conversion rate does not overlap with the confidence interval of any other experience.
* **Next:** To see the steps for creating an Auto-Allocate activity: Create an Auto-Allocate activity (c-activities/automated-traffic-allocation/create-auto-allocate-activity.md)

+++

<!-- ai-section-version: 1 | source-hash: 73926013 -->
