---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** Explains how to create JSON offers in the Offer Library of Adobe Target for form-based activities, and how to retrieve their content in a page or an application.

**Intents:**

* Create a JSON offer in the Offer Library.
* Show only JSON offers in the Offers library.
* Retrieve a JSON offer in a browser or with the server-side APIs and SDKs.
* Read the structure of the actions array that holds a JSON offer.
* Access an attribute of a JSON offer with `getOffer()`.

**Glossary:**

* **JSON offer** *(product-specific)*: An offer created in the Offer Library of Adobe Target for use in the Form-Based Experience Composer. It holds the JSON content that Target decisioning sends to an SPA framework or to a server-side integration.
* **Offer Library** *(product-specific)*: The place where JSON offers are created.
* **Form-Based Experience Composer** *(product-specific)*: The composer in which JSON offers are used, through form-based activities.
* **`setJson` action** *(product-specific)*: The action that carries a JSON offer in the actions array.
* **actions array**: The array of objects passed to the success callback. Each object has an `action` and a `content` array.
* **`getOffer()`** *(product-specific)*: The function that developers use to get a JSON offer in the browser.

**Guardrails:**

* JSON offers are currently available only for A/B Test, Automated Personalization (AP), and Experience Targeting (XT) activities.
* JSON offers can be used only in form-based activities.
* Currently, JSON offers can be used only through direct API or SDK calls.
* In the browser, JSON offers can be retrieved only with at.js 1.2.3 or later, through `getOffer()`, by filtering the actions on the `setJson` action.
* JSON offers are not applied automatically, because they are non-visual. Developers must write code that explicitly gets the offer with `getOffer()`.

**Terminology:**

* Canonical name: JSON offer
* Canonical name: Automated Personalization — Acronym: AP
* Canonical name: Experience Targeting — Acronym: XT

**FAQ:**

* **Where do I create a JSON offer?** In the Offer Library of Adobe Target, by selecting Offers > Code Offers, then Create Offer > JSON Offer.
* **Which activities support JSON offers?** A/B Test, Automated Personalization (AP), and Experience Targeting (XT) activities, created with the Form-Based Experience Composer.
* **Are JSON offers delivered as strings?** No. They are delivered as native JSON objects rather than as strings. Consumers of these objects no longer need to handle them as strings and convert them to JSON objects.
* **Why is a JSON offer not applied automatically?** JSON offers are non-visual, so they are not applied automatically. Developers must write code that explicitly gets the offer with `getOffer()`.
* **How do I extract a JSON offer from the actions array?** Iterate through the actions, find the action with the `setJson` action, then iterate through the content array.
* **How do I display only JSON offers in the Offers library?** Select the Show filters icon, then select the JSON Offers check box.

**Examples:**

* Actions array for a single JSON offer with the content `{ "demo": {"a": 1, "b": 2} }`: an array with one object whose `action` is `setJson` and whose `content` array holds that JSON object.
* Access an attribute: for a JSON offer delivered to a web page, `adobe.target.getOffer()` with the success function logging `offer[0].content[0].greeting` accesses the `greeting` attribute.

**Related pages:**

* To use JSON offers in activities: form-based activities (c-experiences/form-experience-composer.md)
* To select the workspace for a Target Premium account: workspace (administrating-target/c-user-management/property-channel/property-channel.md)
* To share Real-Time CDP profile attributes with Target for use in HTML and JSON offers: Share Real-Time CDP Profile Attributes with Target (c-integrating-target-with-mac/integrating-with-rtcdp.md)

**Personas:**

* **marketer:** Can create a JSON offer in the Offer Library by selecting Offers > Code Offers, then Create Offer > JSON Offer. Can enter a name, select a workspace and profile attributes when conditions apply, and type or paste the JSON code in the Code box. Can display only JSON offers by selecting the Show filters icon, then the JSON Offers check box. The page states that JSON offers are currently available only for A/B Test, Automated Personalization (AP), and Experience Targeting (XT) activities. Where: "Create a JSON offer".
* **developer:** Can retrieve JSON offers with the Server Side APIs and the Mobile Node.js, Java, .NET, and Python SDKs, or in the browser with `getOffer()` and at.js 1.2.3 or later. Can iterate through the actions array, find the `setJson` action, then iterate through the content array. Can access an attribute such as `greeting` with `offer[0].content[0].greeting`. The page states that JSON offers are not applied automatically, so developers must write code that explicitly gets the offer with `getOffer()`. Where: "Structure of the actions array".

**Onboarding:**

* **Level:** Experienced
* **First minimal step:** Select Offers > Code Offers, then select Create Offer > JSON Offer.
* **Success check:** The actions array holds an action `setJson` with a content array, and the example code logs `offer[0].content[0].greeting` to the console.

+++

<!-- ai-section-version: 1 | source-hash: eb68b519 -->
