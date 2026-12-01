---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** This FAQ answers questions about the redesigned Adobe Target user interface and the Visual Experience Composer (VEC), including navigation changes, feature placements, and the deprecation of the temporary UI version toggle.

**Intents:**

* Find out how the deprecation timeline of the UI version toggle was adjusted and which limitations apply when using the toggle.
* Check whether the updated UI is available to all Target customers, Standard and Premium.
* Locate how the updated VEC handles the rearrange, resize, move, hide, and remove options compared with the legacy VEC.
* Find out whether the Components, Modifications, and Properties rails can be collapsed to enlarge the Design canvas.
* Find where to look for the IP addresses to allowlist, and how the environment is selected in the Recommendations UI.

**Glossary:**

* **UI version toggle** *(product-specific)*: a temporary feature that lets you switch between the updated Target UI and the legacy version using a toggle button.
* **Rearrange** *(product-specific)*: in the legacy VEC, an option that used an overlay to let users reposition an element within its sibling group, limited to changing the order among sibling elements. In the updated VEC, this is handled through move forward and move backward actions, which shift an element forward or backward in the stacking order, both horizontally and vertically.
* **Resize** *(product-specific)*: in the updated VEC, located in the Properties panel under the Size section, where users adjust an element's width and height directly. Advanced settings include Min/Max Width & Height controls, Overflow behavior settings, and Object Fit options for media elements.
* **Move** *(product-specific)*: in the updated VEC, located in the Properties panel under the Position section, where users set the element's position (for example, absolute, relative, fixed), define the z-index for layering, and choose a positioning type.
* **Hide Element** *(product-specific)*: in the Properties panel, removes the selected element from view without deleting it.
* **Remove Element** *(product-specific)*: in the Properties panel, deletes the selected element from the page and permanently removes it from the layout.
* **Quick Info popover** *(product-specific)*: displays the Experience Fragment preview links, when you click the information icon corresponding to the selected fragment.
* **Environment selector** *(product-specific)*: located in the upper-right corner of the Catalog Search UI; environments now default to the last one used by the customer.

**Guardrails:**

* UI version toggle: it is available only during the final phase of the UI rollout. Once the rollout is complete, the toggle will be removed and all users transition permanently to the updated UI.
* UI version toggle timeline: on June 17, 2025, all IMS Organizations were enabled for the updated Target UI, either for specific users or organization-wide. On June 30, 2025, the updated Target UI became the default experience for all IMS Orgs that have enabled the UI version toggle. From July 15 to July 30, 2025, the toggle is permanently disabled in phases, and affected IMS Orgs are no longer able to revert to the legacy UI. Exceptions are reviewed on a case-by-case basis, and delays to the toggle deprecation are granted only briefly (a few days) while blocker issues are resolved.
* UI version toggle, visibility of new activities: activities created in the updated UI are not visible if you switch back to the legacy UI.
* UI version toggle, editing existing activities: changes made to existing activities (originally created in the legacy UI) while using the updated UI are published to your website, but they are not visible in the legacy UI if you switch back; only the last updates made from the legacy UI appear there.
* UI version toggle, consistency of activity details: the most recent changes, regardless of which UI you use, are reflected on your live website, but the legacy UI only shows the latest changes made from within that version.
* Target does not offer the option to delay or customize the timing of the UI migrations. Customers are transitioned in phases, and the rollout schedule is managed by Adobe.
* Offer Library UI: it requires consistent attribute definitions for all offers. When creating an activity-only (ad-hoc) offer, users must also specify an offer name.

**Applicability:**

* The updated UI applies to all Target customers, Standard and Premium. No upgraded license or SKU is required.

**Terminology:**

* Canonical name: updated Target UI (also "redesigned user interface"); contrasts with the legacy UI.
* "UI version toggle" = "toggle button" = "toggle switch".
* "activity-only offer" = "ad-hoc offer".
* Acronym: VEC (Visual Experience Composer)
* Acronym: EEC (Enhanced Experience Composer)
* Acronym: AA (Adobe Analytics)
* Acronym: CJA (Customer Journey Analytics)
* Acronym: A4T (Analytics for Target)
* Do not confuse: "legacy VEC" ≠ "updated VEC"; "legacy UI" ≠ "updated UI".

**FAQ:**

