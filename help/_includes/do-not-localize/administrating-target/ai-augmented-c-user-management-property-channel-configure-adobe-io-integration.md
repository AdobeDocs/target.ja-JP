---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** This page explains how to grant existing Adobe I/O integrations access to the workspaces of an Adobe Target organization and assign them a role through Enterprise Permissions in the Adobe Admin Console.

**Intents:**

* Choose the workspaces to which an Adobe I/O integration can be applied.
* Apply a role to an Adobe I/O integration.
* Grant an existing Adobe I/O integration access to all workspaces with the desired role, by selecting each Target Product Profile in the Adobe Admin Console and adding the integration in the Integrations tab.
* Add a new integration to a workspace (Product Profile) in the Adobe Admin Console.

**Glossary:**

* **Enterprise Permissions** *(product-specific)*: A Target feature that allows Target customers to use a single organization, but divide it into workspaces for their different teams or workflows.
* **Workspace:** A division of a Target organization for a team or workflow.
* **Approver** *(product-specific)*, role in the Product Role drop-down list: Can create, edit, and activate or stop activities.
* **Editor** *(product-specific)*, role in the Product Role drop-down list: Can create and edit activities before they are live, but cannot approve the launch of an activity.
* **Observer** *(product-specific)*, role in the Product Role drop-down list: Can view activities, but cannot create or edit them.
* **Publisher** *(product-specific)*, role in the Product Role drop-down list: Similar to the Observer role (can view activities, but cannot create or edit them), with the additional permission to activate activities.

**Applicability:**

* Applies: the Properties and Permissions functionality, as part of the Target Premium solution.
* Does not apply: the Properties and Permissions functionality in Target Standard without a Target Premium license.

**Terminology:**

* Canonical name: Enterprise Permissions
* Canonical name: workspace (variant: Product Profile)
* Canonical name: Adobe I/O integration (variants: integration, integration account)

**FAQ:**

* Who needs to grant their existing Adobe I/O integration access to all workspaces with the desired role? Customers who are currently leveraging APIs for CRUD operations on resources (activities, audiences, offers, and reporting) across all workspaces.
* How do I grant an existing Adobe I/O integration access to all workspaces? Select each Target Product Profile in the Adobe Admin Console and add the integration(s) in the Integration tab.
* What happens if this action is not performed? After the Target September 2019 release, the access controls activate and you will observe access to just the default workspace if that is how you are currently set up.
* Is there an adverse reaction to setting up integrations in advance? No, there is no adverse reaction to setting up integrations in advance.
* Which access did integrations use prior to the September release? All integrations operated using Approver access, regardless of the choice made from the Product Role drop-down list.

**Examples:**

* Grant the Adobe I/O integration access to all workspaces with the Observer role for reporting purposes with no rights to create or edit resources.
* Grant the Adobe I/O integration access to select workspaces with the appropriate role to allow a central team to make API-driven changes in only a few workspaces.
* Allow each team owning its workspace to have its own integration whenever the team is ready to explore APIs and choose the role accordingly.
* Mix and match any of the above scenarios.

**Best practices:**

* The sooner you make the change that grants existing integrations access to workspaces with the desired role, the better.

**Personas:**

* **admin:** Can grant Adobe I/O integrations access to workspaces in the Adobe Admin Console by selecting the Products tab, the desired product, the workspace (Product Profile) and the Integrations tab. Can add a new integration with Add Integration, select the integration and select Save. Can choose the role for that workspace from the Product Role drop-down list: Approver, Editor, Observer or Publisher. The page states that if this action is not performed after the Target September 2019 release, you will observe access to just the default workspace if that is how you are currently set up. Where: "Grant Adobe I/O integrations access to workspaces and assign roles".

**Onboarding:**

* **Level:** Intermediate, Experienced
* **First minimal step:** Open the Adobe Admin Console, select the Products tab, then select the name of the desired product.

+++

<!-- ai-section-version: 1 | source-hash: 448db11c -->
