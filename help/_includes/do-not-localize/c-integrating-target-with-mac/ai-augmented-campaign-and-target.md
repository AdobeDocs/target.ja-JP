---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** The page explains how Adobe Target and Adobe Campaign work together to optimize email content, including the limitations and the steps to include a Target offer in an email.

**Intents:**

* Understand how the Target and Adobe Campaign integration works when the customer opens the email.
* Identify which part of the integration is set up in Target and which part is set up in Campaign.
* Identify the limitations of the integration.
* Identify what to set up in Target before using Adobe Campaign to set up the targeted email offers.
* Include a Target offer in an Adobe Campaign email as a dynamic image served by Adobe Target.

**Glossary:**

* **Redirect offer** *(product-specific)*: An offer created in Target.
* **Rawbox** *(product-specific)*: One of the two items of the Target part of the integration, together with the experience. The page asks you to specify the location (rawbox) when you include an offer in an email.
* **Dynamic image served by Adobe Target** *(product-specific)*: The way a Target offer is included in an email in Adobe Campaign. The page states that the content consists of a static image supported by all browsers.
* **Data that Target can track:** Target can track the user agent, the IP address, the geographical location, the segment associated with the visitor's ID in Target (subject to legal approval) and data from Campaign Datamart. Target tracks the reaction to the offer at the audience or session level, and that data is available in Target reports.

**Guardrails:**

* Content cannot be personalized, because only an image can be used.
* Tracking is not consolidated in Adobe Campaign.
* There is no unified user experience.

**Prerequisites and permissions:**

* Two or more Target redirect offers, set up in Target before Adobe Campaign is used to set up the targeted email offers.
* A Target activity with an experience for each offer and the desired success metric, set up in Target before Adobe Campaign is used to set up the targeted email offers.
* The Target activity started before the Campaign portion of the integration is set up.

**Terminology:**

* Canonical name: Adobe Target. Variant: Target.
* Canonical name: Adobe Campaign. Variant: Campaign.
* Spellings used on the page: "rawbox" and "raw box".

**FAQ:**

* **When does the integration take place?** It takes place when the email is opened. When the customer opens the email, a call is made to Target and a dynamic version of the content appears.
* **What does the content consist of?** The content consists of a static image supported by all browsers.
* **Can the content be personalized?** No. The page lists, as a limitation, that content cannot be personalized because only an image can be used.
* **Where can I see how recipients react to the offer?** Target tracks the reaction to the offer at the audience or session level, and that data is available in Target reports.
* **What do I set up in Target before using Adobe Campaign?** Two or more Target redirect offers, and a Target activity with an experience for each offer and the desired success metric. Start the activity in Target before setting up the Campaign portion of the integration.
* **Which solution is used to set up which part of the integration?** Target is used to set up the raw box and the experience, and Campaign is used to set up the delivery.

**Examples:**

* Different offers can be displayed for male and female recipients.

**Related pages:**

* Important security notice when using a rawbox and Target: Create allowlists that specify hosts that are authorized to send mbox calls to Target (administrating-target/hosts.md)
* Setting up the Target redirect offers: Create redirect offer (c-experiences/c-manage-content/offer-redirect.md)
* Setting up the Target activity with an experience for each offer: Redirect to a URL (c-experiences/c-visual-experience-composer/redirect-offer.md)
* Setting the desired success metric of the Target activity: success metric (c-activities/r-success-metrics/success-metrics.md)

**Personas:**

* **marketer:** Can include a Target offer in an Adobe Campaign email as a dynamic image served by Adobe Target. Can create the email and select the default image from the shared assets. Can specify the location (rawbox), add decisioning parameters such as the gender of the recipient, and preview the email with at least one recipient for each offer. The page states that content cannot be personalized, because only an image can be used. Where: "Intents".
* **admin:** Can set up the integration. Can create two or more Target redirect offers and a Target activity with an experience for each offer and the desired success metric, and start the activity before setting up the Campaign portion. In Campaign, can define the Target Edge server and the name of the tenant, and specify the external account used for the Adobe Experience Cloud. The page states that tracking is not consolidated in Adobe Campaign. Where: "Before you begin".

**Onboarding:**

* **Level:** Intermediate
* **First minimal step:** Create two or more Target redirect offers, then create a Target activity with an experience for each offer and the desired success metric.
* **Success check:** When the customer opens the email, a call is made to Target and a dynamic version of the content appears. Target tracks the reaction to the offer at the audience or session level, and that data is available in Target reports.

+++

<!-- ai-section-version: 1 | source-hash: d2c5bd89 -->
