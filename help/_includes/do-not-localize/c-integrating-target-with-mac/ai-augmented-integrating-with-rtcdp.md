---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** The page explains how the Target/Real-Time Customer Data Platform (RTCDP) integration provides richer customer data and more impactful personalization, including implementation scenarios, segment evaluation time and sharing Real-Time CDP Profile Attributes with Target.

**Intents:**

* Identify which personalization use case (next-session or same-page) is available for a combination of implementation method and solutions.
* Find the segment evaluation time (Edge, Streaming, Batch) for events coming from a given implementation scenario.
* Use audiences created in Adobe Experience Platform with Target.
* Share Real-Time CDP Profile Attributes with Target for use in HTML offers and JSON offers.
* Understand the feature limitations and considerations of Real-Time CDP Profile Attributes in offers.

**Glossary:**

* **Real-Time Customer Data Platform (RTCDP)** *(product-specific)*: built on Adobe Experience Platform, it helps companies bring together known and anonymous data from multiple enterprise sources and makes it possible to create customer profiles used to provide personalized customer experiences across all channels and devices in real time.
* **Target Edge Destinations Card** *(product-specific)*: a key feature of the integration, listed with governance and policy enforcement.
* **Real-Time CDP Profile Attributes** *(product-specific)*: attributes shared with Target for use in HTML offers and JSON offers. The value of an Experience Platform attribute can be displayed in a Target offer using token replace.
* **Next-session personalization** and **Same-page personalization**: the two types of personalization use case shown in the implementation scenarios table. Same-page personalization appears as "Same-page personalization via Edge" for some scenarios.
* **Same-page / Next Hit personalization** and **First-time / Unknown users personalization**: the two key use cases the integration unlocks with Real-Time CDP.
* **Edge segment (millisecond evaluation)**, **Streaming segment (minute evaluation)** and **Batch segment evaluation**: the three columns of the segment evaluation time table.
* **Select a profile sandbox name**, **Select a profile attribute** and **Insert a default value**: the lists used when creating a JSON offer that shares Experience Platform profile attributes.

**Guardrails:**

* Attributes within a given offer must be from the same Experience Platform sandbox. An offer cannot contain attributes from different Experience Platform sandboxes.
* Attributes within a given offer can come from different sources, namely the Target profile and the Experience Platform profile, and can be combined.
* Default values can be assigned for Real-Time CDP Profile Attributes when an offer is defined, in case the attribute does not have an explicit value. For example, if a consent or governance policy blocks the attribute being used in the personalization service, the default value can be used instead.
* Target supports only the "string" data type for Adobe Experience Platform profile attributes to be used in offers. "Map" and "Array" type attributes are not yet supported.

**Applicability:**

* As of August 2026, the underlying Adobe Target destination in the Experience Platform destinations catalog is also available to organizations with Adobe Journey Optimizer that do not have Real-Time CDP.
* Next-session personalization: applies to at.js with Adobe Audience Manager (AAM) and Target; to at.js with RTCDP (Premium or Ultimate) and Target; and to at.js with RTCDP (any SKU), AAM and Target.
* Next-session personalization, same-page personalization via Edge and governance enforced when sharing segments: apply to Adobe Experience Platform Web SDK or Experience Platform Server-Side API with RTCDP (any SKU) and Target.
* Adobe Experience Platform Web SDK or Experience Platform Server-Side API with RTCDP (any SKU), AAM and Target: next-session personalization applies to AAM segments and 3rd-party segments via AAM; same-page personalization via Edge applies to RTCDP segments, with governance enforced when sharing segments.
* A mix of at.js and Platform Web SDK with RTCDP (any SKU) and Target: next-session personalization applies for all pages with at.js; same-page personalization applies for all pages with Platform Web SDK.
* A mix of at.js and Platform Web SDK with RTCDP (any SKU), AAM and Target: next-session personalization applies for all pages with at.js, AAM segments and 3rd-party segments via AAM.

**Terminology:**

