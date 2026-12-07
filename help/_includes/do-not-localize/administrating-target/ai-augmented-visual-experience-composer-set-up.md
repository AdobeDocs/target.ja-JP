---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** The page explains how to set the account-wide defaults of the Visual Experience Composer (VEC) under Administration: the general settings, the mobile viewport configuration, and the CSS selectors.

**Intents:**

* Open the configuration page of the Visual Experience Composer under Administration.
* Set the default URL that the Visual Experience Composer opens when an experience is set up for a new activity.
* Enable or disable the Enhanced Experience Composer, mixed content loading, and the generation of experience snapshots.
* Add a mobile viewport to use when previewing experiences.
* Choose whether Target generates CSS selectors from element IDs, element classes, or both, and override that choice per activity.

**Glossary:**

* **Visual Experience Composer (VEC):** The Adobe Target tool in which authors build or preview experiences. *(product-specific)*
* **Default URL:** The default page, such as the home page, that the Visual Experience Composer opens whenever an experience is set up for a new activity.
* **Enhanced Experience Composer (EEC):** The version of the Visual Experience Composer that allows editing on iFrame-busting sites and sites with mixed content. It can also be enabled at the activity level. *(product-specific)*
* **Load Mixed Content:** A setting that enables mixed content while opening a website with the Enhanced Experience Composer and avoids the extra overhead of loading static resources through Target proxy servers.
* **Experience snapshots:** Thumbnails of the experiences, generated in the activity workflow diagram.
* **Mobile viewport:** A device added to use when previewing experiences. Each device has an associated audience.
* **CSS selectors:** Selectors that Target generates for content delivery. The options in the CSS Selectors section help Target understand the structure of the site.

**Guardrails:**

* If no default URL is set, a URL must be entered for each activity when it is created.
* Some sites might not be compatible with the Enhanced Experience Composer.
* The Enhanced Experience Composer is not supported in Safari.
* The Enhanced Experience Composer choice does not affect activity delivery on sites.
* By default, Target generates selectors based on element IDs on the page, and only uses element IDs unless Use element classes is also selected.
* Selector accuracy is generally highest when using IDs, lower when using classes, and lowest when neither option is selected.

**Prerequisites and permissions:**

* The Mobile Viewport Configuration settings are a Target Premium feature.

**Applicability:**

* Applies: the settings on this page apply to the entire Target account.
* Applies: the settings apply whenever authors build or preview experiences in the VEC.
* Does not apply: per-activity CSS selector overrides are not available in Automated Personalization or Multivariate Testing activities.

**Terminology:**

* Canonical name: Visual Experience Composer — Acronym: VEC.
* Canonical name: Enhanced Experience Composer — Acronym: EEC — variant: "enhanced version".
* Canonical name: Adobe Target — Acronym: AT — variant: "Target".
* Variant: the Administration menu was formerly called "Setup" (stated in the training video section of the page).
* **Do not confuse:** "Enhanced Experience Composer" ≠ "original Visual Experience Composer" (deselecting Enable Enhanced Experience Composer reverts to the original).
* **Do not confuse:** "Use element IDs" ≠ "Use element classes" (two separate options; one or both can be chosen).

**FAQ:**

* **Where do I open the configuration page?** Click Administration > Visual Experience Composer.
* **What happens if I do not set a default URL?** A URL must be entered for each activity when it is created.
* **Does the Enhanced Experience Composer setting affect activity delivery on sites?** No. Activity delivery on sites is not affected by this choice.
* **Can I override the CSS selector setting for one activity?** Yes. Click the Settings gear icon and select CSS Selectors. This is not available in Automated Personalization or Multivariate Testing activities.
* **Which CSS selector option does Target use by default?** By default, Target only uses element IDs.
* **What does a mobile viewport need?** A descriptive name, a width and a height, and an operating system.

**Examples:**

* Load Mixed Content is helpful when the Content Security Policy (CSP) headers of the site allow loading mixed content without proxy servers while the Enhanced Experience Composer is enabled.
* Load Mixed Content is helpful when an HTTP website faces increased load time in the Enhanced Experience Composer because JavaScript, images, and so forth take longer to load through the proxy.
* Use element classes is useful when the page is designed to use classes to identify elements, such as a page built with Adobe Experience Manager.

**Related pages:**

* For more information on the Enhanced Experience Composer not being supported in Safari: Troubleshooting the Visual Experience Composer (c-experiences/c-visual-experience-composer/r-troubleshoot-composer/troubleshoot-composer.md)
* To enable the Enhanced Experience Composer at the activity level: Learn how to enable the Enhanced Experience Composer at the activity level (c-experiences/c-visual-experience-composer/experience-composer-best-practices.md)
* For the Target Premium feature that includes the Mobile Viewport Configuration settings: Target Premium (c-intro/intro.md)
* For preview and audience details of mobile viewports: Learn how to use mobile viewports for responsive experiences (c-experiences/c-visual-experience-composer/mobile-viewports.md)
* For selector behavior and troubleshooting: Element selectors used in the Visual Experience Composer (c-experiences/c-visual-experience-composer/vec-selectors.md)

**Personas:**

* **admin:** Can open Administration > Visual Experience Composer to set account-wide defaults that apply to the entire Target account whenever authors build or preview experiences in the VEC. Can set a Default URL, enable or deselect Enable Enhanced Experience Composer, enable Load Mixed Content, and generate or disable experience snapshots in the activity flow diagram. Can add a mobile viewport with a descriptive name, width, height and operating system, and choose Use element IDs, Use element classes or both for CSS selectors. The page states that the Enhanced Experience Composer is not supported in Safari, and that per-activity CSS selector overrides are not available in Automated Personalization or Multivariate Testing activities. Where: "General settings".

**Onboarding:**

* **Level:** Intermediate
* **First minimal step:** Select Administration > Visual Experience Composer to open the configuration page.
* **Next:** To preview and see audience details of the mobile viewports you add: Learn how to use mobile viewports for responsive experiences (c-experiences/c-visual-experience-composer/mobile-viewports.md); For selector behavior and troubleshooting of CSS selectors: Element selectors used in the Visual Experience Composer (c-experiences/c-visual-experience-composer/vec-selectors.md)

+++

<!-- ai-section-version: 1 | source-hash: a81aec44 -->
