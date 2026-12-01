---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** The page explains how to create audiences in Adobe Target (AT) that target mobile devices based on parameters such as mobile device, type of device, device vendor, and screen dimensions, and which considerations apply to iOS 12.2 or later, Safari 14.0.2 or later, and custom scripts.

**Intents:**
* Create an audience that targets mobile devices with the Mobile option in the audience builder.
* Choose a mobile device property, such as Device Model, Device Vendor, Is Mobile Phone, Is Tablet, OS, Screen Height (px), or Screen Width (px).
* Understand why iPhone models are detected with additional parameters.
* Understand the limits of targeting devices running iOS 12.2 or later and Safari 14.0.2 (or later).
* Check whether custom scripts on the page modify `navigator.userAgent` when mobile device targeting does not behave as expected.

**Glossary:**
* **Mobile** (audience option): the option dragged and dropped into the audience builder pane to target mobile devices. *(product-specific)*
* **Mobile device property options:** Device Marketing Name, Device Model, Device Vendor, Is Mobile Device, Is Mobile Phone, Is Tablet, OS, Screen Height (px), Screen Width (px). *(product-specific)*
* **DeviceAtlas:** a service of DotMobi that delivers mobile targeting; a comprehensive database of mobile devices built on data compiled from numerous sources, including manufacturers and network operators.
* **devicePixelRatio:** a String parameter, the ratio between physical pixels and device-independent pixels (dips) on the browser, for example "1.5" or "2". *(product-specific)*
* **screenOrientation:** a String parameter; the device and the browser's JavaScript engine support Device Orientation; can be Landscape or Portrait. *(product-specific)*
* **webGLRenderer:** a String parameter, the browser renderer of the graphics driver. *(product-specific)*

**Guardrails:**
* iOS 12.2 or later: audiences with rules defined by Device Marketing Name and Device Model that specify iPhone models are impacted. Target can no longer target users who have iPhones with iOS 12.2 (or later) installed on them. If those users do not have iOS 12.2 (or later), the iPhone Model targeting continues to work correctly.
* The iOS 12.2 (or later) update does not affect the identification of these models, because they do not support upgrading to iOS 12.2: iPhone, iPhone 3G, iPhone 3GS, iPhone 4, iPhone 4s, iPhone 5, iPhone 5c, iPad, iPad 2, iPad / Retina display, iPad Retina (4th Generation), iPod Touch 4, and iPod Touch 5.
* Safari 14.0.2 (or later) on macOS: because of a known issue involving Apple's user agents and DeviceAtlas, Target incorrectly identifies Safari on Mac and iPad devices when mobile rules are used.

**Prerequisites and permissions:**
* To use the additional parameters (devicePixelRatio, screenOrientation, webGLRenderer) that Target collects to detect iPhones and other Apple devices, customers using at.js must upgrade to at.js version 1.5.0 (or later).

**Terminology:**
* Canonical name: Mobile (audience option)
* Acronym: AT (Adobe Target)

**FAQ:**
* Which options can I select after I click Select on the Mobile audience? You can select one of these options: Device Marketing Name, Device Model, Device Vendor, Is Mobile Device, Is Mobile Phone, Is Tablet, OS, Screen Height (px), or Screen Width (px).
* Can I choose more than one mobile device property? Yes, you can choose more than one mobile device property, and multiple selections are joined with an OR operator.
* How can I target by mobile device carrier? You can target by mobile device carrier using the Geo settings.
* Why does Target collect additional data to detect iPhones? Device detection is accomplished by analyzing User-Agent strings, and Apple devices do not share device model-specific tokens in the UA, so it is not possible to detect iPhone models using a simple keyword-based method.
* Can Target target users who have iPhones with iOS 12.2 (or later) by iPhone model? No, Target can no longer target users who have iPhones with iOS 12.2 (or later) installed on them with rules defined by Device Marketing Name and Device Model that specify iPhone models.
* What must customers using the Mobile SDK do to apply the detection of iPhones and other Apple devices? Customers using the Mobile SDK do not need to do anything to apply this functionality.

**Troubleshooting:**
* Mobile device targeting is not behaving as expected: any custom script on the page that modifies `navigator.userAgent` before Target reads it can cause device targeting to fail, because mobile device targeting relies on the User-Agent string. A custom script that listens for all events instead of the specific event it needs could unintentionally intercept a Web SDK event and overwrite `navigator.userAgent`; as a result, Target receives incorrect device information instead of the visitor's actual device, and the expected experience is not delivered. Check whether any custom scripts or event listeners on the page modify `navigator.userAgent`, and scope those listeners as narrowly as possible so they do not unintentionally intercept Target or Web SDK events.

**Examples:**
* To show different content to users who visit a page using a phone than to users who visit using a computer, select the Mobile audience, then select the Is Mobile Phone option, and add any specific details that are important, such as the type of phone and the size of the screen (in pixels).
* The page illustrates an audience that targets visitors using devices manufactured by Google that are mobile devices.

**Related pages:**
* Targeting by mobile device carrier: Geo settings (c-target/c-audiences/c-target-rules/geo.md)

**Personas:**

* **marketer:** Can create an audience in the Target interface by selecting Audiences > Create Audience, naming it with an optional description, and dragging and dropping Mobile into the audience builder pane. Can select Device Marketing Name, Device Model, Device Vendor, Is Mobile Device, Is Mobile Phone, Is Tablet, OS, Screen Height (px) or Screen Width (px), set up additional rules as an option, and select Done. The page states that multiple mobile device property selections are joined with an OR operator. Where: "Mobile".
* **developer:** Can collect the devicePixelRatio, screenOrientation and webGLRenderer parameters and pass them as mbox parameters when using a custom integration (not using at.js or the Mobile SDK). The page states that, for the additional data Target collects to detect iPhones and other Apple devices, customers using at.js must upgrade to at.js version 1.5.0 (or later) and customers using the Mobile SDK do not need to do anything to apply this functionality. Where: "Mobile".

**Onboarding:**

* **Level:** Intermediate
* **First minimal step:** In the Target interface, select Audiences > Create Audience, then name the audience and drag and drop Mobile into the audience builder pane.
* **Next:** To target by mobile device carrier: Geo settings (c-target/c-audiences/c-target-rules/geo.md)

+++

<!-- ai-section-version: 1 | source-hash: 2ca45818 -->
