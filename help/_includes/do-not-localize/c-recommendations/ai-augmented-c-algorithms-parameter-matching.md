---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** Parameter Matching in Adobe Target Recommendations filters recommendations dynamically by comparing items (entities) against a value in the request (API or mbox), so that only content that matches the page parameters or the parameters of the visitor is recommended.

**Intents:**

* Filter recommendations dynamically by comparing items (entities) against a value in the request (API or mbox).
* Recommend only the content that matches the page parameters or the parameters of the visitor, such as device dimensions or geo-location.
* Recommend only content that matches a page parameter such as "industry".

**Glossary:**

* **Parameter Matching** *(product-specific)*: recommends only the content that matches the page parameters or the parameters of the visitor, such as device dimensions or geo-location.

**Terminology:**

* Canonical name: Parameter Matching
* Synonyms: "items" = "entities"

**FAQ:**

* **What does Parameter Matching recommend?** Parameter Matching recommends only the content that matches the page parameters or the parameters of the visitor, such as device dimensions or geo-location.
* **What does Parameter Matching compare to filter recommendations dynamically?** It compares items (entities) against a value in the request (API or mbox).
* **Can Parameter Matching use a parameter of the page, such as "industry"?** Yes. For example, only content that matches the "industry" page parameter can be recommended.
* **In the page example, how does Target detect that a visitor is using a mobile device?** In the example, Target detects it based on the screen height and width parameters sent in the Target call, and recommends only items that are mobile devices.

**Examples:**

* Mbox parameters for screen width and height can be used to target mobile visitors and recommend only mobile devices and accessories.
* A recommendations rule can return only the top-selling mobile phones that match or exceed the screen height of the mobile device that the visitor uses to view the page.
* Regional geo-location parameters can be used to return recommendations for tools during the winter. Snow blowers and other snow abatement tools can be recommended for visitors in areas where it snows but not for visitors in areas where it does not snow.
* Recommendations can match parameter values sent in the Target call. In the page's example, Target detects that a visitor is using a mobile device, based on the screen height and width parameters sent in the Target call, and recommends only items that are mobile devices.

**Related pages:**

* For more information on creating and using inclusion rules for criteria and promotions: Use dynamic and static inclusion rules (c-recommendations/c-algorithms/use-dynamic-and-static-inclusion-rules.md)

**Personas:**

* **marketer:** Can use Recommendations to match parameter values sent in the Target call. In the page's example, Target detects that a visitor is using a mobile device, based on the screen height and width parameters sent in the Target call, and recommends only items that are mobile devices. Where: "Parameter matching examples".

**Onboarding:**

* **Level:** Intermediate
* **Next:** For more information on creating and using inclusion rules for criteria and promotions: Use dynamic and static inclusion rules (c-recommendations/c-algorithms/use-dynamic-and-static-inclusion-rules.md)

+++

<!-- ai-section-version: 1 | source-hash: ba0241db -->
