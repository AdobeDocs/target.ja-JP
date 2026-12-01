---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** Explains how Target uses the Random Forest algorithm, built from decision trees, to create the personalization models of Automated Personalization (AP) and Auto-Target activities.

**Intents:**
* Understand what a decision tree is and how it splits visit data into groups.
* Understand how Random Forest overcomes the over-fitting of an individual decision tree.
* Understand the steps Target follows to build, validate and push a Random Forest model to production.
* Understand when a model becomes valid and when visits start to become personalized.
* Understand how Target prepares categorical and numeric features before the personalization algorithm uses them.
* Understand how the multi-armed bandit balances learning and personalizing.

**Glossary:**
* **Random Forest** *(product-specific)*: the main personalization algorithm used in both Automated Personalization and Auto-Target activities. It is a classification or regression method that operates by constructing a multitude of decision trees when it is being trained. A random forest is a collection of hundreds of decision trees that are built slightly differently on the same data set and that "vote" together to yield a better model than an individual tree.
* **Ensemble method**: a method where multiple models are created from the same data set and then intelligently combined.
* **Decision tree**: a tool that breaks down all the visit data that a system can learn from into groups. Visits within each group are as similar as possible with regard to the goal metric, and visits across groups are as different as possible.
* **Leaf**: a group into which a decision tree splits the visit data (the page also calls these "groups").
* **Bagging**: randomly selecting a subset of visit records with replacement to build the trees of a random forest.
* **Feature transformation**: the preparation of the data collected in the training records for use by the personalization models, before the data goes through the personalization algorithm.
* **Categorical feature**: a feature that cannot be counted but can be sorted into different groups, such as country, gender, or zip code.
* **Numeric feature**: a feature that can be measured or counted, such as age or income.
* **Area Under the Curve (AUC)**: the measure on which models are validated, to ensure that each model is good at predicting the behavior of visitors before it is used in the activity.
* **Multi-armed bandit**: the approach Target uses to ensure that the model always "spends" a small fraction of traffic to continue to learn throughout the life of the activity and to prevent over-exploitation of previously learned trends.
* **Epsilon (ε) greedy algorithm**: the current multi-armed algorithm. With probability 1 - ε, the best arm is chosen. With probability ε, any other arm is randomly chosen.

**Terminology:**
* Canonical name: Random Forest algorithm
* Acronym: AP (Automated Personalization)
* Acronym: AUC (Area Under the Curve)
* Acronym: MECE (Mutually Exclusive Collectively Exhaustive)
* Variants: "leaves" = "groups" (of a decision tree); "feature" = "attribute"

**FAQ:**
* What is the main personalization algorithm used in Automated Personalization and Auto-Target activities? It is Random Forest.
* Why does Target use a random forest instead of a single decision tree? An individual decision tree can "over-fit" the data and poorly predict future data, while a random forest is a collection of hundreds of decision trees that "vote" together to yield a better model than an individual tree.
* How many models does Target build? Generally, one model is built per experience in an Auto-Target activity or per offer in an Automated Personalization activity.
* Why are visitors randomly shown different experiences or offers when an activity first starts? The models must be trained on randomly served visits before they can be used for prediction, so even the visitors who are in the personalized group are randomly shown different experiences or offers until the personalization algorithms are ready.
* How do I know that a model is valid for an experience or offer? The clock icon to the left of the experience or offer name changes to a green checkbox, and when there are valid models for at least two experiences or offers, some visits start to become personalized.
* Why does Target keep serving random experiences or offers after the models are built? The multi-armed bandit ensures that the model always "spends" a small fraction of traffic to continue to learn throughout the life of the activity and to prevent over-exploitation of previously learned trends.

**Personas:**

* **marketer:** Can recognize that a model is valid for an experience or offer when the clock icon to the left of its name changes to a green checkbox. Can see that some visits start to become personalized when there are valid models for at least two experiences or offers. Can note that, generally, one model is built per experience in an Auto-Target activity or per offer in an Automated Personalization activity. The page states that, when an activity first starts, even the visitors who are in the personalized group are randomly shown different experiences or offers until the personalization algorithms are ready. Where: "FAQ".

**Onboarding:**

* **Level:** Experienced
* **First minimal step:** Check the icon to the left of an experience or offer name to see whether its model is valid.
* **Success check:** The clock icon changes to a green checkbox when a model is valid, and some visits start to become personalized when there are valid models for at least two experiences or offers.

+++

<!-- ai-section-version: 1 | source-hash: 3d6fedea -->
