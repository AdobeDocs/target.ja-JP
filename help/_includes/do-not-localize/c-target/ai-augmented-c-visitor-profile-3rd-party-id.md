---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** Explains how Adobe Target merges the profile of a visitor who logs in with the `mbox3rdPartyId` with the PCID profile, and the two approaches for sending customer IDs to Target.

**Intents:**

* Understand how the PCID and the `mbox3rdPartyId` of a visitor are connected when the visitor logs in.
* Understand which attribute, activity and experience are kept when both IDs hold different values.
* Understand what happens to the merged profile when the session ends and when the visitor logs out.
* Understand how a page with several mboxes behaves when only some of them use `3rdPartyID`.
* Compare `mbox3rdPartyId`/`thirdPartyId` with `setCustomerId`/`customerIds` to send customer IDs to Target.

**Glossary:**

* **mbox3rdPartyId** *(product-specific)*: The visitor ID of a company in Adobe Target, such as the membership ID for the loyalty program of the company.
* **PCID** *(product-specific)*: The Target ID assigned to a visitor who accesses a page on which Target is enabled.
* **thirdPartyId**: The parameter name set in the Delivery API payload directly for the same approach as `mbox3rdPartyId`.
* **setCustomerId** *(product-specific)*: A function that can be used on client-side (browser) implementations when VisitorAPI.js is available on the page.
* **customerIds**: The parameter name used when it is set in the Delivery API payload directly, usually on server-side or IOT (Internet of Things) implementations.
* **ECID**: Adobe Experience Cloud Identity Service, used to distinguish between authenticated (logged-in) users and non-authenticated users.
* **A4T**: Analytics for Target.
* **Customer Attributes UI**: The place where the alias is configured.

**Guardrails:**

* Updates are synced with the profile store every 5-10 minutes.
* When the session of the visitor ends, the merged data replaces the previous data associated with the `mbox3rdPartyId`.
* If the same attribute exists in both IDs, the attribute stored in the `mbox3rdPartyId` overwrites the attribute from the PCID.
* If the visitor was in one activity or experience before logging in but a different activity and experience are stored in the `mbox3rdPartyId`, the visitor is placed into the `mbox3rdPartyId` activity and experience.
* When the visitor logs out, the merged profile is maintained.
* After a user is associated with mbox3rdPartyID, it remains associated with the user even after signing out.
* Adobe Analytics goals are not tracked when the ECID changes (for example, the visitor changes devices), even though the Target profile might be merged based on the mbox3rdPartyId and still has activity information. For visitors identified with the same ECID (same device), A4T should work as expected.
* On a page with several mboxes where only some use `3rdPartyID`, Target does not have a separate visitor profile/context for each visitor request. The `3rdPartyID` context takes priority over the PCID context, and it is enough for one mbox to pass `3rdPartyId` for its context to take priority.
* Only one value can be sent in the `mbox3rdPartyId`/`thirdPartyId` parameter.
* Target supports only a single customer ID per TnT Id, so with `setCustomerId`/`customerIds` it uses the first ID in the list with a known alias (alias configured in the Customer Attributes UI).
* Using both approaches interchangeably for a single visitor can result in incorrect profile merges of the unauthenticated and authenticated Target profiles.

**Terminology:**

* Canonical name: mbox3rdPartyId — parameter name when using `targetPageParams` or `targetPageParamsAll`. In the Delivery API payload set directly, the parameter name is `thirdPartyId`. The several-mboxes section writes `3rdPartyID` and `3rdPartyId`.
* setCustomerId (function, client-side implementations when VisitorAPI.js is available) and `customerIds` (parameter name in the Delivery API payload) are the two names of the second approach. The Important note spells it setCustomerID.
* Acronyms: PCID, ECID (Adobe Experience Cloud Identity Service), A4T (Analytics for Target).
* Do not confuse: "mbox3rdPartyId"/"thirdPartyId" ≠ "setCustomerId"/"customerIds" (the page presents them as two approaches to send customer IDs).
* Do not confuse: "PCID" (assigned to a visitor on a page on which Target is enabled) ≠ "mbox3rdPartyId" (the visitor ID of a company).

**FAQ:**

* **How often are updates synced with the profile store?** Every 5-10 minutes.
* **What happens if the same attribute exists in both the PCID and the `mbox3rdPartyId`?** The attribute stored in the `mbox3rdPartyId` overwrites the attribute from the PCID. For example, category=hats in the PCID and category=skis in the `mbox3rdPartyId` merge to category=skis.
* **What happens to the merged profile when the visitor logs out?** The merged profile is maintained.
* **How many IDs can be sent with each approach?** Only one value with `mbox3rdPartyId`/`thirdPartyId`. Multiple IDs as a list with `setCustomerId`/`customerIds`, but Target uses the first ID in the list with a known alias.
* **Which context takes priority on a page with several mboxes when only some use `3rdPartyID`?** The `3rdPartyID` context takes priority over the PCID context.

**Examples:**

* Merge table: PCID has category=hats and `mbox3rdPartyId` has category=skis, result category=skis. PCID has no store and `mbox3rdPartyId` has store=94103, result store=94103. PCID has Activity 1, Experience A and `mbox3rdPartyId` has Activity 1, Experience B, result Activity 1, Experience B. PCID has Activity 1 and `mbox3rdPartyId` has none, result Activity 1.
* Several mboxes: a visitor accesses a page before logging in and sees an experience. The global mbox does not use `3rdPartyID`. After logging in, the visitor sees one of three experiences with child mboxes, some of which use `3rdPartyID`. Returning to the main page with the Back button shows a different experience. The global mbox did not pass `3rdPartyID`, but one or more of the child mboxes did. `3rdPartyID` took priority over PCID.

**Best practices:**

* To distinguish between authenticated (logged-in) users and non-authenticated users, use the Adobe Experience Cloud Identity Service (ECID) instead of mbox3rdPartyID.
* Use `mbox3rdPartyId`/`thirdPartyId` if Target is the only Adobe Experience Cloud solution and Customer Attributes is not used. For all other cases, use `setCustomerId`/`customerIds` to send customer IDs.
* Adobe does not recommend using both `mbox3rdPartyId`/`thirdPartyId` and `setCustomerID`/`customerIds` together.
* If both approaches must be used interchangeably, ensure that the first ID in the list used by `setCustomerID`/`customerIds` is what is used by `thirdPartyId`/`mbox3rdPartyId` and vice versa.

**Personas:**

* **developer:** Can send customer IDs to Target with `mbox3rdPartyId` (`thirdPartyId` in the Delivery API payload) or with `setCustomerId`/`customerIds`, and pass the `mbox3rdPartyId` so Target connects it with the PCID. The page states that only one value can be sent with `mbox3rdPartyId`/`thirdPartyId`, and that using both approaches interchangeably for a single visitor can result in incorrect profile merges. Where: "Guardrails".

**Onboarding:**

* **Level:** Intermediate, Experienced
* **First minimal step:** Pass the `mbox3rdPartyId` to Target in the implementation when the visitor logs in.
* **Success check:** Target connects the `mbox3rdPartyId` of the visitor with the Target PCID, updates are synced with the profile store every 5-10 minutes, and the merged profile is maintained when the visitor logs out.

+++

<!-- ai-section-version: 1 | source-hash: c18fd339 -->
