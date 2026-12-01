---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** This page explains how to retrieve Views with up-to-date profile data, use Analytics for Target (A4T) and configure Page Delivery settings for the SPA VEC.

**Intents:**

* Retrieve Views that depend on the most up-to-date profile data, which subsequent user actions might have changed.
* Use A4T with an SPA through the `triggerView()` function of at.js 2.x.
* Avoid sending a notification to Adobe Analytics for impression counting every time a View is triggered.
* Configure the Page Delivery settings so that all actions can be applied to the Views defined in the SPA VEC activity.
* Understand why an action made in the SPA VEC does not display when the user lands directly on a URL that no Page Delivery rule includes.

**Glossary:**

* **at.js 2.x** *(product-specific)*: With at.js 2.x, all Views and actions are cached when the site loads, so that subsequent user actions do not trigger server calls to retrieve offers.
* **View** *(product-specific)*: The developers name the Views and call `triggerView()` to render a View and apply the actions associated with it, for example the Home View or the Products View.
* **`getOffers()` and `applyOffers()`** *(product-specific)*: Functions of at.js 2.x called with the latest audience or profile data to retrieve Views that depend on the most up-to-date profile data. Passing the response of `getOffers()` to `applyOffers()` updates the at.js cache with all Views and actions associated with the passed parameters.
* **`triggerView()`** *(product-specific)*: The function called in the SPA to render a View and apply the actions that modify the visual elements associated with the View. at.js 2.x supports A4T for SPAs through it.
* **`{page: false}`** *(product-specific)*: An option passed to the `triggerView()` function, as in `adobe.target.triggerView("PRODUCTS-PAGE-2", {page:false})`. A note on the page states that it avoids sending a notification to Adobe Analytics for impression counting every time a View is triggered, and that it prevents inflated impression counts when a View is triggered multiple times for a component that re-renders constantly.
* **Analytics for Target (A4T)** *(product-specific)*: Supported by at.js 2.x for SPAs through the `triggerView()` function. Target data is matched to Analytics data through the SDID, and Analytics data can then be viewed in both Analytics and Target through A4T reports.
* **Page Delivery** *(product-specific)*: Settings that configure the rules that determine when a Target activity qualifies and executes for an audience.
* **Pop-up message** *(product-specific)*: Whenever an action is added to a View in the SPA VEC, a pop-up message reminds the user to consider the Page Delivery rules. The message displays when the first action is added to a View, for every new activity.

**Guardrails:**

* The Page Delivery settings must be configured in a way that allows all actions to be applied to the Views defined in the SPA VEC activity.

**Prerequisites and permissions:**

* For at.js 2.x to support A4T for SPAs through the `triggerView()` function, Adobe Analytics and the Experience Cloud Visitor ID Service must be implemented.

**Applicability:**

* The Page Delivery settings of the first example of the page (a visitor lands directly on `https://www.adobe.com` or on any URL that contains `https://www.adobe.com/products`) work for any multi-page application in which every interaction with the page invokes a page reload, because at.js then retrieves the activities that qualify for the URL that the user navigates to.

**Terminology:**

* Canonical name: Analytics for Target — Acronym: A4T
* Canonical name: Experience Targeting — Acronym: XT
* Variants: the page writes "SPA VEC", "SPA VEC activity" and "VEC".
* Do not confuse: "multi-page application" (every interaction with the page invokes a page reload) ≠ "SPA" (no full page load occurs when the user is routed to another URL).

**FAQ:**

* **How do I retrieve Views that depend on the most up-to-date profile data with at.js 2.x?** Call `getOffers()` and `applyOffers()` with the latest audience or profile data. Pass the response of `getOffers()` to `applyOffers()`.
* **Why does a user action not trigger a server call to retrieve offers with at.js 2.x?** With at.js 2.x, all Views and actions are cached when the site loads.
* **How do I prevent inflated impression counts when a View is triggered multiple times for a component that re-renders constantly?** Pass `{page: false}` to the `triggerView()` function.
* **Where do I open the Page Delivery settings in the VEC?** In the three-step guided activity creation workflow of the VEC, go to the Experiences step, then select Configure (the gear icon) > Page Delivery.
* **Why does an action made to a View in the SPA VEC not display?** When no rule in the Page Delivery settings includes the URL of the View and the user lands directly on that URL, no activity qualifies, so no actions and Views are cached for at.js 2.x to trigger.

