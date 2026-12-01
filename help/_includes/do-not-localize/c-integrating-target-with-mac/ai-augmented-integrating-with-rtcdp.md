---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** The Target/Real-Time Customer Data Platform (RTCDP) integration lets you use audiences and profile attributes created in Adobe Experience Platform in Target to provide richer customer data and more impactful personalization.

**Intents:**

* Find out which personalization use case (next-session or same-page) is available with each implementation method.
* Find out the segment evaluation time for events coming from different implementation scenarios.
* Understand what the Target/RTCDP integration provides.
* Share Real-Time CDP Profile Attributes with Target for use in HTML offers and JSON offers.
* Know the limitations and considerations of Real-Time CDP Profile Attributes.

**Glossary:**

* **Real-Time Customer Data Platform (RTCDP)** *(product-specific)*: Built on Adobe Experience Platform, it helps companies bring together known and anonymous data from multiple enterprise sources. It lets you create customer profiles that can be used to provide personalized customer experiences across all channels and devices in real time.
* **Real-Time CDP Profile Attributes** *(product-specific)*: Attributes that can be shared with Target for use in HTML offers and JSON offers.
* **Adobe Target destination** *(product-specific)*: The destination in Real-Time CDP that allows you to use Experience Platform segments in Adobe Target for same page-personalization and next-page personalization with governance and privacy support.

**Guardrails:**

* Real-Time CDP Profile Attributes in an offer: attributes within a given offer must be from the same Experience Platform sandbox. An offer cannot contain attributes from different Experience Platform sandboxes.
* Real-Time CDP Profile Attributes in an offer: Target supports only the "string" data type for Adobe Experience Platform profile attributes to be used in offers. "Map" and "Array" type attributes are not yet supported.
* Real-Time CDP Profile Attributes in an offer: attributes within a given offer can come from different sources, namely the Target profile and the Experience Platform profile, so you can combine attributes whether they come from Target or from the Experience Platform profile.
* Real-Time CDP Profile Attributes in an offer: when defining an offer, you can assign default values in case the attribute does not have an explicit value. For example, if a consent or governance policy blocks the attribute being used in the personalization service, the default value can be used instead.

**Applicability:**

* Personalization use case enabled with an at.js implementation: next-session personalization, with Adobe Audience Manager (AAM) and Target; with RTCDP (Premium or Ultimate) and Target; or with RTCDP (any SKU), AAM, and Target.
* Personalization use cases enabled with an Adobe Experience Platform Web SDK or Experience Platform Server-Side API implementation, with RTCDP (any SKU) and Target: next-session personalization, same-page personalization via Edge, and governance enforced when sharing segments.
* Personalization use cases enabled with an Adobe Experience Platform Web SDK or Experience Platform Server-Side API implementation, with RTCDP (any SKU), AAM, and Target: next-session personalization (AAM segments and 3rd-party segments via AAM) and same-page personalization via Edge (RTCDP segments and governance enforced when sharing segments).
* Personalization use cases enabled with a mix of at.js and Platform Web SDK implementation, with RTCDP (any SKU) and Target: next-session personalization for all pages with at.js and same-page personalization for all pages with Platform Web SDK.
* Personalization use cases enabled with a mix of at.js and Platform Web SDK implementation, with RTCDP (any SKU), AAM, and Target: next-session personalization for all pages with at.js, including AAM segments and 3rd-party segments via AAM.
* Segment evaluation time, events/data from Adobe Experience Platform SDKs: Edge segment (millisecond evaluation) yes, Streaming segment (minute evaluation) yes, Batch segment evaluation N/A.
* Segment evaluation time, events from at.js: Edge segment no, Streaming segment yes, Batch segment evaluation N/A.
* Segment evaluation time, events from Target Mobile SDKs: Edge segment no, Streaming segment yes, Batch segment evaluation N/A.
* Segment evaluation time, events from batch upload: Edge segment no, Streaming segment no, Batch segment evaluation yes.
* Segment evaluation time, events from offline data (stream): Edge segment no, Streaming segment yes, Batch segment evaluation yes.
* As of August 2026, the underlying Adobe Target destination in the Experience Platform destinations catalog is also available to organizations with Adobe Journey Optimizer that do not have Real-Time CDP.

**Terminology:**

* Canonical name: Real-Time Customer Data Platform — Acronym: RTCDP (Real-Time Customer Data Platform) — variants: Real-Time CDP, Real-time CDP.
* Canonical name: Adobe Experience Platform — Acronym: AEP (Adobe Experience Platform) — variants: Experience Platform.
* Canonical name: Adobe Audience Manager — Acronym: AAM (Adobe Audience Manager).

**FAQ:**

* What are the key features of the Target/RTCDP integration? Direct Target integration with Real-Time CDP/Adobe Experience Platform on the Edge (removing dependency on Audience Core services - AAM), Target Edge Destinations Card with governance and policy enforcement, and Real-time CDP Segments and Shared Profile Attributes.
* Which key use cases does the integration unlock with Real-Time CDP? Same-page / Next Hit personalization, and First-time / Unknown users personalization.
* What does connecting Target to the Real-Time Customer Data Platform let customers do? Customers can enrich their web personalization, and unlock new segments that might have been previously inaccessible to Target to enable real-time millisecond personalization on the first page of a customer's web visit.
* Where can Real-Time CDP Profile Attributes be used in Target? They can be shared with Target for use in HTML offers and JSON offers.
* Can an offer contain attributes from different Experience Platform sandboxes? No, attributes within a given offer must be from the same Experience Platform sandbox.
* Which data types are supported for Adobe Experience Platform profile attributes used in offers? Target supports only the "string" data type.

**Examples:**

* JSON offer sharing AEP/Unified Profile attributes, for real-time personalization: you can display the value of the Experience Platform attribute in a Target offer using token replace, for example `${aep.profile.favoriteColor}` for a customer's favorite color, or `${aep.loyalty.tier}` and `${aep.loyalty.points}` for their loyalty tier and loyalty point value.

**Related pages:**

* To use audiences created in Adobe Experience Platform for richer customer data: audiences (c-target/c-audiences/audiences.md)
* To use Real-Time CDP Profile Attributes in offers: JSON offers (c-experiences/c-manage-content/create-json-offer.md)

**Personas:**

* **marketer:** Can create a JSON offer that shares Experience Platform profile attributes with Target by selecting Adobe Experience Platform from the Select a source list, then a profile sandbox name and the desired attributes, and optionally default values. Can display an Experience Platform attribute in an offer using token replace. Where: "JSON sample use case".
* **admin:** Can combine attributes from the Target profile and the Experience Platform profile in a given offer, and assign default values, for example when a consent or governance policy blocks an attribute. The page states that attributes within a given offer must be from the same Experience Platform sandbox, and that Target supports only the "string" data type. Where: "Guardrails".
* **developer:** Can use token replace in a JSON offer to display Experience Platform attribute values, for example `${aep.profile.favoriteColor}`, `${aep.loyalty.tier}` and `${aep.loyalty.points}`. Where: "Examples".

**Onboarding:**

* **Level:** Intermediate
* **First minimal step:** While creating a JSON offer, select Adobe Experience Platform from the Select a source list.
* **Success check:** The page shows an illustration in which the two profile attributes loyalty.tier and loyalty.points have been added to the JSON offer.
* **Next:** To use Real-Time CDP Profile Attributes in offers: JSON offers (c-experiences/c-manage-content/create-json-offer.md); To use audiences created in Adobe Experience Platform: audiences (c-target/c-audiences/audiences.md)

+++

<!-- ai-section-version: 1 | source-hash: 1d6086a6 -->
