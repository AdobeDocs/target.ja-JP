---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** Compares the Adobe Target activity types (Manual A/B Test, Auto-Allocate, Auto-Target, Automated Personalization (AP), Multivariate Test (MVT) and Experience Targeting (XT)): what each one does, why and when to use it, which marketer it suits, its statistical details, and its benefits and considerations.

**Intents:**

* Identify what each Target activity type does.
* Decide why to use a given activity type.
* Determine which kind of marketer should use each activity type.
* Understand the statistical approach of each activity type.
* Weigh the benefits and considerations of each activity type before choosing one.

**Glossary:**

* **Manual A/B Test** *(product-specific)*: Compares two or more experiences to see which experience best improves conversions throughout a pre-specified test period.
* **Auto-Allocate** *(product-specific)*: Identifies a winner among two or more experiences, and then redirects traffic to the winning experience, increasing conversion as the test runs and learns.
* **Auto-Target** *(product-specific)*: Uses advanced machine learning to personalize content and drive conversions by identifying multiple high-performing, marketer-defined experiences, and then serving the most tailored experience to visitors based on their individual customer profiles and past behaviors of similar visitors.
* **Automated Personalization** *(product-specific)*: Uses advanced machine learning to personalize content and drive conversions by combining specific offers or messages, and then matching different offer variations to visitors, based on their individual customer profiles.
* **Multivariate Test** *(product-specific)*: Compares combinations of offers among elements on a page to see which combination of offers performs the best for a specific audience. Also, identifies which element of the page best improves conversions throughout a pre-specified test period.
* **Experience Targeting** *(product-specific)*: Delivers content to a specific audience based on a set of marketer-defined rules and criteria.

**Guardrails:**

* In an A/B Test, looking at the test results before the sample size is reached risks relying on inaccurate results.
* Auto-Allocate works with only one advanced metric setting, which is "Increment Count and Keep User in Activity."
* Auto-Allocate identifies the winner but does not differentiate among the losers.
* Auto-Target: when you change the content of your offers often or frequently, the algorithm needs enough time after each change to exploit what it learns and to deliver that content to the right visitors.
* Automated Personalization: when you combine multiple offers, a combinatorial explosion occurs, resulting in the need for a significant amount of traffic. The algorithm accounts for many factors and therefore requires the most amount of traffic.
* Automated Personalization cannot consume reports in Analytics for Target (A4T).
* Multivariate Test: all experiments are fully factorial, so too many changing elements at once can quickly add up to many possible combinations that must be tested. Even a site with fairly high traffic might have trouble completing a test with more than 25 combinations in a feasible amount of time.
* Experience Targeting does not allow you to control the percentage split of an experience across multiple audiences.

**Prerequisites and permissions:**

* Including recommendations inside A/B Test, Auto-Allocate, Auto-Target and Experience Targeting (XT) activities requires a Target Premium license.

**Terminology:**

* Canonical names: Manual A/B Test, Auto-Allocate, Auto-Target, Automated Personalization, Multivariate Test, Experience Targeting.
* Variants: "A/B Test" = "A/B test" = "A/B testing" = "Manual A/B Test"; "Multivariate Test" = "Multivariate Testing".
* Acronym: AP (Automated Personalization)
* Acronym: MVT (Multivariate Test, also written Multivariate Testing)
* Acronym: XT (Experience Targeting)
* Acronym: A4T (Analytics for Target)
* Do not confuse: "A/B Test" ≠ "Auto-Allocate". In an A/B Test, the traffic distribution remains fixed even after you recognize that some experiences are outperforming others. Auto-Allocate pushes more traffic to the highest performing experience, so you can realize the benefit of the winning experience earlier than the end of the test period.

**FAQ:**

* **Which marketer should use Auto-Allocate?** A marketer who has a short time frame, must identify the best experience and deliver quickly, and wants to be able to "peek" at results as the test runs.
* **Which marketer should use a Manual A/B Test?** A marketer who is knowledgeable in stats and has the time to wait until the end of the test period to analyze results.
* **Which marketer should use a Multivariate Test?** A marketer who is knowledgeable in stats, has one or more offers, and wants to analyze conversion trends relating to page element interactions.
* **Can you peek at the results of an A/B Test?** If you look at the test results before the sample size is reached, you risk relying on inaccurate results, so you cannot "peek" earlier.
* **Can you include recommendations inside activities?** Yes, inside A/B Test, Auto-Allocate, Auto-Target and Experience Targeting (XT) activities, and this functionality requires a Target Premium license.
* **Does Automated Personalization use the same machine learning algorithms as Auto-Target?** Yes, Automated Personalization uses the same machine learning algorithms as Auto-Target.

**Examples:**

* Experience Targeting: if you ran an A/B test where the challenger did not outperform the control, but the results indicate that a specific segment of visitors converted four times more with the challenger than they did with the control, you can use Experience Targeting to direct the challenger experience to that particular segment.

**Best practices:**

* Auto-Allocate: if you must know how each experience performed, A/B testing is preferable.
* Auto-Allocate: if you do not want to count repeat conversions, you should use A/B testing instead.

**Related pages:**

* Recommendations activities, which this page does not cover: Recommendations activities (c-recommendations/recommendations.md)
* Including recommendations inside A/B Test, Auto-Allocate, Auto-Target and Experience Targeting (XT) activities: Recommendations as an offer (c-recommendations/recommendations-as-an-offer.md)
* License required to include recommendations inside those activities: Target Premium license (c-intro/intro.md)
* More information about the Manual A/B Test activity type: A/B Test (c-activities/t-test-ab/test-ab.md)
* More information about the Auto-Allocate activity type: Auto-Allocate (c-activities/automated-traffic-allocation/automated-traffic-allocation.md)
* More information about the Auto-Target activity type: Auto-Target For Personalized Experiences (c-activities/auto-target/auto-target-to-optimize.md)
* More information about the Automated Personalization activity type: Automated Personalization (c-activities/t-automated-personalization/automated-personalization.md)
* More information about the Multivariate Test activity type: Multivariate Test (c-activities/c-multivariate-testing/multivariate-testing.md)
* More information about the Experience Targeting activity type: Experience Targeting (c-activities/t-experience-target/experience-target.md)
* Best practices for A/B Test activities: How long should you run an A/B Test (c-activities/t-test-ab/sample-size-determination.md)
* Best practices for A/B Test activities: Ten common A/B testing pitfalls and how to avoid them (c-activities/t-test-ab/common-ab-testing-pitfalls.md)
* Reports that Automated Personalization cannot consume: Analytics for Target (c-integrating-target-with-mac/a4t/a4t.md)

**Personas:**

* **marketer:** Can compare the benefits and considerations of the Target activity types: Manual A/B Test, Auto-Allocate, Auto-Target, Automated Personalization, Multivariate Testing and Experience Targeting. The page states that Auto-Allocate works with only one advanced metric setting, "Increment Count and Keep User in Activity." Where: "Benefits and considerations".

**Onboarding:**

* **Level:** Beginner
* **First minimal step:** Download the interactive Adobe Target Activities Guide PDF.
* **Next:** More information about the Manual A/B Test activity type: A/B Test (c-activities/t-test-ab/test-ab.md); More information about the Auto-Allocate activity type: Auto-Allocate (c-activities/automated-traffic-allocation/automated-traffic-allocation.md)

+++

<!-- ai-section-version: 1 | source-hash: ab07a68a -->
