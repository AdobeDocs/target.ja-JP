---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** JSON offers are created in the Offer Library in Adobe Target for use in the Form-Based Experience Composer, and developers must write code to get them, for example with `getOffer()`.

**Intents:**

* Create a JSON offer in the Offer Library.
* Use a JSON offer in a form-based activity when Target decisioning is required to send an offer in JSON format for consumption in SPA framework or server-side integrations.
* Retrieve a JSON offer in the browser with `getOffer()` by filtering actions using the `setJson` action.
* Extract a JSON offer from the actions array passed to the success callback.
* Filter the Offers library by the JSON offer type.

**Glossary:**

* **JSON offer** *(product-specific)*: an offer in JSON format that is delivered as a native JSON object rather than as a string. It is a non-visual offer.
* **Offer Library** *(product-specific)*: where JSON offers are created in Adobe Target.
* **Form-Based Experience Composer** *(product-specific)*: the composer for which JSON offers are created; JSON offers are supported only in activities created with it.
* **`setJson` action** *(product-specific)*: the action in the actions array whose content array holds the JSON offer.

**Guardrails:**

* In the browser, JSON offers can be retrieved only via at.js 1.2.3 (or later) and using `getOffer()` by filtering actions using the `setJson` action.
* JSON offers can be retrieved directly when you are using the Server Side APIs and Mobile Node.js, Java, .NET, and Python SDKs.
* JSON offers are not applied automatically, as opposed to other offers (such as HTML offers), because JSON offers are non-visual offers. Developers must write code to explicitly get the offer using `getOffer()`.

**Applicability:**

* Applies: A/B Test, Automated Personalization (AP), and Experience Targeting (XT) activities. JSON offers are currently available only for these activity types.
* Applies: form-based activities only.

**Terminology:**

* Canonical name: JSON offer.
* Acronym: AP (Automated Personalization)
* Acronym: XT (Experience Targeting)

**FAQ:**

* Which activities can use JSON offers? JSON offers are currently available only for A/B Test, Automated Personalization (AP), and Experience Targeting (XT) activities, and can be used in form-based activities only.
* Are JSON offers applied automatically like HTML offers? No. JSON offers are not applied automatically because they are non-visual offers, so developers must write code to explicitly get the offer using `getOffer()`.
* How can a JSON offer be retrieved in the browser? In the browser, JSON offers can be retrieved only via at.js 1.2.3 (or later) and using `getOffer()` by filtering actions using the `setJson` action.
* How is a JSON offer delivered? JSON offers are delivered as native JSON objects rather than as strings, so consumers of these objects are no longer required to handle objects as strings and convert them to JSON objects.
* How do I extract a JSON offer from the actions array? Iterate through actions, find the action with the `setJson` action, and then iterate through the content array.
* How do I filter the Offers library by the JSON offer type? Click the Show filters icon, then select the JSON Offers checkbox.

**Examples:**

* Actions array structure for a single JSON offer with the content `{ "demo": {"a": 1, "b": 2} }`: the array holds one object with the action `setJson` and a content array that contains the offer. It illustrates the actions passed to the success callback.
* Accessing the "greeting" attribute of a delivered JSON offer: `adobe.target.getOffer()` is called with `mbox`, `params`, `success` and `error`, and the success function reads `offer[0].content[0].greeting`. It shows how to access the "greeting" attribute.

**Related pages:**

* Composer in which form-based activities are created: Form-Based Experience Composer (c-experiences/form-experience-composer.md)
* If you have a Target Premium account, choose the desired workspace: workspace (administrating-target/c-user-management/property-channel/property-channel.md)
* Real-time CDP Profile Attributes can be shared with Target for use in HTML and JSON offers: Share Real-time CDP Profile Attributes with Target (c-integrating-target-with-mac/integrating-with-rtcdp.md)

**Personas:**

* **marketer:** Can filter the Offers library by the JSON offer type by selecting the Show filters icon, then the JSON Offers checkbox. The page states that JSON offers are currently available only for A/B Test, Automated Personalization (AP) and Experience Targeting (XT) activities. The page states that JSON offers can be used in form-based activities only. Where: "FAQ".
* **developer:** Can retrieve a JSON offer in the browser only via at.js 1.2.3 (or later), using `getOffer()` and filtering actions with the `setJson` action. Can extract the offer by iterating through actions, finding the action with `setJson`, and iterating through the content array. The page states that JSON offers are not applied automatically, so developers must write code to explicitly get the offer using `getOffer()`. Where: "FAQ".

**Onboarding:**

* **Level:** Experienced
* **First minimal step:** Select Offers, then Code Offers, then select Create Offer and JSON Offer.
* **Next:** Share Real-time CDP Profile Attributes with Target for use in HTML and JSON offers: Share Real-time CDP Profile Attributes with Target (c-integrating-target-with-mac/integrating-with-rtcdp.md)

+++

<!-- ai-section-version: 1 | source-hash: 9fc854d8 -->
