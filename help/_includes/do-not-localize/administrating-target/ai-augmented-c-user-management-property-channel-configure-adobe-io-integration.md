---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** The page explains how to grant existing Adobe I/O integrations access to the workspaces of an organization and assign them a role in Target Premium, using the Adobe Admin Console.

**Intents:**

* Understand why existing Adobe I/O integrations need to be granted access to all workspaces with the desired role.
* Open the Adobe Admin Console and select a product and a workspace (Product Profile).
* Add an existing or new integration in the Integrations tab.
* Select the desired role for a workspace from the Product Role drop-down list.

**Glossary:**

* **Enterprise Permissions** *(product-specific)*: A feature that allows Target customers to use a single organization, but divide it into workspaces for their different teams or workflows. The page states that it facilitates effective scaling of optimization programs across teams.
* **Product Profile** *(product-specific)*: The page uses it as the name of a workspace in the Adobe Admin Console: "the desired workspace (Product Profile)".
* **Product Role** *(product-specific)*: The drop-down list from which you select the desired role for a workspace.

**Guardrails:**

* If the action is not performed, after the Target September 2019 release, the access controls activate and access is limited to the default workspace, if that is how the organization is currently set up.

**Applicability:**

* Applies to Target Premium: the Properties and Permissions functionality is available as part of the Target Premium solution.
* Does not apply to Target Standard without a Target Premium license.

**Terminology:**

* Synonyms: "workspace" = "Product Profile" (the page writes "the desired workspace (Product Profile)").
* Variants: "Integration" tab (Action needed section) and "Integrations" tab (steps) both appear on the page.

**FAQ:**

* **Who needs to take this action?** Customers who currently use APIs for CRUD operations on resources (activities, audiences, offers, and reporting) across all workspaces.
* **What does the action consist of?** Granting the existing Adobe I/O integration access to all workspaces with the desired role, according to the use case. To do so, select each Target Product Profile in the Adobe Admin Console and add the integrations in the Integration tab.
* **What access did integrations have before the September release?** All integrations operated with Approver access, regardless of the choice made from the Product Role drop-down list. The desired role can now be chosen.
* **What happens if the action is not performed?** After the Target September 2019 release, the access controls activate and access is limited to the default workspace, if that is how the organization is currently set up.
* **Is there a downside to setting up integrations in advance?** The page states that there is no adverse reaction to setting up integrations in advance, so the sooner this change is made, the better.
* **How long does the process take?** The page states that, depending on the number of workspaces in the organization, it takes only a few clicks to add an existing integration into workspaces with the desired role.

**Related pages:**

* Target Premium availability of the Properties and Permissions functionality: Target Premium (c-intro/intro.md)
* Description of each role listed in the Product Role drop-down list: Terms and definitions (administrating-target/c-user-management/property-channel/property-channel.md)

**Personas:**

* **admin:** Can open the Adobe Admin Console, select a product and a workspace (Product Profile), and open the Integrations tab. Can add an integration with Add Integration and Save, and select the desired role from the Product Role drop-down list. The page states that if the action is not performed, after the Target September 2019 release, access is limited to the default workspace, if that is how the organization is currently set up. Where: "Grant access and assign roles".

**Onboarding:**

* **Level:** Intermediate, Experienced
* **First minimal step:** Open the Adobe Admin Console.

+++

<!-- ai-section-version: 1 | source-hash: 692f1bdd -->
