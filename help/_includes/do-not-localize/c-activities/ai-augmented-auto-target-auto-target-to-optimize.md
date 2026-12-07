---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** An Auto-Target activity in Adobe Target uses machine learning to serve the most tailored experience to each visitor, and the page explains how it works, how to choose the traffic allocation, and how it compares with Automated Personalization.

**Intents:**

* Understand how an Auto-Target activity selects an experience for each visitor.
* Choose a traffic allocation between control and personalized experiences.
* Compare Auto-Target and Automated Personalization.
* Estimate the traffic an Auto-Target activity needs.
* Find where to choose the Auto-Target for personalized experiences option when creating an A/B activity.

**Glossary:**

* **Auto-Target** *(product-specific)*: an activity type that uses advanced machine learning to select from multiple high-performing, marketer-defined experiences, based on the individual customer profile and the behavior of previous visitors with similar profiles.
* **Automated Personalization** *(product-specific)*: an activity type that shares the same algorithm and data as Auto-Target, in which individual offers are automatically combined to form an experience.
* **Random Forest** *(product-specific)*: a machine learning approach, an ensemble classification or regression method that works by constructing many decision trees based on visitor and visit attributes. Within Target, it determines which experience is expected to have the highest likelihood of conversion (or highest revenue per visit) for each specific visitor.
* **Multi-armed bandit**: an approach to optimization that balances exploratory learning and exploitation of that learning.
* **Thompson Sampling**: a method whose goal is to determine which experience is the best overall (non-personalized), while minimizing the "cost" of finding that experience. It always picks a winner, even if there is no statistical difference between two experiences.
* **Control group**: part of the activity traffic that Auto-Target reserves by default to measure lift. Visitors in the control group are served a random experience in the activity.
* **Always-on mode**: the way Auto-Target can run perpetually to provide lift, because it adapts to changes in visitor behavior.
* **Evaluate Personalization Algorithm (50/50)**, **Maximize Personalization Traffic (90/10)** and **Custom Allocation**: the three options of the Custom Allocation drop-down list.
* **Random experience**: an option for the control, as an alternative to selecting a specific experience as control.

**Guardrails:**

* You cannot switch a specific activity from Auto-Target to Automated Personalization, or the opposite way.
* You cannot switch from Manual traffic allocation (traditional A/B Test) to Auto-Target, or the opposite way, after an activity is saved as a draft.
* You cannot decrease the control group to less than 10%.
* Use a minimum of two experiences.
* Traffic requirements, given as rules of thumb for Auto-Target:
  * When Conversion is the success metric: 1,000 visits and at least 50 conversions per day per experience. In addition, the activity must have at least 7,000 visits and 350 conversions.
  * When Revenue per Visit is the success metric: 1,000 visits and at least 50 conversions per day per experience. In addition, the activity must have at least 1,000 conversions per experience.

**Prerequisites and permissions:**

* Auto-Target is available as part of the Target Premium solution. The feature is not available in Target Standard without a Target Premium license.

**Terminology:**

* Canonical name: Auto-Target (activity type), chosen with the option Auto-Target for personalized experiences on the Targeting page (step 2) of the A/B activity workflow.
* Acronyms used on the page: A4T = Analytics for Target.
* Do not confuse: "Auto-Target" ≠ "Automated Personalization" (in Auto-Target you define the entire experience; in Automated Personalization, individual offers are automatically combined to form an experience).
* Do not confuse: Manual traffic allocation (traditional A/B Test) ≠ Auto-Target.

**FAQ:**

* **How does Auto-Target choose an experience?** It serves the most tailored experience to each visitor based on the individual customer profile and the behavior of previous visitors with similar profiles, using a Random Forest algorithm.
* **When is a visitor eligible for a new experience?** A visitor is eligible for a new experience at the end of an existing session. The exception is a visitor in the control group, who keeps the experience assigned on the first visit.
* **How often are the models rebuilt?** The underlying models are rebuilt every 24 hours using the latest visitor behavior data.
* **What happens if the algorithm cannot determine winning experiences for individuals?** It automatically switches to showing the overall best-performing experience, found using Thompson Sampling, while it continues to look for personalized winners.
* **Can I switch an Auto-Target activity to Automated Personalization?** No. You cannot switch a specific activity from Auto-Target to Automated Personalization, or the opposite way.
* **Do I need to add audiences to the model?** No. Target automatically uses all Adobe Experience Cloud shared audiences to build the personalization models, and you do not have to do anything specific to add audiences.

**Related pages:**

* To learn what Target Premium includes: Target Premium (c-intro/intro.md)
* For A4T support of Auto-Target activities: A4T support for Auto-Allocate and Auto-Target activities (c-integrating-target-with-mac/a4t/a4t-at-aa.md)
* To create an A/B activity with the three-step guided workflow: create an A/B activity (c-activities/t-test-ab/t-test-create-ab/test-create-ab.md)
* For the steps to create an Auto-Target activity: Create an Auto-Target activity (c-activities/auto-target/create-auto-target.md)
* For the Random Forest algorithm: Random Forest Algorithm (c-activities/t-automated-personalization/algo-random-forest.md)
* For ways to input data for Auto-Target and Automated Personalization models: Uploading Data For Target Personalization Algorithms (c-activities/t-automated-personalization/uploading-data-for-the-target-personalization-algorithms.md)
* For the data that the personalization algorithms automatically collect: Data Collection for Target Personalization Algorithms (c-activities/t-automated-personalization/ap-data.md)
* To select a specific experience to use as control: select a specific experience to use as control (c-activities/t-automated-personalization/experience-as-control.md)
* For QA links: QA links (c-activities/c-activity-qa/activity-qa.md)
* For using Experience Cloud Audiences with Target: Experience Cloud Audiences (c-integrating-target-with-mac/mmp.md)
* For reporting: Reporting and Auto-Target (c-activities/auto-target/reporting-and-auto-target.md)

**Personas:**

* **marketer:** Can choose the Auto-Target for personalized experiences option on the Targeting page (step 2) of the A/B activity workflow. Can pick Evaluate Personalization Algorithm (50/50), Maximize Personalization Traffic (90/10) or Custom Allocation as the traffic allocation, and can select a specific experience as control or use the Random experience option. The page states that you cannot decrease the control group to less than 10% and that you use a minimum of two experiences. Where: "Determine the traffic allocation".

**Onboarding:**

* **Level:** Intermediate
* **First minimal step:** Create an A/B activity with the three-step guided workflow and choose the Auto-Target for personalized experiences option on the Targeting page (step 2).
* **Next:** For the steps to create an Auto-Target activity: Create an Auto-Target activity (c-activities/auto-target/create-auto-target.md); For reporting: Reporting and Auto-Target (c-activities/auto-target/reporting-and-auto-target.md)

+++

<!-- ai-section-version: 1 | source-hash: 0ddda7b2 -->
