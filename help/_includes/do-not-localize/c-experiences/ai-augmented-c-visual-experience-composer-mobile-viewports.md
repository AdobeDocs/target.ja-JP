---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** Mobile viewports display Adobe Target activities at the screen sizes of various devices, so that you can configure them and use them in the Visual Experience Composer (VEC) to preview and build experiences for responsive sites.

**Intents:**

* Configure the mobile viewports that are available when creating experiences.
* Add mobile viewports to an activity to create a responsive experience.
* Preview an activity at each screen size.
* Edit an experience from within mobile viewports.
* Decide between mobile viewports and a multipage activity.
* Find the viewport sizes and device resolutions of popular devices.

**Glossary:**

* **Viewport:** the area of the screen that a web page fills, which is the size of the browser window minus the scroll bars and toolbars. Browsers measure it in CSS pixels.
* **CSS breakpoints:** the specific screen sizes at which a responsive site switches to a different layout.

**Guardrails:**

* The name of a mobile viewport can be up to 36 characters long.
* The screen size of a mobile viewport: the width can be 150 to 968 pixels and the height can be 150 to 1280 pixels.
* Mobile viewports are not available when a redirect offer overlay overlaps them.
* Changes made to an experience from within mobile viewports apply to all viewports and devices, not only to the viewport in use. Editing an experience in the desktop view changes the page for all screen sizes. Target does not currently support viewport-specific page changes.

**Applicability:**

* Applies: a responsive site where the mobile page reuses the elements of the desktop page in a different layout.
* Does not apply: a mobile site that is separate and has its own structure, such as `m.mysite.com`.

**Terminology:**

* Canonical name: Mobile viewports
* Acronym: VEC (Visual Experience Composer)
* Variants: "CSS breakpoints" = "media queries"
* Do not confuse: "viewport size" ≠ "device resolution". On many devices, such as those with retina screens, the viewport is smaller than the advertised device resolution.

**FAQ:**

* When do I use mobile viewports? Use mobile viewports when the site is responsive and the mobile page reuses the elements of the desktop page in a different layout.
* How do I deliver an activity to a particular device? Select the audience for that device in the activity diagram, then edit the page for that device in the Mobile Web Composer.
* How do I run an activity on all devices? Apply no targeting and preview the activity at each screen size with mobile viewports.
* Does an edit made in a mobile viewport apply only to that viewport? No, the change applies to all viewports and devices.
* What happens when I select an operating system for a mobile viewport? If the Enhanced Experience Composer is enabled and an operating system is selected, Target emulates that device when the page is viewed.
* In what order are the mobile viewports listed? The mobile viewports are listed from smallest to largest according to width.

**Troubleshooting:**

* "This viewport is currently associated to one or multiple activities. You need to remove the viewport from those activities before being able to delete it.": this message is displayed when you attempt to delete a mobile viewport that is in use. Remove the viewport from those activities before deleting it.

**Examples:**

* Operating system emulation: if the responsive site has a different look and feel for Android than for iOS, Target mimics that behavior when the Enhanced Experience Composer is enabled and the operating system is selected for the mobile viewport.

**Best practices:**

* Always use the viewport size in Target.
* Consult the device maker's website for the most accurate, up-to-date information on viewport sizes.

**Related pages:**

* For a mobile site that is separate and has its own structure, such as `m.mysite.com`: multipage activity (c-experiences/c-visual-experience-composer/multipage-activity.md)
* For emulating a device when an operating system is selected for a mobile viewport: Enhanced Experience Composer (c-experiences/c-visual-experience-composer/experience-composer-best-practices.md)
* For creating the activity before adding mobile viewports: desired activity (c-activities/activities.md)

**Personas:**

* **marketer:** Can deliver an activity to a particular device by selecting the audience for that device in the activity diagram, then editing the page for that device in the Mobile Web Composer. Can run an activity on all devices by applying no targeting and previewing the activity at each screen size with mobile viewports. The page states that a change made in a mobile viewport applies to all viewports and devices. Where: "FAQ".
* **admin:** Can define the mobile viewports that are available when creating experiences, with a name of up to 36 characters. Can set a width of 150 to 968 pixels and a height of 150 to 1280 pixels. The page states that mobile viewports are not available when a redirect offer overlay overlaps them. Where: "Guardrails".

**Onboarding:**

* **Level:** Intermediate
* **First minimal step:** Select Administration > Visual Experience Composer, then select Add in the Mobile viewports configuration section.
* **Previous:** Create the activity before adding mobile viewports: desired activity (c-activities/activities.md)
* **Next:** The mobile site is separate and has its own structure, such as m.mysite.com: multipage activity (c-experiences/c-visual-experience-composer/multipage-activity.md)

+++

<!-- ai-section-version: 1 | source-hash: 097a0a49 -->
