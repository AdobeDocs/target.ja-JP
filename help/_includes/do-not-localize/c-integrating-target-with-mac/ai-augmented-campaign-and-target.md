---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** This page explains how to use Adobe Target with Adobe Campaign to optimize email content, by creating a redirect offer in Target and using Adobe Campaign to manage the email offers.

**Intents:**

* Understand how Target and Adobe Campaign work together to optimize email content.
* Know what to set up in Target before using Adobe Campaign to set up targeted email offers.
* Include a Target offer in an Adobe Campaign email.
* Know which data Target can track and which limitations apply to the integration.

**Guardrails:**

* Because only an image can be used, content cannot be personalized.
* Tracking is not consolidated in Adobe Campaign.
* There is no unified user experience.

**Prerequisites and permissions:**

* Before using Adobe Campaign to set up targeted email offers, set up two or more Target redirect offers.
* Before using Adobe Campaign to set up targeted email offers, set up a Target activity with an experience for each offer and the desired success metric.
* Start the activity in Target before setting up the Campaign portion of the integration.

**Terminology:**

* Canonical name: Adobe Target — variants: Target
* Canonical name: Adobe Campaign — variants: Campaign
* Synonyms: "raw box" = "rawbox"

**FAQ:**

* **When does the integration take place?** The integration takes place when the email is opened. When the customer opens the email, a call is made to Target and a dynamic version of the content appears.
* **What does the content consist of?** The content consists of a static image supported by all browsers.
* **What data can Target track?** Target can track the user agent, the IP address, the geographical location, the segment associated with the visitor's ID in Target (subject to legal approval), and data from Campaign Datamart.
* **Where is the reaction to the offer tracked?** Target tracks the reaction to the offer at the audience or session level, and that data is available in Target reports.
* **Can the content be personalized?** No. Because only an image can be used, content cannot be personalized.
* **Which parts of the integration are set up in each product?** Use both Target and Campaign to set up different parts of the integration: the raw box and the experience in Target, and the delivery in Campaign.

**Examples:**

* To optimize email content, create a redirect offer in Target, then use Adobe Campaign to manage the email offers. For example, display different offers for male and female recipients.

**Related pages:**

* When using a rawbox and Target, for the important security notice: Create allowlists that specify hosts that are authorized to send mbox calls to Target (administrating-target/hosts.md)
* Before using Adobe Campaign, to set up the Target redirect offers: Create redirect offer (c-experiences/c-manage-content/offer-redirect.md)
* Before using Adobe Campaign, to set up the Target activity with an experience for each offer: Redirect to a URL (c-experiences/c-visual-experience-composer/redirect-offer.md)
* For the desired success metric of the Target activity: success metric (c-activities/r-success-metrics/success-metrics.md)

**Personas:**

* **marketer:** Can set up two or more Target redirect offers and a Target activity with an experience for each offer and the desired success metric before using Adobe Campaign to set up targeted email offers. The page states that the activity is started in Target before setting up the Campaign portion of the integration. Where: "Before you begin".
* **admin:** Can review the limitations of the integration: because only an image can be used, content cannot be personalized, tracking is not consolidated in Adobe Campaign, and there is no unified user experience. Where: "Guardrails".

**Onboarding:**

* **Level:** Intermediate
* **First minimal step:** Set up two or more Target redirect offers in Target before using Adobe Campaign to set up your targeted email offers.

+++

<!-- ai-section-version: 1 | source-hash: 80621b0d -->
