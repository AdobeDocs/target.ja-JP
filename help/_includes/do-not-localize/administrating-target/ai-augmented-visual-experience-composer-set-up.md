---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** This page explains how to set account-wide defaults for the Adobe Target Visual Experience Composer (VEC) from the Visual Experience Composer tab under Administration: general settings, mobile viewport configuration, and CSS selectors.

**Intents:**
* Open the Visual Experience Composer configuration page under Administration.
* Set the default URL used by the Visual Experience Composer.
* Enable or deselect the Enhanced Experience Composer and the Load Mixed Content option.
* Turn experience snapshots in the activity flow diagram on or off.
* Add a mobile viewport to preview experiences (Target Premium).
* Choose how Target generates CSS selectors (element IDs, element classes, or both).

**Glossary:**
* **Default URL** *(product-specific)*: the default page, such as your home page, used whenever you set up an experience for each new activity.
* **Enhanced Experience Composer (EEC)** *(product-specific)*: a version of the Visual Experience Composer that allows editing on iFrame-busting sites and sites with mixed content.
* **Load Mixed Content** *(product-specific)*: an option that enables mixed content while opening a website using the Enhanced Experience Composer, which avoids the extra overhead of loading static resources via Target proxy servers.
* **Experience snapshots** *(product-specific)*: thumbnails generated for your experiences in the activity workflow diagram.
* **Mobile viewport** *(product-specific)*: a device added to use when previewing experiences; each device has an associated audience.
* **Use element IDs** and **Use element classes** *(product-specific)*: the CSS selector options that help Target understand your site's structure to generate better CSS selectors for content delivery.

**Guardrails:**
* The Enhanced Experience Composer is not supported in Safari.
* Some sites might not be compatible with the Enhanced Experience Composer.
* Per-activity overrides of the CSS selectors setting are not available in Automated Personalization or Multivariate Testing activities.

**Prerequisites and permissions:**
* The Mobile Viewport Configuration settings are a Target Premium feature.

**Applicability:**
* Applies: settings on this page apply to the entire Target account.

**Terminology:**
* Canonical name: Visual Experience Composer
* Acronym: VEC (Visual Experience Composer)
* Canonical name: Enhanced Experience Composer
* Acronym: EEC (Enhanced Experience Composer)
* Variant: the original Visual Experience Composer (the version used when the Enhanced Experience Composer option is deselected)
* Acronym: CSP (Content Security Policy)
* Variant: the Administration menu was formerly called Setup

**FAQ:**
* Where do I open the Visual Experience Composer configuration page? Click Administration > Visual Experience Composer.
* What happens if I do not set a default URL? You must enter a URL for each activity when you create it.
* Does deselecting Enable Enhanced Experience Composer affect activity delivery on sites? Activity delivery on sites is not affected by this choice.
* Can I enable the Enhanced Experience Composer at the activity level? Yes, you can also enable it at the activity level.
* Can I override the Use element classes setting per activity? You can override this setting per activity by clicking the Settings gear icon and selecting CSS Selectors, but per-activity overrides are not available in Automated Personalization or Multivariate Testing activities.
* Which element selectors does Target use by default? By default, Target generates selectors based on element IDs on the page.

**Examples:**
* Load Mixed Content is helpful if your Content Security Policy (CSP) headers allow loading mixed content without the use of proxy servers with the EEC enabled.
* Load Mixed Content is helpful if your HTTP website faces increased load time in the EEC, wherein JavaScript, images, and so forth take longer to load via proxy.

**Best practices:**
* Deselect Use element IDs if the same ID is used for multiple elements or if the element ID might change on page load.
* If your site uses few IDs, or duplicates IDs on the same page, then using classes might be a better option.
* If your page is designed to use classes to identify elements, such as a page built with Adobe Experience Manager, you should also select Use element classes.
* Test your page in the VEC to confirm that selectors are correct.
* Disabling experience snapshots might result in faster performance for some users.

**Related pages:**
* For Target Premium: Target Premium (c-intro/intro.md)
* For more information on the Enhanced Experience Composer: Troubleshooting the Visual Experience Composer (c-experiences/c-visual-experience-composer/r-troubleshoot-composer/troubleshoot-composer.md)
* To enable the Enhanced Experience Composer at the activity level: Learn how to enable the Enhanced Experience Composer at the activity level (c-experiences/c-visual-experience-composer/experience-composer-best-practices.md)
* For preview and audience details of mobile viewports: Learn how to use mobile viewports for responsive experiences (c-experiences/c-visual-experience-composer/mobile-viewports.md)
* For selector behavior and troubleshooting: Element selectors used in the Visual Experience Composer (c-experiences/c-visual-experience-composer/vec-selectors.md)

**Personas:**

* **admin:** Can set the Default URL, enable or deselect Enable Enhanced Experience Composer, enable Load Mixed Content to enable mixed content while opening a website using the Enhanced Experience Composer, and generate or disable experience snapshots in the activity flow diagram. The page states that the Enhanced Experience Composer is not supported in Safari. Where: "General settings".

**Onboarding:**

* **Level:** Intermediate
* **First minimal step:** Select Administration > Visual Experience Composer to open the configuration page.
* **Next:** For preview and audience details of mobile viewports: Learn how to use mobile viewports for responsive experiences (c-experiences/c-visual-experience-composer/mobile-viewports.md); For selector behavior and troubleshooting: Element selectors used in the Visual Experience Composer (c-experiences/c-visual-experience-composer/vec-selectors.md)

+++

<!-- ai-section-version: 1 | source-hash: bc9e8c48 -->
