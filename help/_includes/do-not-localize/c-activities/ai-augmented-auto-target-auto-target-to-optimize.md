---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** An Auto-Target activity in Adobe Target uses machine learning to serve each visitor the most tailored of several marketer-defined experiences, and this page explains how it works, how to choose the traffic allocation, and how it compares with Automated Personalization.

**Intents:**

* Understand how an Auto-Target activity selects the experience for each visitor.
* Choose the traffic allocation between control and personalized experiences.
* Compare Auto-Target and Automated Personalization.
* Estimate the traffic that Auto-Target needs to build its models.
* Identify the considerations that apply before building an Auto-Target activity.

**Glossary:**

* **Auto-Target** *(product-specific)*: an activity type that uses advanced machine learning to select from multiple high-performing, marketer-defined experiences. It serves the most tailored experience to each visitor based on the individual customer profile and the behavior of previous visitors with similar profiles.
* **Automated Personalization** *(product-specific)*: an activity type in which individual offers are automatically combined to form an experience.
* **Control group** *(product-specific)*: the part of the activity traffic that Auto-Target reserves by default to measure lift. Visitors in the control group are served a random experience in the activity.
* **Multi-armed bandit**: an approach to optimization that balances exploratory learning and exploitation of that learning.
* **Random Forest**: a leading machine learning approach. It is an ensemble classification, or regression method, that works by constructing many decision trees based on visitor and visit attributes. Within Target, it is used to determine which experience is expected to have the highest likelihood of conversion (or highest revenue per visit) for each specific visitor.
* **Thompson Sampling**: an approach whose goal is to determine which experience is the best overall (non-personalized), while minimizing the "cost" of finding that experience. It always picks a winner, even if there is no statistical difference between two experiences.
* **Evaluate Personalization Algorithm (50/50)** *(product-specific)*: a Custom Allocation drop-down list option that uses a 50/50 percent split of visitors between the control and the targeted algorithm, to test the algorithm.
* **Maximize Personalization Traffic (90/10)** *(product-specific)*: a Custom Allocation drop-down list option that puts 10% of the visitors into the control, to create an "always on" activity.
* **Custom Allocation** *(product-specific)*: an option of the Custom Allocation drop-down list that lets you manually split the percentage as desired.

**Guardrails:**

* You cannot switch a specific activity from Auto-Target to Automated Personalization, or the opposite way.
* You cannot switch from Manual traffic allocation (traditional A/B Test) to Auto-Target, or the opposite way, after an activity is saved as a draft.
* You cannot decrease the control group to less than 10%.
* Use a minimum of two experiences.
* Rules of thumb for the traffic requirements of Auto-Target:
  * When Conversion is your success metric: 1,000 visits and at least 50 conversions per day per experience. In addition, the activity must have at least 7,000 visits and 350 conversions.
  * When Revenue per Visit is your success metric: 1,000 visits and at least 50 conversions per day per experience. In addition, the activity must have at least 1,000 conversions per experience.

**Prerequisites and permissions:**

* Auto-Target is available as part of the Target Premium solution. It is not available in Target Standard without a Target Premium license.

**Applicability:**

* Applies: Analytics for Target (A4T) supports Auto-Target activities.

**Terminology:**

* Canonical name: Auto-Target
* Variant: "always-on" mode (the method of running Auto-Target perpetually to provide lift, sometimes referred to this way)
* Acronym: A4T (Analytics for Target)
* Acronym: VEC (Visual Experience Composer)

**FAQ:**

* **Which activity option do I choose to use Auto-Target?** When you create an A/B activity with the three-step guided workflow, choose the Auto-Target for personalized experiences option on the Targeting page (step 2).
* **How does an Auto-Target activity differ from an A/B activity?** In an A/B activity the objective is to find a single winner and the experience allocation for a given visitor is sticky. Auto-Target automatically determines the best experience for a given visitor and optimizes the specified business goal over each visit.
* **Can an Auto-Target activity run perpetually?** Yes. Auto-Target can adapt to changes in visitor behavior, so it can run perpetually to provide lift.
* **How often are the Auto-Target models rebuilt?** The underlying models are rebuilt every 24 hours using the latest visitor behavior data.
* **What happens when the algorithm cannot determine winning experiences for individuals?** It automatically switches to showing the overall best-performing experience, found using Thompson Sampling, while it continues to look for personalized winners.
* **Which environments does Auto-Target consider?** One model, which identifies the performance of the personalized strategy versus randomly served traffic versus sending all traffic to the overall winning experience, considers hits and conversions in the default environment only. A second set of models is built for each modeling group (AP) or experience (AT). For each of these models, hits and conversions across all environments are considered. Requests are served with the same model, regardless of environment.

