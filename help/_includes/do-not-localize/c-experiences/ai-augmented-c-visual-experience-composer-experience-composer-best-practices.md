---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** The page lists the best practices, caveats, and limitations to be aware of when creating experiences in the Visual Experience Composer (VEC) of Adobe Target, so that experiences function as intended and common issues are avoided.

**Intents:**

* Identify the best practices for page setup and loading when using the VEC.
* Identify the best practices for page markup when using the VEC.
* Identify the best practices for editing and delivery in the VEC.
* Identify the caveats that apply when using the VEC to design an activity.
* Identify the limitations that apply when working with the VEC, for page requirements, rearranging and mboxes, images, click tracking, and external content.
* Find where the Enhanced Experience Composer can be enabled (account level or activity level).

**Glossary:**

* **Visual Experience Composer (VEC):** The Adobe Target tool used to create experiences. *(product-specific)*
* **Enhanced Experience Composer:** When the Enhanced Experience Composer is enabled, the values of the `top` and `self` variables are updated to disable iframe busting. *(product-specific)*
* **Proxy:** The VEC, including the Enhanced Experience Composer, manipulates the website behind the scenes through a proxy server that updates all link URLs to make them work in the proxy.
* **`window.adobeVecExtension`:** An object that Target injects while the VEC loads. It can be used to check that a web page is embedded inside Target. *(product-specific)*
* **Selector anchoring:** Target uses CSS selectors to modify content when the experience is delivered. When an experience is edited, the VEC anchors the selector to the closest ancestor of the modified HTML element that has a non-null ID attribute.
* **Browse mode:** A mode that is available for click tracking in the VEC. *(product-specific)*

**Guardrails:**

* Pages must accept URL parameters for the VEC to work. Some sites strip any URL parameters from their pages, but the VEC requires those parameters.
* The `customCode` action in the VEC does not work with Internet Explorer 8. As a workaround, if the page contains jQuery and jQuery is exposed globally on the window object, `target.js` can deliver the `customCode` action; make sure that `window.jQuery` and `window.jQuery.fn.prepend` are defined.
* When a script is used as part of HTML, declare any variables and functions that are accessed from outside under the `window` namespace, because the script is executed within the scope of `target.js` after the page loads, so any variable or function that is declared locally is not accessible from outside the script block.
* Under the updated V3 Manifest policies in Google Chrome, extensions can no longer modify the original DOM before the browser parses it, so certain security scripts, such as iframe-busting implementations, might block pages from loading in the VEC.
* The Move feature does not support z-index, so a moved element cannot be placed on top of another element.
* Rearranging elements affects click tracking: if an element marked for click tracking is rearranged, the paths of the rearranged elements change, and clicks are tracked on the element in the location where the original element was before it was rearranged.
* Inserting an element might not work in a `<div>` that is an mbox: if an mbox contains an offer and the mbox is implemented incorrectly, an inserted element might appear as `insertBefore` and not as `insertAfter`.
* If an image action is swapped on an element and the text or HTML of its parent element is then edited, delivery issues can occur.
* Do not select a page element that includes an mbox as a child element, because the mbox hardcoded in the page still makes a call to Target and receives a response that interferes with the response intended for the larger page element.
* An element cannot be moved outside a container that is followed by a CSS property.
* The Button element cannot be selected directly for rearranging. To enable rearrangement, place the buttons inside a larger container.
* Do not rearrange and move the same element. If an element has been moved to another location and the parent container is then selected to rearrange the child elements, the moved element is not affected and remains where it is.
* Only swap offers are available on mboxes. Actions such as Edit Class and Rearrange are not allowed inside an mbox.
* The Change Image action does not work on an image in a carousel. As a workaround, select the parent container and use the Edit HTML action to edit the HTML of the carousel and update the image source of the desired image.
* Images cannot be resized in an mbox: if an image is swapped in an mbox element and then resized according to the size of the mbox element, the resizing is not permitted.
* After an image is swapped, the Edit action cannot be selected. After the image is swapped, the Scene7 URL cannot be edited.
* Inserting an image from the Content library (Scene7) and editing the HTML breaks the image URL.
* Click tracking does not work for anchor elements that contain anything other than plain text or image tags, for example if the element contains JavaScript.
* Click tracking is supported only on the page on which experiences are created or on the redirected page. Browse mode cannot be used to add click tracking on a page.
* HTML elements with an external source cannot be edited, for example video, audio tags, embed, iFrames, and frames.

**Terminology:**

* Canonical name: Visual Experience Composer — Acronym: VEC — variants: "experience composer"
* Canonical name: Adobe Target — variants: "Target"

**FAQ:**

* **Where can the Enhanced Experience Composer be enabled?** At the account level, which enables it for all activities created in the account, or at the individual activity level.
* **Where is the at.js reference placed?** At the top of the `<head>` section of the page. If the Visitor API Service is also used, place the Visitor API script above at.js.
* **Why is it recommended to use unique IDs?** Target does not require IDs, but IDs increase the reliability of experiences created with the experience composer, because the VEC anchors the selector to the closest ancestor of the modified HTML element that has a non-null ID attribute.
* **Which tags are used for bold and italic text in the rich-text editor?** Use `<b>` rather than `<strong>` for bold text, and `<i>` rather than `<em>` for italic text, because the `<strong>` and `<em>` tags might cause unexpected results.
* **Does click tracking work when anchor elements contain JavaScript?** No. Click tracking does not work for anchor elements that contain anything other than plain text or image tags.
* **Does the VEC work on a site that strips URL parameters?** Pages must accept URL parameters for the VEC to work. Some sites strip any URL parameters from their pages, but the VEC requires those parameters.