**Examples:**

* **Telecom SPA with at.js 2.x:** A telecom company wants to show the latest company promotion, such as a "First month free" hero offer, to a logged-out or anonymous user on `http://www.telecom.com/home` (View name "Logged Out Home"), and an upgrade promotional offer, such as "You are eligible for a free phone!", to a logged-in user on `http://www.telecom.com/loggedIn/home` (View name "Logged In Home"). After the user logs in, the only View in the cache is Logged Out Home, so the Logged In Home View must be retrieved. The `getOffers()` and `applyOffers()` functions of at.js 2.x resolve this problem: the call to `getOffers()` passes the parameter `loggedIn` set to true.
* **Page Delivery example, setup:** In the SPA VEC, the background color was changed in the Home View under `https://experienceleague.adobe.com/developer/ashop-react-demo/at-js/#/` and the button color was changed in the Products View under `https://experienceleague.adobe.com/developer/ashop-react-demo/at-js/#/products`. The Page Delivery settings include only `https://experienceleague.adobe.com/developer/ashop-react-demo/at-js/#/` in an SPA with at.js 2.x.
* **User journey 1:** A user navigates directly to `https://experienceleague.adobe.com/developer/ashop-react-demo/at-js/#/`. at.js 2.x queries the Edge to find out whether any activity must execute for that URL, and the Target Edge returns the actions for the Home and Products Views, so that they are cached in the browser. The user sees the green background color in the Home View. When the user then navigates to the Products URL, the blue background color of the button displays in the Products View, without a page load, because the action is cached in the browser under the Products View.
* **User journey 2:** A user navigates directly to `https://experienceleague.adobe.com/developer/ashop-react-demo/at-js/#/products`. No activity qualifies for that URL, so no actions and Views are cached for at.js 2.x to trigger. Even when `triggerView()` is defined for the Products View and an action was made to the Products View in the SPA VEC, the expected action does not display, because no rule in the Page Delivery settings includes that URL.

**Best practices:**

* Specify a Page Delivery rule that includes the base URL, so that the rule covers the entire SPA. Then there is no need to consider all the journeys and paths that a user might take to reach a page on which an A/B Test or Experience Targeting (XT) activity runs. In the Page Delivery example of this page, specifying the base URL means the actions are applied wherever a visitor lands on the SPA and then navigates to the Home or Products View.

**Personas:**

* **marketer:** Can open the Page Delivery settings from the Experiences step of the three-step guided activity creation workflow of the VEC, by selecting Configure (the gear icon) > Page Delivery. Can specify a Page Delivery rule that includes the base URL, so that the rule covers the entire SPA, including A/B Test or Experience Targeting (XT) activities. The page states that the Page Delivery settings must be configured in a way that allows all actions to be applied to the Views defined in the SPA VEC activity. Where: "Page Delivery settings for the SPA VEC".
* **developer:** Can pass `{page: false}` to the `triggerView()` function to avoid sending a notification to Adobe Analytics for impression counting every time a View is triggered. The page states that at.js 2.x supports A4T for SPAs through the `triggerView()` function, provided that Adobe Analytics and the Experience Cloud Visitor ID Service are implemented. Where: "Analytics for Target (A4T)".

**Onboarding:**

* **Level:** Experienced
* **First minimal step:** Go to the Experiences step of the three-step guided activity creation workflow of the VEC, then select Configure (the gear icon) > Page Delivery.
* **Success check:** With a Page Delivery rule that includes the base URL, the actions are applied wherever a visitor lands on the SPA and then navigates to the Home or Products View.

+++

<!-- ai-section-version: 1 | source-hash: 938fd140 -->
