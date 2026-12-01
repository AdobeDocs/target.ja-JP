---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** This page describes the display problems that affect only the Visual Experience Composer (VEC) in Adobe Target and how to resolve them.

**Intents:**

* Resolve the case where the Target libraries do not load when a website is opened in the VEC.
* Resolve the case where a page does not open in the Enhanced Experience Composer or loads slowly, or where activities and experiences load slowly in the VEC.
* Remove the X-Frame-Options header with Requestly (Chrome or Firefox) or with Modify Response Headers (Firefox).
* Identify why a page does not display in the VEC.
* Resolve the case where the VEC appears broken in Browse mode.
* Identify CSS conflicts in the VEC.

**Glossary:**

* **Authoring libraries** *(product-specific)*: the libraries that the VEC needs to modify the web page. They are embedded in the at.js library, which the Adobe Experience Cloud Visual Editing Helper extension downloads from Adobe servers each time the VEC is used, whether or not at.js or the Adobe Experience Platform Web SDK is already on the page.

**Terminology:**

* Canonical name: Visual Experience Composer
* Acronym: VEC (Visual Experience Composer)
* Variants of the extension name: "Visual Editing Helper extension", "Adobe Target Visual Editing Helper extension", "Adobe Experience Cloud Visual Editing Helper extension"

**FAQ:**

* **Which parameters does Target add to the URL when a website is opened in the Visual Experience Composer?** Target adds the parameters `mboxEdit=1` and `mboxDisable=1`.
* **What can be used when a page does not open in the Enhanced Experience Composer?** When an issue occurs in the Enhanced Experience Composer, turn it off and use the Visual Experience Composer instead, by turning off the Enable Enhanced Experience Composer option in Administration > Visual Experience Composer.
* **What can be used when browser extensions cannot be used to remove the X-Frame-Options header?** The Form-based Experience Composer can be used.
* **How does the VEC load the web page?** The VEC loads the web page in an `<iframe>`.
* **Which file names are reserved?** `target-vec-helper.js`, `target-vec.js`, `target.js`, `admin.css`, `sizzle.js` and `mixContentCheck.html`. Do not use or include files with these names.

**Troubleshooting:**

* **The Target libraries do not load when the website is opened in the VEC.** When a website is opened in the VEC, Target adds the parameters `mboxEdit=1` and `mboxDisable=1` to the URL. A website that trims or removes these parameters while navigating from one page to another without a page reload, especially a Single Page Application, breaks the Target functionality, and the Target libraries do not load. To avoid this problem, keep both parameters in the URL.
* **A page does not open in the EEC or loads slowly, or activities and experiences load slowly in the VEC.** Several issues can affect page performance in the Target experience composers. The most common are the following: the page has no mbox; the site uses proxy blocking, which prevents the page from opening in either experience composer; the site does not allow itself to be opened in an iFrame. When an issue occurs in the Enhanced Experience Composer, turn it off and use the Visual Experience Composer instead, by turning off the Enable Enhanced Experience Composer option in Administration > Visual Experience Composer. When neither composer works, a browser extension that overwrites the X-Frame-Options header of the site, such as Requestly (Chrome or Firefox) or Modify Response Headers (Firefox), allows the site to load in iFrames and so enables the VEC. When browser extensions cannot be used, use the Form-based Experience Composer. The Adobe Target Visual Editing Helper extension for Google Chrome can also be used. These extensions are intended only for VEC editing. With Requestly, whenever headers need to be removed, add URL rules for the URL to open in the VEC, so that headers are removed for those URLs only, or enable the rule while editing in the VEC and disable the rule when the VEC is not in use. With Modify Response Headers (Firefox), URL rules are not available, so the rule must be enabled while editing in the VEC and disabled when the VEC is not in use. Once an extension is set up, pages load in the Visual Experience Composer even when the Enhanced Experience Composer is disabled. Headers that are manipulated with Requestly are case sensitive.
* **A page does not display in the VEC.** Check the following causes:
  * Extension version: the newest version of the Adobe Experience Cloud Visual Editing Helper extension provides the best compatibility with the VEC.
  * Authoring libraries: check that the at.js headers configured in Administration > Implementation contain no invalid changes.
  * Blocked requests: the page must not block the requests that are mandatory for loading when it is embedded in an iFrame. Such blocking includes `frame-ancestors` CSP directives, custom JavaScript code in the website, meta HTML tags, and the `x-frame-options` header.
  * Reserved file names: the JavaScript of the page must not interfere with the authoring libraries. Accidentally overriding variables or events defined in the reserved files can also cause issues with the VEC.
  * Non-secure page on a secure site: the browser blocks the page. Click the icon to the left of the URL in the address bar, then click Disable protection on this page.
  * Invalid URL: the URL entered is invalid.
  * Cookies: if the website fails to load in the VEC or behaves unexpectedly, accepting its cookies in the browser before loading the website in Target can resolve the issue.
* **The VEC appears broken in Browse mode.** In Browse mode, the VEC appears broken when a URL is opened that lacks the Target libraries (at.js or Adobe Experience Platform Web SDK) or that contains a frame-buster header. For browser security reasons, Target cannot properly access the URL that was navigated to, or the VEC URL does not update consistently when the page loads. The current security mechanisms of browsers prevent the Target UI from accessing the elements of the frame under the same-origin policy, and browsers block scripts that attempt to access a frame with a different origin, including information such as `location.href`. Use the new Visual Editing Helper extension to inject the Target library into the pages, so that the pages can be browsed optimally.
* **Issues are caused by CSS conflicts in the VEC.** Check whether any CSS files affect visibility while the page loads in the editor. For example, the `overflow: hidden` property on the page body can cause scrolling issues or trigger click events that interfere with the authoring menu.

**Related pages:**

* When browser extensions cannot be used to remove the X-Frame-Options header: Form-based Experience Composer (c-experiences/form-experience-composer.md)
* For a page that does not open in the EEC or loads slowly, as an additional option on Google Chrome: Adobe Target Visual Editing Helper extension (c-experiences/c-visual-experience-composer/r-troubleshoot-composer/visual-editing-helper-extension.md)
* For a page that does not display in the VEC, to check the extension version: Adobe Experience Cloud Visual Editing Helper extension (c-experiences/c-visual-experience-composer/r-troubleshoot-composer/visual-editing-helper-extension.md)
* For the VEC that appears broken in Browse mode, to inject the Target library into the pages: Visual Editing Helper extension (c-experiences/c-visual-experience-composer/r-troubleshoot-composer/visual-editing-helper-extension.md)

**Personas:**

* **marketer:** Can turn off the Enable Enhanced Experience Composer option in Administration > Visual Experience Composer and use the Visual Experience Composer instead when an issue occurs in the Enhanced Experience Composer. Can use the Form-based Experience Composer when neither composer works and browser extensions cannot be used. In Browse mode, can use the Visual Editing Helper extension to inject the Target library into the pages. Where: "Troubleshooting".
* **developer:** Can keep both parameters mboxEdit=1 and mboxDisable=1 in the URL when a website trims or removes them while navigating from one page to another without a page reload, especially a Single Page Application, which breaks the Target functionality. Where: "Troubleshooting".

**Onboarding:**

* **Level:** Intermediate, Experienced
* **First minimal step:** To remove the X-Frame-Options header with Requestly, turn off the Enhanced Experience Composer, then install the Requestly browser extension on Chrome or Firefox.

+++

<!-- ai-section-version: 1 | source-hash: c310b599 -->
