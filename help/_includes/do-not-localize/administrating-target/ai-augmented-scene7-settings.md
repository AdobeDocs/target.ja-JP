---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** Explains how the Scene7 Configuration tab under Administration connects Adobe Target to Adobe Dynamic Media Classic (formerly Scene7) so that Experience Cloud assets can be used in image offers and swap-image workflows.

**Intents:**

* Connect Target to Dynamic Media Classic (Scene7) from Administration > Scene7 Configuration.
* Understand what the integration enables: Digital Asset Management (DAM) in the Content Library and the Swap Image offer option in the activity workflow.
* Identify which assets the integration covers.
* Enter the Dynamic Media Classic account information: Region, Adhoc folder, Email address and Password.
* Understand why Swap Image offer is not available during activity creation.

**Glossary:**

* **Scene7 Configuration** *(product-specific)*: the tab under Administration used to connect Target to Dynamic Media Classic.
* **Dynamic Media Classic (Scene7)** *(product-specific)*: Adobe Dynamic Media Classic, formerly Scene7, the product that Target connects to through this integration.
* **Swap Image offer** *(product-specific)*: the option that appears in the activity workflow, including in the Visual Experience Composer and Form-Based Experience Composer, when Scene7 Configuration is set up.
* **Adhoc folder**: the field that holds the location for the content outside the Target folder that is manually uploaded to Dynamic Media.

**Guardrails:**

* The integration delivers the assets that are part of activities from the Experience Cloud assets folder. It does not expose every asset in Dynamic Media Classic for use in Target activities.
* Dynamic Media storage URLs and published delivery URLs are different. The page states that delivery fails when offers are built from storage links.
* A published URL cannot be obtained for an image uploaded to the Experience Cloud for use outside Target targeting workflows, because that use is not permitted under contract.
* Adobe no longer provisions restricted-use, no-charge Dynamic Media Classic accounts for new Target customers or new users.

**Prerequisites and permissions:**

* An existing Dynamic Media account, entered on the Scene7 Configuration page with its credentials.

**Terminology:**

* Canonical name: Dynamic Media Classic (Scene7) — variants: Adobe Dynamic Media Classic, Scene7
* Canonical name: Adobe Target — Acronym: AT — variants: Target
* Canonical name: Digital Asset Management — Acronym: DAM
* Canonical name: Visual Experience Composer — Acronym: VEC
* Do not confuse: "storage URLs" ≠ "published delivery URLs"

**FAQ:**

* **What does the Scene7 Configuration tab do?** It connects Adobe Target to Adobe Dynamic Media Classic (formerly Scene7), brings Digital Asset Management (DAM) into the Content Library, and enables image-swap workflows in activities.
* **Why is Swap Image offer not available during activity creation?** When Scene7 Configuration is not configured, Swap Image offer is not available during activity creation.
* **Can I use every Dynamic Media Classic asset in Target activities?** No. The integration delivers the assets that are part of activities from the Experience Cloud assets folder, not every asset in Dynamic Media Classic.
* **How do I reference a public image URL directly in an offer or custom code?** Host the image on the own web servers of the organization and use that URL.
* **Where do I manage image offers after configuration?** In the Offers library.

**Related pages:**

* How this tab fits with the other administration tasks: Get started with administering Target (administrating-target/administrating-target.md)
* Locating Administration in the interface: Understand the Target UI (c-intro/understand-the-target-ui.md)
* Where Swap Image offer appears in the activity workflow: Visual Experience Composer and Form-Based Experience Composer (c-experiences/experiences.md)
* Swap behavior in the VEC: Visual Experience Composer options (c-experiences/c-visual-experience-composer/viztarget-options.md)
* Managing image offers in the Offers library: Manage content (c-experiences/c-manage-content/manage-content.md)

**Personas:**

* **admin:** Can connect Adobe Target to Dynamic Media Classic (Scene7) by selecting Administration > Scene7 Configuration, entering Region, Adhoc folder, Email address and Password, and selecting Submit. The page states that Adobe no longer provisions restricted-use, no-charge Dynamic Media Classic accounts for new Target customers or new users. Where: "Configure Scene7 in Target".

**Onboarding:**

* **Level:** Intermediate
* **First minimal step:** Select Administration > Scene7 Configuration.
* **Success check:** The Swap Image offer option appears in the activity workflow, including in the Visual Experience Composer and Form-Based Experience Composer.
* **Previous:** To see how this tab fits with the other administration tasks: Get started with administering Target (administrating-target/administrating-target.md); To locate Administration in the interface: Understand the Target UI (c-intro/understand-the-target-ui.md)
* **Next:** To manage image offers in the Offers library after configuration: Manage content (c-experiences/c-manage-content/manage-content.md); For swap behavior in the VEC: Visual Experience Composer options (c-experiences/c-visual-experience-composer/viztarget-options.md)

+++

<!-- ai-section-version: 1 | source-hash: d0d5855d -->
