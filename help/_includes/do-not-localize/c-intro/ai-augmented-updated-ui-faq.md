---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** This FAQ answers common questions about the updated Target user interface and the Visual Experience Composer (VEC), including the deprecation timeline of the UI version toggle, the limitations of the toggle, and where features moved.

**Intents:**

* Find out when the UI version toggle is removed and which limitations apply while it is available.
* Find where to learn more about the updated Target UI and the updated VEC.
* Understand how the rearrange, resize, move, hide, and remove options of the updated VEC differ from the legacy VEC.
* Collapse the Components, Modifications, and Properties rails to enlarge the Design canvas.
* Find out what changed for statuses, offer creation, offer preview links, and environments in the updated UI.
* Find the pages that describe IP addresses to allowlist and the Adobe Analytics or Customer Journey Analytics integration with Target.

**Glossary:**

* **UI version toggle** *(product-specific)*: A temporary feature that lets you switch between the updated Target UI and the legacy version using a toggle button.
* **Updated Target UI**: The redesigned Adobe Target user interface, new in 2025.
* **Legacy UI**: The previous version of the Target UI, which you can switch back to with the UI version toggle.
* **Visual Experience Composer (VEC)** *(product-specific)*: The composer whose legacy and updated versions differ in their rearrange, resize, move, hide, and remove options.
* **Enhanced Experience Composer (EEC)** *(product-specific)*: A composer that you might need to disable when you use the Adobe Experience Cloud Visual Editing Helper extension.
* **Components, Modifications, and Properties rails**: Rails that you can collapse to expand the Design canvas.
* **Quick Info popover**: The popover where Experience Fragment preview links are available, displayed when you select the information icon of the selected fragment.
* **Activity-only (ad-hoc) offer**: An offer for which users must specify an offer name.

**Guardrails:**

* The UI version toggle is available only during the final phase of the UI rollout. Once the rollout is complete, the toggle will be removed and all users transition permanently to the updated UI.
* Deprecation timeline, as adjusted by the Target team:
  * June 17, 2025: all IMS Organizations have been enabled for the updated Target UI, either for specific users or organization-wide.
  * June 30, 2025: the updated Target UI became the default experience for all IMS Orgs that have enabled the UI version toggle. The toggle remains available through the end of July.
  * July 15 to July 30, 2025: the UI version toggle will be permanently disabled in phases, and affected IMS Orgs are no longer able to revert to the legacy UI.
* Exceptions to the toggle deprecation are reviewed on a case-by-case basis. Delays are granted only briefly (a few days) while blocker issues are resolved.
* Target does not offer the option to delay or customize the timing of the UI migrations. Customers are transitioned in phases, and the rollout schedule is managed by Adobe.
* Visibility of new activities: activities created in the updated UI are not visible if you switch back to the legacy UI.
* Editing existing activities: changes made to existing activities (originally created in the legacy UI) in the updated UI are published to your website, but they are not visible in the legacy UI after you switch back. Only the last updates made from the legacy UI appear there.
* Consistency of activity details: the most recent changes, regardless of the UI, are reflected on your live website, but the legacy UI only shows the latest changes made from within that version.
* The Save as Draft and Syncing states are no longer available in the updated UI.

**Applicability:**

* The updated UI applies to all Target customers, Standard and Premium. No upgraded license or SKU is required.

**Terminology:**

* Canonical name: Visual Experience Composer — Acronym: VEC
* Canonical name: Enhanced Experience Composer — Acronym: EEC
* Canonical name: Customer Journey Analytics — Acronym: CJA
* Canonical name: Analytics for Target — Acronym: A4T
* Variants: "updated UI", "updated Target UI", "new UI", "redesigned user interface"; "legacy UI", "legacy version"
* Do not confuse: "Hide Element" (removes the element from view without deleting it) ≠ "Remove Element" (deletes the element from the page and permanently removes it from the layout)

**FAQ:**

* **Has the timeline for the deprecation of the Target UI version toggle been updated?** Yes. Due to recent issues identified, primarily related to complex customer customizations, the Target team has adjusted the deprecation timeline described under Guardrails.
* **Is the updated UI available to all current Target customers, Standard and Premium?** Yes. No upgraded license or SKU is required.
* **Can customers apply for the UI version toggle to remain for their accounts if they prefer to stay with the legacy UI?** The page states that the toggle is a temporary feature that will be removed once the rollout is complete, and that there are several limitations with using it.
* **Can Adobe delay our migration to the updated UI until the full rollout is complete?** No. Target does not offer the option to delay or customize the timing of the UI migrations.
* **Can I collapse the Components, Modifications, and Properties rails so that I can enlarge the Design panel?** Yes. Select the Show Components icon while the Components rail is open, select the Show Modifications icon while the Modifications rail is open, or select the Show/Hide Properties icon to the right of the Properties rail.
* **Where are Resize, Move, Hide, and Remove located in the updated VEC?** Resize is in the Properties panel under the Size section, Move is in the Properties panel under the Position section, and Hide and Remove are accessible via the Properties panel. Rearrange is streamlined through move forward and move backward actions.
* **How can I tell if an activity was created or edited in the legacy UI or in the updated UI?** There is no visible tag or label in the interface. Differences in layout, structure, or available options can indicate which UI was used, and you can check the activity's change history or consult your implementation logs.
* **Does the environment reset to staging by default on the new Recommendations UI?** No. Environments now default to the last one used by the customer, and you switch environments with the Environment selector in the upper-right corner of the Catalog Search UI.

