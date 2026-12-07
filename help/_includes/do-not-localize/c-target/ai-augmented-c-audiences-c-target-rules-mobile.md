---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** The page explains how to create an Adobe Target audience that targets mobile devices with the Mobile category of the audience builder, how DeviceAtlas-based mobile targeting works, and what to consider for iOS, Safari and custom scripts.

**Intents:**

* Create an audience that targets mobile devices based on the device that visitors use.
* Choose among the mobile device properties offered by the Mobile category.
* Understand how mobile targeting works through DeviceAtlas and User-Agent string analysis.
* Understand which parameters Target collects to detect iPhones and other Apple devices.
* Identify the considerations for devices running iOS 12.2 or later and Safari 14.0.2 or later.
* Check why mobile device targeting is not behaving as expected.

**Glossary:**

* **Mobile (audience builder category)** *(product-specific)*: Category of the audience builder that targets mobile devices based on parameters such as mobile device, type of device, device vendor, screen dimensions and more.
* **DeviceAtlas:** Service of DotMobi that delivers mobile targeting. It is a comprehensive database of mobile devices built on data compiled from numerous sources, including manufacturers and network operators, then verified, cross-referenced and validated.
* **User-Agent string (UA):** The string that device detection analyzes to identify the device.
* **devicePixelRatio:** Parameter of type String. Ratio between physical pixels and device-independent pixels (dips) on the browser, for example "1.5" or "2".
* **screenOrientation:** Parameter of type String. The device and the browser's JavaScript engine support Device Orientation. Can be Landscape or Portrait.
* **webGLRenderer:** Parameter of type String. Browser renderer of the graphics driver.

**Guardrails:**

* More than one mobile device property can be chosen, and multiple selections are joined with an OR operator.
* Some device manufacturers, such as Apple, disable device detection by not providing enough information in the UA. Apple devices do not share device model-specific tokens in the UA, so it is not possible to detect iPhone models (such as iPhone 12 Pro, iPhone 12 and iPhone 11 Pro Max) using a simple keyword-based method.
* Rules defined by Device Marketing Name and Device Model that specify iPhone Models are impacted by the changes introduced in iOS 12.2. Target can no longer target users who have iPhones with iOS 12.2 (or later) installed. If those users do not have iOS 12.2 (or later), the iPhone Model targeting continues to work correctly.
* The iOS 12.2 (or later) update does not affect the identification of these models, because they do not support upgrading to iOS 12.2: iPhone, iPhone 3G, iPhone 3GS, iPhone 4, iPhone 4s, iPhone 5, iPhone 5c, iPad, iPad 2, iPad / Retina display, iPad Retina (4th Generation), iPod Touch 4, and iPod Touch 5.
* When mobile rules target devices running Safari version 14.0.2 (or later) on macOS, Target incorrectly identifies Safari on Mac and iPad devices, due to a known issue involving Apple's user agents and DeviceAtlas. The page states that this issue will be addressed in the future.

**Prerequisites and permissions:**

* Customers using at.js must upgrade to at.js version 1.5.0 (or later) to collect the additional parameters used to detect iPhones and other Apple devices.

**Terminology:**

* Canonical name: Mobile (category of the audience builder) — variants: Mobile audience.
* Canonical name: Adobe Target — Acronym: AT — variants: Target.
* Option labels: Device Marketing Name, Device Model, Device Vendor, Is Mobile Device, Is Mobile Phone, Is Tablet, OS, Screen Height (px), Screen Width (px).

**FAQ:**

* **How do I create an audience that targets mobile devices?** In the Target interface, select Audiences > Create Audience, name the audience, drag and drop Mobile into the audience builder pane, select one of the options, optionally set up additional rules, then select Done.
* **Can I select more than one mobile device property?** Yes. More than one mobile device property can be chosen, and multiple selections are joined with an OR operator.
* **Which service delivers mobile targeting?** DeviceAtlas, a service of DotMobi, delivers mobile targeting. Device detection is accomplished by analyzing User-Agent strings.
* **Can Target target iPhones with iOS 12.2 or later by iPhone model?** No. Target can no longer target users who have iPhones with iOS 12.2 (or later) installed when the rules are defined by Device Marketing Name and Device Model that specify iPhone Models.
* **Where is targeting by mobile device carrier available?** In the Geo settings.

**Troubleshooting:**

* Mobile device targeting is not behaving as expected, or the expected experience is not delivered: mobile device targeting relies on the User-Agent string, so any custom script on the page that modifies `navigator.userAgent` before Target reads it can cause device targeting to fail. If a website has a custom script that listens for all events instead of the specific event it needs, the script could unintentionally intercept a Web SDK event and overwrite `navigator.userAgent`, so Target receives incorrect device information instead of the actual device of the visitor. The page says to check whether any custom scripts or event listeners on the page modify `navigator.userAgent`, and to scope those listeners as narrowly as possible so that they do not unintentionally intercept Target or Web SDK events.

**Examples:**

* To show different content to users who visit a page using a phone than to users who visit using a computer, select the Mobile audience, then select the Is Mobile Phone option. Specific details that are important for the activity can then be added, such as the type of phone and the size of the screen (in pixels).
* The page illustrates an audience targeting visitors using devices manufactured by Google that are mobile devices.

**Related pages:**

* Targeting by mobile device carrier: Geo settings (c-target/c-audiences/c-target-rules/geo.md)

**Personas:**

* **marketer:** Can create an audience with Audiences > Create Audience, drag and drop Mobile into the audience builder pane. Can select options such as Device Marketing Name, Device Model, Device Vendor, Is Mobile Device, Is Mobile Phone, Is Tablet, OS, Screen Height (px) and Screen Width (px). The page states that more than one mobile device property can be chosen and that multiple selections are joined with an OR operator. Where: "Create an audience that targets mobile devices".
* **developer:** Can collect the devicePixelRatio, screenOrientation and webGLRenderer parameters, all of type String, and pass them as mbox parameters in a custom integration that does not use at.js or the Mobile SDK. Can check whether custom scripts or event listeners modify `navigator.userAgent`. The page states that customers using at.js must upgrade to at.js version 1.5.0 (or later). Where: "Parameters collected for Apple devices".

**Onboarding:**

* **Level:** Intermediate
* **First minimal step:** In the Target interface, select Audiences > Create Audience, name the audience, and drag and drop Mobile into the audience builder pane.
* **Success check:** The page shows an audience that targets visitors using devices manufactured by Google that are mobile devices.
* **Next:** To target by mobile device carrier, which is available in the Geo settings: Geo settings (c-target/c-audiences/c-target-rules/geo.md)

+++

<!-- ai-section-version: 1 | source-hash: 275f52e2 -->