**Examples:**

* Two offers per location and two locations: in an Automated Personalization activity there are four (2 × 2 = 4) total experiences (with no exclusions). In Auto-Target, experience 1 can include offer 1 in location 1 and offer 2 in location 2, and experience 2 can include offer 2 in location 1 and offer 1 in location 2. This example shows that Auto-Target allows multiple changes within one experience, so you can reduce the total number of experiences in your activity.

**Best practices:**

* Keep Auto-Target and Automated Personalization activities to 4–6 locations with 4–6 offers per location (best practice). Larger configurations are not recommended.
* Determine the traffic allocation goal before you make your activity live (best practice).
* Evaluate Personalization Algorithm (50/50) is suggested for use with "random experiences" as your control.
* Maximize Personalization Traffic (90/10) is the recommended traffic split when using a specific experience as the control, no matter your goal. The best practice is a 10% - 30% Control / 70% - 90% Personalized Experience split.
* With Custom Allocation, if you are unsure, follow the suggestions for either of the other two options.
* The plurality of traffic should come from the default environment, to ensure that the identified overall winning experience is consistent with real-world behavior.
* Consider Auto-Target instead of Automated Personalization when you want to define the entire experience, use the full set of Visual Experience Composer features, or make structural changes to your page.

**Related pages:**

* Learn about Analytics for Target support for Auto-Target activities: A4T support for Auto-Allocate and Auto-Target activities (c-integrating-target-with-mac/a4t/a4t-at-aa.md)
* Learn more about Target Premium and the advanced features its license provides: Target Premium (c-intro/intro.md)
* Create an A/B activity with the three-step guided workflow: create an A/B activity (c-activities/t-test-ab/t-test-create-ab/test-create-ab.md)
* See the steps to create an Auto-Target activity: Create an Auto-Target activity (c-activities/auto-target/create-auto-target.md)
* Learn about the data and algorithms underlying Auto-Target and Automated Personalization: Random Forest Algorithm (c-activities/t-automated-personalization/algo-random-forest.md)
* Learn how to input data for Auto-Target and Automated Personalization models: Uploading Data For Target Personalization Algorithms (c-activities/t-automated-personalization/uploading-data-for-the-target-personalization-algorithms.md)
* Learn about the data that the personalization algorithms automatically collect: Data Collection for Target Personalization Algorithms (c-activities/t-automated-personalization/ap-data.md)
* Use a specific experience as control: select a specific experience to use as control (c-activities/t-automated-personalization/experience-as-control.md)
* Use QA links with Auto-Target: QA links (c-activities/c-activity-qa/activity-qa.md)
* Use Experience Cloud shared audiences with Target: Experience Cloud Audiences (c-integrating-target-with-mac/mmp.md)
* Learn about reporting for Auto-Target: Reporting and Auto-Target (c-activities/auto-target/reporting-and-auto-target.md)

**Personas:**

* **marketer:** Can choose Evaluate Personalization Algorithm (50/50), Maximize Personalization Traffic (90/10) or Custom Allocation, adjust the Control percentage, and use the Random experience option. The page states that the control group cannot be decreased to less than 10%. Where: "Determine the traffic allocation".

**Onboarding:**

* **Level:** Intermediate
* **First minimal step:** When you create an A/B activity with the three-step guided workflow, choose the Auto-Target for personalized experiences option on the Targeting page (step 2).
* **Next:** To see the steps to create an Auto-Target activity: Create an Auto-Target activity (c-activities/auto-target/create-auto-target.md); For more information about reporting: Reporting and Auto-Target (c-activities/auto-target/reporting-and-auto-target.md)

+++

<!-- ai-section-version: 1 | source-hash: 2474249b -->