**Troubleshooting:**

* **Timeouts and access denied errors when the Enhanced Experience Composer is used on a non-live site, such as a staging environment:** The page states that these errors might occur if the site blocks the proxy IP addresses.

**Examples:**

* Parameters added when the page loads: the URL parameters `www.abc.com?mboxEdit=1&mboxDisable=1` are used to open `www.abc.com` for editing in an iframe.
* Targeting text: the Shopping Cart text cannot be targeted in the VEC if it is placed in an anchor element with an image tag and span elements, as in the page sample. In this example, the entire anchor element is selected in the VEC, which adversely affects other elements if targeting is performed.

**Best practices:**

* Allowlist IP addresses if the Enhanced Experience Composer does not load on secure pages of the site. These IP addresses are required only for activity editing; visitors to the site do not need them allowlisted.
* When editing both a parent element and a child element, edit the parent first.
* Do not use the base tag in the website to resolve URLs and links, because the browser resolves the proxy-updated link URLs again and they appear broken.
* Do not use the `top` or `self` variables in JavaScript code. Use an X-Frame-Options header to add iframe busting instead of custom JavaScript code.
* Always test the website if parameters are added when the page loads, and make sure that the website loads as expected after adding parameters.
* Make sure that the page opens as expected in an iframe: turn off iframe busting techniques on the website and check whether the website opens as expected in an iframe on a dummy page.
* Use unique IDs for top-level elements and for any other elements that are good testing or targeting candidates. Anything immediately inside the body element should have a unique ID.
* It is not advisable to use any mechanism, including JavaScript libraries, that sets or modifies HTML ID attributes, because if JavaScript modifies an ID, the ID used at creation might not be available when the experience runs and the selector anchored to that ID fails.
* Use descriptive CSS class names, so that the right CSS classes are edited and the pages appear as expected.
* Do not use the `!important` CSS property when hiding or removing elements, because the CSS rules of the site then override the changes that `target.js` makes during delivery.
* Avoid HTML tables for page layouts. For best results, use CSS to create page layouts.
* Minimize the use of iFrames. Some actions within an iFrame, such as resizing, do not work properly.
* Use only plain text or an image tag in anchor elements.
* Avoid block-level elements inside an inline element, such as anchor and span elements, because the inline elements lose their height and width and the overlay tool in the VEC might not work as expected.
* Be careful when removing form fields, because certain form fields might be mandatory for submission.
* Keep important text that might be used for targeting in the HTML code within an element.
* Arrange all dynamic DOM modifications as soon after DOM ready as possible. If the modifications fail to apply before `target.js` applies the experience, content delivery could be broken.
* Using Edit HTML to manipulate the DOM structure can break selectors.
* Do not include `mboxCreate` inside scripts, because it uses `document.write`. Use `mboxDefine` and `mboxUpdate` for the same purpose.
* Do not update an HTML snippet with Target if the snippet requires JavaScript code for its initialization. Test the page multiple times to make sure that delivery works as expected, because a delivery test that works the first time does not guarantee that delivery continues to work.

**Related pages:**

* For the IP addresses of the Adobe servers used for the Enhanced Experience Composer proxy: The EEC will not load an internal QA URL that is not accessible on public IP (c-experiences/c-visual-experience-composer/r-troubleshoot-composer/troubleshooting-issues-related-to-the-enhanced-experience-composer-eec.md)
* For the selectors and the effect of Edit HTML on them: Element Selectors Used in the Visual Experience Composer (c-experiences/c-visual-experience-composer/vec-selectors.md)

**Personas:**

* **marketer:** Can enable the Enhanced Experience Composer at the account level, with Administration > Visual Experience Composer and the Enable Enhanced Experience Composer switch, or at the activity level, with Configure > Page Delivery. Can use actions such as Edit HTML, Change Image, Insert Element and Edit Class in the Visual Experience Composer. The page states that only swap offers are available on mboxes, and that the Change Image action does not work on an image in a carousel. Where: "Best practices".
* **developer:** Can place the at.js reference at the top of the `<head>` section, with the Visitor API script above it when the Visitor API Service is used. Can use unique IDs, `<b>` and `<i>` tags, `mboxDefine` and `mboxUpdate`, an X-Frame-Options header, and the `window` namespace for script variables. The page states that the presence of the `window.adobeVecExtension` object can be checked to disable iframe-busting scripts inside the Target iframe. Where: "Page setup and loading".

**Onboarding:**

* **Level:** Intermediate, Experienced
* **First minimal step:** Select Administration > Visual Experience Composer, then toggle the Enable Enhanced Experience Composer switch to the On position.
* **Next:** For the IP addresses of the Adobe servers used for the Enhanced Experience Composer proxy: The EEC will not load an internal QA URL that is not accessible on public IP (c-experiences/c-visual-experience-composer/r-troubleshoot-composer/troubleshooting-issues-related-to-the-enhanced-experience-composer-eec.md); For the selectors and the effect of Edit HTML on them: Element Selectors Used in the Visual Experience Composer (c-experiences/c-visual-experience-composer/vec-selectors.md)

+++

<!-- ai-section-version: 1 | source-hash: 75a8e480 -->
