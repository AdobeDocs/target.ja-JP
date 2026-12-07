---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** The page describes the Offers library of Adobe Target, where code offers and image offers are browsed, filtered, searched and acted on through quick actions.

**Intents:**

* Display the Offers library and identify its elements.
* Filter offers by Type, Source and AEM Type.
* Search offers by Offer Name, AEM Paths and AEM Tags.
* Display the definition of an offer in a pop-up card without opening the offer, and use View Full Details to display the activities that reference a code offer.
* Perform quick actions on code offers and image offers.

**Glossary:**

* **Offers library** *(product-specific)*: The library that gives an overview of all code and image offers. It contains the offers set up through Target Standard/Premium, Target Classic, Adobe Experience Manager (AEM), Adobe Mobile Services (AMS) and APIs. Offers created in Target Classic or other solutions are editable in Target Standard/Premium. Offers created through the Adobe Target API or the Adobe Target MCP server can also be edited in the Target UI.
* **Code Offers / Image Offers** *(product-specific)*: The two displays of the library, switched with the left-navigation rail.
* **Type**: The offer type: HTML Offers, Redirect Offers, Remote Offers and JSON Offers.
* **Source**: The place where the offer was created: Adobe Target, Adobe Target Classic or Adobe Experience Manager.
* **AEM Type**: A filter category with Content Fragments and Experience Fragments as values.
* **Quick Info**: An icon next to an offer name that displays the definition of the offer in a pop-up card, without opening the offer. The card shows Name, Offer ID, Type and Last Modified, and the available options depend on the offer type.
* **View Full Details**: A link of the Quick Info card that displays the attributes of a code offer and the activities that reference it, including the Live Activities and Inactive Activities.
* **More Actions**: An icon next to an offer name that opens a menu of quick actions.
* **Bulk operations checkboxes**: Checkboxes that select all offers or specific offers to perform bulk operations on them.

**Guardrails:**

* The available bulk actions depend on the permissions and on the offer status.
* The quick actions in the More Actions menu (Edit, Copy, Delete and Move) depend on the permissions and on the offer status. For example, a user with Observer permissions does not have the rights to use the Copy option.
* Image offers are not part of the Enterprise User Permissions model.

**Terminology:**

* Canonical name: Adobe Experience Manager — Acronym: AEM.
* Canonical name: Adobe Mobile Services — Acronym: AMS.

**FAQ:**

* **How do I display the Offers library?** Click the Offers tab at the top of the Target UI.
* **Which offers does the Offers library contain?** The offers set up through Target Standard/Premium, Target Classic, Adobe Experience Manager (AEM), Adobe Mobile Services (AMS) and APIs.
* **Can I edit offers created in Target Classic?** Yes. Offers created in Target Classic or other solutions are editable in Target Standard/Premium.
* **Which categories can I use to filter offers?** Type, Source and AEM Type.
* **Are the filters and search options session-persistent?** Yes. The filters and the search options are session-persistent.
* **Which fields does the search cover?** Offer Name, AEM Paths and AEM Tags.
* **Why can a user not see some quick actions?** The permissions determine which options display, and the available actions also depend on the offer status.

**Related pages:**

* To create folders that hold offers and other folders: Create offer folders (c-experiences/c-manage-content/create-content-folder.md)
* To create a JSON offer: JSON Offer (c-experiences/c-manage-content/create-json-offer.md)
* To create a redirect offer: Redirect Offer (c-experiences/c-manage-content/offer-redirect.md)
* To create a remote offer: Remote Offer (c-experiences/c-manage-content/about-remote-offers.md)
* For the Content Fragments AEM Type filter: Content Fragments (c-integrating-target-with-mac/aem/content-fragments-aem.md)
* For the Experience Fragments AEM Type filter: Experience Fragments (c-integrating-target-with-mac/aem/experience-fragments-aem.md)
* For more information about the fragment types: AEM Experience Fragments and Content Fragments overview (c-integrating-target-with-mac/aem/aem-experience-and-content-fragments.md)
* For detailed information about the tasks available for offers and folders: Work with content in the library (c-experiences/c-manage-content/assets-working.md)
* For the permissions model that does not include image offers: Enterprise User Permissions (administrating-target/c-user-management/property-channel/property-channel.md)

**Personas:**

* **marketer:** Can display the Offers library from the Offers tab at the top of the Target UI. Can filter offers by Type, Source and AEM Type, and search by Offer Name, AEM Paths and AEM Tags. Can switch between Code Offers and Image Offers. Can select Quick Info to display Name, Offer ID, Type and Last Modified. Can select View Full Details to see the Live Activities and Inactive Activities that reference a code offer. Can use the More Actions menu for Edit, Copy, Delete and Move. The page states that the available actions depend on the permissions and on the offer status. Where: "Perform quick actions".

**Onboarding:**

* **Level:** Beginner
* **First minimal step:** Select the Offers tab at the top of the Target UI to display the Offers library.
* **Success check:** The Offers library displays an overview of all code and image offers, with their Name, Type, Source and Last updated values.
* **Next:** To create folders that hold offers and other folders: Create offer folders (c-experiences/c-manage-content/create-content-folder.md); For detailed information about the tasks available for offers and folders: Work with content in the library (c-experiences/c-manage-content/assets-working.md)

+++

<!-- ai-section-version: 1 | source-hash: 84939a86 -->