* **Is the updated UI available to all current Target customers, Standard and Premium?** Yes. The updated UI is available to all Target customers, Standard and Premium, and no upgraded license or SKU is required.
* **Can customers apply for the UI version toggle to remain for their accounts if they prefer to stay with the legacy UI?** The UI version toggle is a temporary feature available only during the final phase of the UI rollout. Once the rollout is complete, the toggle will be removed and all users will transition permanently to the updated UI.
* **How complex is it to connect Adobe Analytics or Customer Journey Analytics to Target?** It can range from moderate to advanced effort, depending on your current setup. If you are using Adobe Experience Platform and have implemented the Platform Web SDK, the integration is more streamlined, while legacy implementations using at.js or AppMeasurement may require additional configuration.
* **How does the updated VEC handle the rearrange, resize, move, hide, and remove options?** Rearrange is streamlined through move forward and move backward actions, Resize is in the Properties panel under the Size section, Move is under the Position section, and Hide and Remove are accessible in the Properties panel.
* **Are the Save as Draft and Syncing states still available?** No. With the latest updates to the user interface, the Save as Draft and Syncing states are no longer available.
* **How can I tell if an activity was created or edited in the legacy UI or in the updated UI?** There is no visible tag or label in the interface. Differences in layout, structure, or available options (such as enhanced targeting or preview features) can indicate which UI was used, and you can check the activity's change history or consult your implementation logs.

**Troubleshooting:**

* When using the Adobe Experience Cloud Visual Editing Helper extension, you might need to disable the Enhanced Experience Composer (EEC) when editing existing activities with the updated UI.

**Related pages:**

* Overview of the updated Target UI and links to more in-depth information and step-by-step instructions: Understand the Target UI (c-intro/understand-the-target-ui.md)
* Summary of the key UI changes in Target for Activities, Recommendations, and the Visual Experience Composer (VEC): Target Standard/Premium 25.2.1 (February 17, 2025) release notes (r-release-notes/release-notes-for-previous-releases.md)
* Summary of the key UI changes in Target for the Offers Library: Target Standard/Premium 25.1.1 (January 9, 2025) release notes (r-release-notes/release-notes-for-previous-releases.md)
* Differences between the legacy and updated versions of the VEC: Visual Experience Composer changes (c-experiences/c-visual-experience-composer/vec-changes.md)
* The updated VEC UI and its options: Visual Experience Composer options (c-experiences/c-visual-experience-composer/viztarget-options.md)
* Rollout and deprecation of the temporary UI version toggle: Time-sensitive updates you need to know (r-release-notes/release-notes.md)
* Statuses, now that the Save as Draft and Syncing states are no longer available: Apply filters to the Activities list (c-activities/activities.md)
* Disabling the Enhanced Experience Composer when using the Visual Editing Helper extension: Visual Editing Helper extension (c-experiences/c-visual-experience-composer/r-troubleshoot-composer/visual-editing-helper-extension.md)
* IP addresses to allowlist for the Enhanced Experience Composer (EEC): The EEC will not load an internal QA URL that is not accessible on public IP (c-experiences/c-visual-experience-composer/r-troubleshoot-composer/troubleshooting-issues-related-to-the-enhanced-experience-composer-eec.md)
* IP addresses to allowlist for Recommendations: IP addresses used by Recommendations feed-processing servers (c-recommendations/c-recommendations-faq/ip-addresses-marketing-cloud.md)
* Connecting Adobe Analytics or Customer Journey Analytics to Target: Analytics for Target (A4T) integration (c-integrating-target-with-mac/a4t/a4t.md)
* Connecting Adobe Analytics or Customer Journey Analytics to Target: Target reporting in Adobe Customer Journey Analytics (c-integrating-target-with-mac/cja/target-reporting-in-cja.md)

**Personas:**

* **marketer:** Can use the updated VEC Properties panel: Resize under the Size section to adjust an element's width and height, and Move under the Position section to set the element's position, define the z-index and choose a positioning type. Can select Hide Element to remove an element from view without deleting it, or Remove Element to delete it from the page. Where: "Glossary".
* **admin:** Can follow the UI version toggle timeline: on June 17, 2025, all IMS Organizations were enabled for the updated Target UI, either for specific users or organization-wide, and on June 30, 2025, it became the default for IMS Orgs that have enabled the toggle. From July 15 to July 30, 2025, the toggle is permanently disabled in phases, and exceptions are reviewed on a case-by-case basis. The page states that Target does not offer the option to delay or customize the timing of the UI migrations. Where: "Guardrails".
* **developer:** Can find the IP addresses to allowlist for the Enhanced Experience Composer (EEC) and for Recommendations feed-processing servers. Can also find the Analytics for Target (A4T) integration and Target reporting in Adobe Customer Journey Analytics pages for connecting Adobe Analytics or Customer Journey Analytics to Target. Where: "Related pages".

**Onboarding:**

* **Level:** Intermediate
* **First minimal step:** While the Components rail is open, select the Show Components icon to collapse the rail and enlarge the Design canvas.
* **Next:** Get familiarized with Target and find in-depth information: Understand the Target UI (c-intro/understand-the-target-ui.md); See the differences between the legacy and updated VEC: Visual Experience Composer changes (c-experiences/c-visual-experience-composer/vec-changes.md)

+++

<!-- ai-section-version: 1 | source-hash: 451f8079 -->