**Best practices:**

* Adobe strongly recommends using the updated Target UI.
* Adobe recommends planning ahead, as the UI version toggle will be phased out soon.

**Related pages:**

* For a brief overview of the Target UI with links to in-depth information and step-by-step instructions: Understand the Target UI (c-intro/understand-the-target-ui.md)
* For a summary of the key UI changes for Activities, Recommendations, and the VEC: Target Standard/Premium 25.2.1 (February 17, 2025) release notes (r-release-notes/release-notes-for-previous-releases.md)
* For a summary of the key UI changes for the Offers Library: Target Standard/Premium 25.1.1 (January 9, 2025) release notes (r-release-notes/release-notes-for-previous-releases.md)
* For the differences between the legacy and updated versions of the VEC: Visual Experience Composer changes (c-experiences/c-visual-experience-composer/vec-changes.md)
* For the updated VEC UI and its options: Visual Experience Composer options (c-experiences/c-visual-experience-composer/viztarget-options.md)
* For the rollout and deprecation of the temporary UI version toggle: Time-sensitive updates you need to know (r-release-notes/release-notes.md)
* For disabling the Enhanced Experience Composer with the Visual Editing Helper extension: Visual Editing Helper extension (c-experiences/c-visual-experience-composer/r-troubleshoot-composer/visual-editing-helper-extension.md)
* For the Enhanced Experience Composer IP addresses to allowlist: The EEC will not load an internal QA URL that is not accessible on public IP (c-experiences/c-visual-experience-composer/r-troubleshoot-composer/troubleshooting-issues-related-to-the-enhanced-experience-composer-eec.md)
* For the IP addresses used by Recommendations feed-processing servers: IP addresses used by Recommendations feed-processing servers (c-recommendations/c-recommendations-faq/ip-addresses-marketing-cloud.md)
* For enabling the Analytics for Target integration: Analytics for Target (A4T) integration (c-integrating-target-with-mac/a4t/a4t.md)
* For integrating Target reporting in Customer Journey Analytics: Target reporting in Adobe Customer Journey Analytics (c-integrating-target-with-mac/cja/target-reporting-in-cja.md)

**Personas:**

* **marketer:** Can collapse the Components, Modifications, and Properties rails to enlarge the Design canvas, using the Show Components icon, the Show Modifications icon, or the Show/Hide Properties icon. Can use Hide Element to remove an element from view without deleting it, and Remove Element to delete it from the page. The page states that activities created in the updated UI are not visible if you switch back to the legacy UI. Where: "FAQ".
* **admin:** Can follow the deprecation timeline of the UI version toggle. The dates are June 17, 2025 for all IMS Organizations enabled, June 30, 2025 for the default experience, and July 15 to July 30, 2025 for the phased permanent disabling. The page states that Target does not offer the option to delay or customize the timing of the UI migrations, and that no upgraded license or SKU is required. Where: "Deprecation timeline".
* **developer:** Can use the Properties panel to set Min/Max Width and Height, overflow behavior, and Object Fit options in the Size section. Can set the element position, the z-index, and a positioning type in the Position section. Can add custom inline styles in the Properties rail. Can check the activity's change history or the implementation logs to tell which UI was used. Where: "How does the updated VEC handle the rearrange, resize, move, hide, and remove options and how do these options differ from the legacy VEC?".

**Onboarding:**

* **Level:** Intermediate
* **First minimal step:** Select the Show Components icon while the Components rail is open to collapse the rail and enlarge the Design canvas.
* **Success check:** The Design canvas is enlarged after you collapse the Components, Modifications, or Properties rail.
* **Previous:** For a brief overview of the Target UI with links to in-depth information and step-by-step instructions: Understand the Target UI (c-intro/understand-the-target-ui.md)
* **Next:** For the differences between the legacy and updated versions of the VEC: Visual Experience Composer changes (c-experiences/c-visual-experience-composer/vec-changes.md); For the updated VEC UI and its options: Visual Experience Composer options (c-experiences/c-visual-experience-composer/viztarget-options.md)

+++

<!-- ai-section-version: 1 | source-hash: e1f62429 -->
