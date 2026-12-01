---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** This page explains how to edit an existing activity from the Activities page, how to copy an activity when workspaces are used, and which actions apply to legacy activities.

**Intents:**

* Edit an existing activity by stepping through the three-step guided workflow from the More Actions icon.
* Go directly to the Experiences, Targeting, or Goals & Settings step by using the Edit Activity drop-down list.
* Save changes with Save & Close or Save.
* Copy an activity to the same workspace or to another workspace.
* Find the actions available for legacy activities created in Recommendations Classic.

**Glossary:**

* **Workspace** *(product-specific)*: lets an organization assign a specific set of users to a specific set of properties. In many ways, a workspace is similar to a report suite in Adobe Analytics.
* **Legacy activities**: activities created in Recommendations Classic that are displayed in the Activities list.

**Guardrails:**

* The Save as Draft feature is no longer available.
* You cannot currently move an activity from one workspace to another.
* Copied audiences and offers do not appear in the Audiences and Offers lists until the activity is saved and reopened.
* Copied audiences and offers cannot be edited immediately after copying, and customers might see empty content in the VEC for these items during the initial edit session.
* When copying an activity, non-target audiences and offers that are not saved in either the current workspace or the default workspace must be manually replaced, so that only valid, accessible entities are used in the copied activity and errors during editing or delivery are prevented.
* When copying an activity to a new workspace, all associated Target or ad hoc audiences and offers from the original workspace are duplicated using the format `<Entity Name> Copy <Date>` for Target audiences and `<Entity Name>` for ad hoc offers.
* A Recommendations activity cannot be edited directly. To edit it, create a copy of the activity by using Target Premium and save the new activity, which can then be edited as necessary.

**Prerequisites and permissions:**

* Copying activities to the same workspace or to another workspace applies when Enterprise User Permissions is enabled in your environment.
* Workspaces are part of the Properties and Permissions functionality available as part of the Target Premium solution. They are not available in Target Standard without a Target Premium license.

**Applicability:**

* Legacy activities created in Recommendations Classic: the actions Activate, Deactivate, Archive, Copy, and Delete are available.

**Terminology:**

* Acronym: VEC (Visual Experience Composer)

**FAQ:**

* **What happens when I copy an activity within the same workspace or from the default workspace to a non-default workspace?** The Activity Wizard automatically opens. In cross-workspace copies, you might only need to update the activity properties.
* **What happens when I copy an activity from a non-default workspace to another workspace?** The Activity Wizard opens, and some manual input is required to complete the setup.
* **What happens when an activity is copied and Enterprise User Permissions is not enabled in my environment?** All activities open in edit mode before copying.
* **Which options are available to save changes on the Goals & Settings page?** Save & Close saves the changes and displays the Overview page of the activity. Save saves the changes and remains in the VEC, where you can continue to make changes.
* **Where can I find more information now that the Save as Draft feature is no longer available?** See Status under Apply filters to the Activities list.

**Troubleshooting:**

* **Properties might differ between workspaces. This situation might trigger a warning** (activity copied from a non-default workspace to another workspace): in the Form-Based Experience Composer, warnings are displayed directly within the user interface. In the VEC, warnings are visible when you click Configure > Properties; to resolve this issue, click Add/Remove so that only the properties available in the destination workspace are displayed for selection.

**Related pages:**

* Status, referenced where the Save as Draft feature is no longer available: Apply filters to the Activities list (c-activities/activities.md)
* Editing the activity in the VEC: VEC options (c-experiences/c-visual-experience-composer/viztarget-options.md)
* More information about workspaces and the Enterprise User Permissions functionality: Enterprise User Permissions (administrating-target/c-user-management/property-channel/property-channel.md)

**Personas:**

* **marketer:** Can edit an existing activity by stepping through the three-step guided workflow from the More Actions icon. Can also go directly to the Experiences, Targeting, or Goals & Settings step by using the Edit Activity drop-down list. Can save changes with Save & Close or Save. Where: "Intents".

**Onboarding:**

* **Level:** Beginner
* **First minimal step:** From the Activities page, select the More Actions icon next to the activity, then select Edit.
* **Success check:** Target opens the activity in the Visual Experience Composer (VEC) and displays the Experiences page, which is the first step of the workflow.
* **Next:** Edit the activity in the VEC: VEC options (c-experiences/c-visual-experience-composer/viztarget-options.md)

+++

<!-- ai-section-version: 1 | source-hash: 5bd74f0b -->
