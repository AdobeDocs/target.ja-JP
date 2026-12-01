---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** This page provides use cases and guidance for integrating Adobe Target Recommendations with Adobe Journey Optimizer to deliver connected, contextual, and personalized customer experiences, including email messages that contain personalized recommendations.

**Intents:**

* Identify what is needed to use the Target Recommendations and Adobe Journey Optimizer integration.
* Understand how Journey Optimizer can send a personalized email after cart abandonment.
* Understand how Journey Optimizer can send a bulk email to remind visitors which items they viewed.
* Understand how Journey Optimizer can send a bulk email to qualified visitors to suggest popular items.

**Prerequisites and permissions:**

* Adobe Target Premium implemented using the Adobe Experience Platform Web SDK.
* Adobe Journey Optimizer.

**Applicability:**

* Does not apply: a Target Standard license.
* Does not apply: when Target is implemented with at.js or other Target SDKs.

**Terminology:**

* Canonical name: Adobe Target Recommendations. Variant: Target Recommendations.
* Canonical name: Adobe Journey Optimizer. Variant: Journey Optimizer.
* Acronym: ECID (Experience Cloud Visitor ID)

**FAQ:**

* **What is needed to use the Target Recommendations and Adobe Journey Optimizer integration?** Adobe Target Premium implemented using the Adobe Experience Platform Web SDK, and Adobe Journey Optimizer.
* **Is the integration available with a Target Standard license?** No. The feature is not available with a Target Standard license.
* **Is the integration available when Target is implemented with at.js?** No. The feature is not available when implementing Target with at.js or other Target SDKs.
* **How does Journey Optimizer get the recommendations to include in an email?** In the sample use cases, a custom action in Journey Optimizer makes a call to Target Recommendations.
* **What happens when the Target profile has no specific information about recently viewed items?** Target Recommendations uses a backup recommendation so that Journey Optimizer can send an email with images and links to popular items on the website.

**Examples:**

* Personalized email after cart abandonment: a visitor places items in the shopping cart and then leaves the site without completing the purchase process. After a specified period, perhaps a few hours or a day, a custom action in Journey Optimizer makes a call to Target Recommendations to determine the contents of the abandoned shopping cart using a cart-based recommendations algorithm. Journey Optimizer then sends the visitor a personalized email as a reminder that the purchasing process was not completed, along with images and links to the abandoned items.
* Bulk email after site visits to remind visitors which items were viewed: visitors view various items and then leave the site or app without placing items in the shopping cart. After a specified period, a custom action in Journey Optimizer makes a call to Target Recommendations to determine which items each visitor viewed, using each visitor's Target profile and a user-based algorithm. Journey Optimizer then sends each member of the qualified audience a personalized email with images and links to each visitor's viewed items to get the visitor to return and make a purchase. The ECID and the contents of each visitor's Target profile are used to generate the recommendation based on the recently viewed algorithm.
* Bulk email to qualified visitors after a site visit to suggest popular items: a visitor visits a website but does not view any particular items, so the Target profile does not have specific information about recently viewed items. Target Recommendations uses a backup recommendation so that Journey Optimizer can send an email with images and links to popular items on the website to get the visitor to return and possibly make a purchase.

**Related pages:**

* Requirement for the integration: Adobe Target Premium (c-intro/intro.md)
* Determining the contents of an abandoned shopping cart: cart-based recommendations (c-recommendations/c-algorithms/base-the-recommendation-on-a-recommendation-key.md)
* Determining which items each visitor viewed: user-based (c-recommendations/c-algorithms/base-the-recommendation-on-a-recommendation-key.md)
* When the Target profile does not have specific information about recently viewed items: backup recommendation (c-recommendations/c-algorithms/backup-recs.md)

**Personas:**

* **marketer:** Can use the sample use cases for integrating Target Recommendations with Journey Optimizer. In one, Journey Optimizer sends a personalized email after cart abandonment, with images and links to the abandoned items. In another, it sends a bulk email after site visits to remind visitors which items were viewed, using a user-based algorithm. In a third, it sends a bulk email to qualified visitors to suggest popular items, using a backup recommendation. Where: "Sample use cases".

**Onboarding:**

* **Level:** Intermediate
* **First minimal step:** Make sure you have Adobe Target Premium implemented using the Adobe Experience Platform Web SDK, and Adobe Journey Optimizer, to use the integration.
* **Previous:** Check the Adobe Target Premium requirement for the integration: Adobe Target Premium (c-intro/intro.md)
* **Next:** Determine the contents of an abandoned shopping cart: cart-based recommendations (c-recommendations/c-algorithms/base-the-recommendation-on-a-recommendation-key.md); Suggest popular items when the Target profile does not have specific information about recently viewed items: backup recommendation (c-recommendations/c-algorithms/backup-recs.md)

+++

<!-- ai-section-version: 1 | source-hash: a54f649d -->