* Canonical name: Real-Time Customer Data Platform — Acronym: RTCDP — variants: Real-Time CDP
* Canonical name: Adobe Audience Manager — Acronym: AAM
* Canonical name: Adobe Experience Platform — Acronym: AEP — variants: Experience Platform, Platform

**FAQ:**

* **What does the Target/Real-Time Customer Data Platform integration provide?** It provides richer customer data and more impactful personalization. Key features include direct Target integration with Real-Time CDP/Adobe Experience Platform on the Edge, the Target Edge Destinations Card with governance and policy enforcement, and Real-Time CDP Segments and Shared Profile Attributes.
* **Which implementation enables same-page personalization via Edge?** Adobe Experience Platform Web SDK or Experience Platform Server-Side API, with RTCDP (any SKU) and Target.
* **Which events get Edge segment (millisecond evaluation)?** Events and data from Adobe Experience Platform SDKs. Events from at.js, Target Mobile SDKs, batch upload and offline data (stream) are marked No for Edge segment.
* **Which events get Batch segment evaluation?** Events from batch upload and events from offline data (stream). Events and data from Adobe Experience Platform SDKs, events from at.js and events from Target Mobile SDKs are marked N/A for Batch segment evaluation.
* **Can an offer contain attributes from different Experience Platform sandboxes?** No. Attributes within a given offer must be from the same Experience Platform sandbox.
* **Which data type of Experience Platform profile attributes can be used in offers?** Only the "string" data type. "Map" and "Array" type attributes are not yet supported.

**Examples:**

* JSON sample use case: an online marketer wants the AEP/Unified Profile to share attribute values with Target to provide real-time personalization. The value of the Experience Platform attribute is displayed in a Target offer using token replace: `${aep.profile.favoriteColor}` for the favorite color of a customer, and `${aep.loyalty.tier}` and `${aep.loyalty.points}` for the loyalty tier and loyalty point value.

**Related pages:**

* For audiences created in Adobe Experience Platform: audiences (c-target/c-audiences/audiences.md)
* For sharing Real-Time CDP Profile Attributes in JSON offers: JSON offers (c-experiences/c-manage-content/create-json-offer.md)

**Personas:**

* **marketer:** Can create a JSON offer that shares Experience Platform profile attributes by selecting a sandbox from Select a profile sandbox name, attributes from Select a profile attribute, and optionally a value from Insert a default value, then selecting Add. Can display attribute values in an offer with token replace, for example `${aep.profile.favoriteColor}`, `${aep.loyalty.tier}` and `${aep.loyalty.points}`. The page states that Target supports only the "string" data type for Experience Platform profile attributes in offers. Where: "JSON sample use case".
* **admin:** Can check which personalization use case, next-session or same-page, is available for each combination of implementation method and solutions, and which segment evaluation type (Edge, Streaming or Batch) applies to events from each implementation scenario. The page states that attributes within a given offer must be from the same Experience Platform sandbox, and that default values can be assigned in case a consent or governance policy blocks an attribute. Where: "Feature limitations and considerations".
* **developer:** Can use Experience Platform Web SDK or Experience Platform Server-Side API with RTCDP (any SKU) and Target to get next-session personalization, same-page personalization via Edge and governance enforced when sharing segments. Can use the tokens `${aep.profile.favoriteColor}`, `${aep.loyalty.tier}` and `${aep.loyalty.points}` to display Experience Platform profile attribute values in a Target offer. The page states that events from at.js are not evaluated as Edge segments, while events from Experience Platform SDKs are. Where: "Segment evaluation time".

**Onboarding:**

* **Level:** Intermediate
* **First minimal step:** Create a JSON offer and, from the Select a profile sandbox name list, select the desired sandbox.
* **Success check:** The value of the Experience Platform attribute is displayed in the Target offer using token replace, for example with `${aep.profile.favoriteColor}`.
* **Previous:** You want to use audiences created in Adobe Experience Platform with Target: audiences (c-target/c-audiences/audiences.md)
* **Next:** You want to share Real-Time CDP Profile Attributes in a JSON offer: JSON offers (c-experiences/c-manage-content/create-json-offer.md)

+++

<!-- ai-section-version: 1 | source-hash: 0ab63837 -->
