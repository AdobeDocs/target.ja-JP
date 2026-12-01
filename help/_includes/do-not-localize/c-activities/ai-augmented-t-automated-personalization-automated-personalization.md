---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** Automated Personalization (AP) activities in Adobe Target combine offers or messages and use advanced machine learning to match different offer variations to each visitor based on their individual customer profile.

**Intents:**

* Understand what an Automated Personalization activity does and who it is available to.
* Understand how the Random Forest algorithm determines which experience each visitor sees.
* Understand how Automated Personalization adapts to changes in visitor behavior.
* Understand which goal metric the model optimizes.
* Understand how Target collects data and uses audiences to build the personalization models.

**Glossary:**

* Multi-armed bandit: an approach to optimization that balances exploratory learning and exploitation of that learning.
* Random Forest: a leading machine-learning approach; in data-science terms, an ensemble classification or regression method that works by constructing many decision trees based on visitor and visit attributes.
* Thompson Sampling: its goal is to determine which experience is the best overall (non-personalized) while minimizing the "cost" of finding that experience; it always picks a winner, even if there is no statistical difference between two experiences.

**Applicability:**

* Applies: Target Premium solution.
* Does not apply: Target Standard without a Target Premium license.

**Terminology:**

* Canonical name: Automated Personalization — Acronym: AP (Automated Personalization)
* Variant: "always-on" is sometimes used to refer to running an Automated Personalization activity without a set end date.

**FAQ:**

* Which Target solution includes Automated Personalization? It is available as part of the Target Premium solution, and it is not available in Target Standard without a Target Premium license.
* Which algorithm does Automated Personalization use to personalize? It uses a Random Forest algorithm.
* Can an Automated Personalization activity run without a set end date? Yes, because it adapts to changes in visitor behavior, so it can run without a set end date to provide ongoing lift and personalization.
* How often are the underlying models rebuilt? The underlying models are rebuilt every 24 hours using the latest visitor behavior data.
* What does Automated Personalization show when it cannot determine winning experiences for individual visitors? It shows the overall best-performing experience, found using Thompson Sampling, while it continues to look for personalized winners.
* Do I need to add Experience Cloud audiences to the model? No, because Target automatically uses all Adobe Experience Cloud shared audiences, so you do not need to do anything specific to add audiences to the model.

**Examples:**

* To illustrate how Random Forest determines which experience is expected to have the highest likelihood of conversion for each specific visitor: visitors who use Chrome, are gold loyalty members, and access your site on Tuesdays might be more likely to convert with Experience A, and visitors from New York might be more likely to convert with Experience B.

**Related pages:**

* For more information about Target Premium: Target Premium (c-intro/intro.md)
* For how Automated Personalization differs from Auto-Target: Auto-Target (c-activities/auto-target/auto-target-to-optimize.md)
* For more information about Random Forest in Target: Random Forest Algorithm (c-activities/t-automated-personalization/algo-random-forest.md)
* For the attributes used in Auto-Target and Automated Personalization: Automated Personalization Data Collection (c-activities/t-automated-personalization/ap-data.md)
* For Adobe Experience Cloud shared audiences used by Target: Experience Cloud Audiences (c-integrating-target-with-mac/mmp.md)

**Personas:**

* **marketer:** Can upload custom data, such as CRM information or customer-churn propensity scores, using mbox parameters, profile parameters, or server-side APIs for profile update. The page states that the model continually optimizes a single goal metric, which can be conversion-based or revenue-based (Revenue per Visit). Where: "How the personalization model works".

**Onboarding:**

* **Level:** Beginner, Intermediate
* **First minimal step:** Implement one file on your site, then point and click any content and visually create additional content options for that area using the Visual Experience Composer.
* **Next:** See how Automated Personalization differs from Auto-Target: Auto-Target (c-activities/auto-target/auto-target-to-optimize.md); Learn more about Random Forest in Target: Random Forest Algorithm (c-activities/t-automated-personalization/algo-random-forest.md)

+++

<!-- ai-section-version: 1 | source-hash: 0f44759b -->
