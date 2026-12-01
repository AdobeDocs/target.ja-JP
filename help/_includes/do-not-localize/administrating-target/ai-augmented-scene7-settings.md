---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** The Scene7 Configuration tab under Administration connects Adobe Target to Adobe Dynamic Media Classic (formerly Scene7) so that Digital Asset Management (DAM) is available in the Content Library and image-swap workflows are enabled in activities.

**Intents:**

* Connect Adobe Target to Adobe Dynamic Media Classic (Scene7) from Administration > Scene7 Configuration.
* Enter the Dynamic Media Classic account information: Region, Adhoc folder, Email address and Password.
* Understand which assets the integration delivers in Target activities.
* Understand why the Swap Image offer option is available or not available during activity creation.
* Know which image URLs to use, and which not to use, in offers and custom code.

**Glossary:**

* **Scene7 Configuration** *(product-specific)*: the tab under Administration used to connect Adobe Target to Adobe Dynamic Media Classic.
* **Swap Image offer** *(product-specific)*: an option that appears in the activity workflow, including in the Visual Experience Composer and Form-Based Experience Composer, when Scene7 Configuration is set up.
* **Region** *(field)*: the region for your Dynamic Media account: North America, Europe, or Asia.
* **Adhoc folder** *(field)*: the location for content outside the Target folder that you manually upload to Dynamic Media.

**Guardrails:**

* If Scene7 Configuration is not configured, Swap Image offer is not available during activity creation.
* The integration delivers assets that are part of activities from the Experience Cloud assets folder. It does not expose every asset in Dynamic Media Classic for use in Target activities; only assets uploaded to the Experience Cloud assets folder (and workflows supported by this integration) are in scope.
* Do not build offers from Dynamic Media storage links; delivery fails. Use image offers and swap-image workflows instead.
* To reference a public image URL directly in an offer or custom code, host the image on your own web servers and use that URL. You cannot obtain a published URL for an Experience Cloud-uploaded image for use outside Target targeting workflows; that use is not permitted under contract.
* Adobe no longer provisions restricted-use, no-charge Dynamic Media Classic accounts for new Target customers or new users. If your organization already has sign-in credentials for this integration, they continue to work. For account questions, contact your Adobe representative.

**Terminology:**

* Canonical name: Dynamic Media Classic (formerly Scene7)
* Acronym: DAM (Digital Asset Management)
* Do not confuse: "Dynamic Media storage URLs" ≠ "Dynamic Media published delivery URLs"

**FAQ:**

* **Where do I configure the Dynamic Media Classic (Scene7) integration in Target?** Click Administration > Scene7 Configuration, enter your Dynamic Media Classic account information, and click Submit.
* **Which fields do I enter on the Scene7 Configuration page?** Region, Adhoc folder, Email address and Password; the email address and password are the ones used to sign in to Dynamic Media Classic (Scene7).
* **Why is Swap Image offer not available when I create an activity?** If Scene7 Configuration is not configured, Swap Image offer is not available during activity creation.
* **Can authors use every asset of Dynamic Media Classic in Target activities?** No. The integration does not expose every asset in Dynamic Media Classic for use in Target activities; only assets uploaded to the Experience Cloud assets folder (and workflows supported by this integration) are in scope.
* **Where do I manage image offers after configuration?** In the Offers library.

**Related pages:**

* For how the Scene7 Configuration tab fits with other administration tasks: How Do I Administer Target? (administrating-target/administrating-target.md)
* To locate Administration in the interface: Understand the Target UI (c-intro/understand-the-target-ui.md)
* For where the Swap Image offer option appears in the activity workflow: Visual Experience Composer and Form-Based Experience Composer (c-experiences/experiences.md)
* For swap behavior in the VEC: Visual Experience Composer options (c-experiences/c-visual-experience-composer/viztarget-options.md)
* To manage image offers in the Offers library after configuration: Manage content (c-experiences/c-manage-content/manage-content.md)

**Personas:**

* **admin:** Can connect Adobe Target to Dynamic Media Classic (Scene7) by selecting Administration > Scene7 Configuration, entering the account information (Region, Adhoc folder, Email address and Password), and selecting Submit. Region is North America, Europe, or Asia. Where: "Configure Scene7 in Target".

**Onboarding:**

* **Level:** Intermediate
* **First minimal step:** Select Administration > Scene7 Configuration.
* **Next:** After configuration, to manage image offers in the Offers library: Manage content (c-experiences/c-manage-content/manage-content.md)

+++

<!-- ai-section-version: 1 | source-hash: e4cf9552 -->
