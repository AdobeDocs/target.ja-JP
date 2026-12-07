---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** This page describes the requirements for integrating Adobe Target Recommendations with Adobe Journey Optimizer and gives three sample use cases that send personalized emails containing recommendations.

**Intents:**

* Identify the requirements for the Target Recommendations and Adobe Journey Optimizer integration.
* Identify which Adobe Target license and implementation the integration needs.
* Understand how a personalized email after cart abandonment works with Target Recommendations.
* Understand how a bulk email after site visits reminds visitors which items were viewed.
* Understand how a bulk email to qualified visitors suggests popular items when the Target profile has no specific information about recently viewed items.

**Glossary:**

* **Target Recommendations** *(product-specific)*: Adobe Target Recommendations, which a custom action in Journey Optimizer calls to determine the items to include in an email in the cart abandonment and viewed items use cases.
* **Custom action** *(product-specific)*: The Journey Optimizer custom action that makes the call to Target Recommendations in the cart abandonment and viewed items use cases of the page.
* **Adobe Experience Cloud Identifier (ECID)** *(product-specific)*: The identifier of each visitor that the bulk email use case for viewed items uses, together with the Target profile of the visitor, to generate the recommendation.
* **Target profile** *(product-specific)*: The profile of the visitor in Target. In the bulk email use case for viewed items, it is updated with a list of the viewed items.
* **Cart-based recommendations**: The algorithm that the cart abandonment use case uses to determine the contents of the abandoned shopping cart.
* **User-based**: The algorithm that the bulk email use case for viewed items uses, together with the ECID and the Target profile of each visitor.
* **Backup recommendation**: The recommendation that Target Recommendations uses when the Target profile has no specific information about recently viewed items, so that Journey Optimizer can send an email with images and links to popular items on the website.

**Prerequisites and permissions:**

* Adobe Target Premium, implemented using the Adobe Experience Platform Web SDK.
* Adobe Journey Optimizer.

**Applicability:**

* The feature is not available with a Target Standard license.
* The feature is not available when Target is implemented with at.js or other Target SDKs.

**Terminology:**

* Canonical name: Adobe Target Recommendations — variants: Target Recommendations
* Canonical name: Adobe Journey Optimizer — Acronym: AJO — variants: Journey Optimizer
* Canonical name: Adobe Experience Cloud Identifier — Acronym: ECID — variants: Experience Cloud Visitor ID
* Synonyms: "Adobe Experience Cloud Identifier" = "Experience Cloud Visitor ID" (both are followed by "(ECID)" on the page)

**FAQ:**

* **What does the integration of Target Recommendations and Journey Optimizer help to do?** The page states that it helps drive more conversions and shows the impact of email messages that contain personalized recommendations.
* **What does the integration require?** Adobe Target Premium implemented using the Adobe Experience Platform Web SDK, and Adobe Journey Optimizer.
* **Can I use the integration with a Target Standard license?** No. The page states that the feature is not available with a Target Standard license or when Target is implemented with at.js or other Target SDKs.
* **How does Journey Optimizer get the recommendation in the cart abandonment and viewed items use cases?** A custom action in Journey Optimizer makes a call to Target Recommendations.
* **Which identifier does the bulk email about viewed items use?** The ECID of each visitor, together with the Target profile of the visitor.
* **What happens when the Target profile has no specific information about recently viewed items?** Target Recommendations uses a backup recommendation so that Journey Optimizer can send an email with images and links to popular items on the website.

**Examples:**

* Personalized email after cart abandonment: a visitor places two winter coats and a sweatshirt in the shopping cart of a clothing company website and leaves. After a specified period, a custom action calls Target Recommendations using a cart-based recommendations algorithm, and Journey Optimizer sends a reminder email with images and links to the abandoned items.
* Bulk email after site visits to remind visitors which items were viewed: a visitor views several watches on a retail website. Using the ECID and the Target profile of the visitor, Target sends the recommendation to Journey Optimizer, which sends an email with images and links to the watches that this visitor viewed, using the recently viewed algorithm.
* Bulk email to qualified visitors after site visits to suggest popular items: a visitor visits a website without viewing any particular items, perhaps because the visitor simply clicked around the site and viewed category pages or blog entries. Target Recommendations uses a backup recommendation so that the email contains images and links to popular items on the website.

**Related pages:**

* Requirement for Adobe Target: Adobe Target Premium (c-intro/intro.md)
* Determining the contents of an abandoned shopping cart: cart-based recommendations (c-recommendations/c-algorithms/base-the-recommendation-on-a-recommendation-key.md)
* Determining which items each visitor viewed: user-based (c-recommendations/c-algorithms/base-the-recommendation-on-a-recommendation-key.md)
* Visitor whose Target profile has no specific information about recently viewed items: backup recommendation (c-recommendations/c-algorithms/backup-recs.md)

**Personas:**

* **marketer:** Can integrate Adobe Target Recommendations with Adobe Journey Optimizer to send personalized emails in three sample use cases. These are after cart abandonment, in bulk to remind visitors which items were viewed, and in bulk to suggest popular items. In the cart abandonment case, a custom action in Journey Optimizer calls Target Recommendations with a cart-based recommendations algorithm. In the viewed items case, the ECID and the Target profile of each visitor are used with a user-based algorithm. When the Target profile has no specific information about recently viewed items, Target Recommendations uses a backup recommendation. The page states that the feature is not available with a Target Standard license or when Target is implemented with at.js or other Target SDKs. Where: "Sample use cases".

**Onboarding:**

* **Level:** Intermediate
* **First minimal step:** Make sure Adobe Target Premium is implemented using the Adobe Experience Platform Web SDK and that you have Adobe Journey Optimizer.
* **Success check:** Journey Optimizer sends a personalized email that contains images and links to the recommended items, such as the abandoned cart items, the items the visitor viewed or popular items.

+++

<!-- ai-section-version: 1 | source-hash: 0e208296 -->
