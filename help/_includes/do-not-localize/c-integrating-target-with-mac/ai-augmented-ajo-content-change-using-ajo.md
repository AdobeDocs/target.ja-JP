---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** This use case shows how to perform A/B testing content changes in Adobe Journey Optimizer, instead of in Adobe Target, by creating a campaign, choosing Web in the Action section, and adding a content experiment, changing an image and personalizing text with the "first name" profile attribute.

**Intents:**

* Perform A/B testing, a familiar task in Adobe Target, using Journey Optimizer instead of Adobe Target.
* Create a campaign, choose Web in the Action section, and select or create a web configuration.
* Create a content experiment and add a treatment.
* Change the hero image of a web page in the Journey Optimizer web designer.
* Personalize text with users' first names using the "first name" profile attribute.
* View the reports of the campaign.

**Glossary:**

* **Web configuration** (also channel surface): a configuration defined by a system administrator that contains all the technical parameters for sending the message, such as header parameter, subdomain, mobile apps, and so forth. *(product-specific)*
* **Content experiment**: lets you vary the message content, subject, or sender to define multiple treatments and to determine the best combination for your audiences. *(product-specific)*
* **Treatment A** and **Treatment B**: the treatments of the A/B test in this use case, where Treatment A is kept unchanged to use the original experience as the first experience, and the changes are made in Treatment B.

**Guardrails:**

* Two or more experiments are needed for A/B testing.

**Terminology:**

* Canonical name: Adobe Journey Optimizer (short form: Journey Optimizer)
* Acronym: AJO (Adobe Journey Optimizer)
* Synonyms: "web configuration" = "channel surface"

**FAQ:**

* How many experiments are needed for A/B testing? Two or more experiments are needed, and the existing home page can be used as the first experiment.
* What is a web configuration? A web configuration, or channel surface, is a configuration defined by a system administrator that contains all the technical parameters for sending the message.
* How are users' first names added to the text? Click the text that you want to personalize, click Add Personalization, then add the "first name" profile attribute.
* How are the reports displayed? Click the Reports button, then click View all time report or View last 24hrs report.

**Examples:**

* An apparel company increased conversions by testing various images and personalizing campaign landing pages with users' first names in the call-to-action text.
* An e-commerce company found that its Gold loyalty members had higher conversion rates by testing various product descriptions and images on a campaign landing page, leading to increased sales.
* For the use case of the page, you can activate the campaign for All Visitors (the default) and leave the distribution at 50% for each experiment.

**Related pages:**

* A/B testing with an A/B Test activity in Adobe Target, a familiar task this use case performs in Journey Optimizer instead: A/B Test activity (c-activities/t-test-ab/test-ab.md)

**Personas:**

* **marketer:** Can create a Scheduled - Marketing campaign in Journey Optimizer, choose Web in the Action section, and select Create Experiment to create an experiment, then Add Treatment and Create. For this use case, can keep Treatment A unchanged and, in Treatment B, change the hero image with Choose Image and Use This Image. Can personalize text with the first name profile attribute using Add Personalization, then select Review to Activate and Activate. The page states that two or more experiments are needed for A/B testing. Where: "Steps".

**Onboarding:**

* **Level:** Intermediate
* **First minimal step:** In Journey Optimizer, select Campaigns in the left rail to display the Campaigns page.

+++

<!-- ai-section-version: 1 | source-hash: a396db35 -->
