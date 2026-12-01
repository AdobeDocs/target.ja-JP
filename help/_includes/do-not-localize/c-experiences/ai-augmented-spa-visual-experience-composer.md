---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** The Visual Experience Composer (VEC) for Single Page Applications (SPAs) lets marketers create A/B Test and Experience Targeting (XT) activities and personalize content on SPAs through Views, once developers install at.js 2.x and implement `triggerView()`.

**Intents:**

* Understand what Adobe Target Views are and how they apply to Single Page Applications.
* Implement Views with the at.js 2.x `triggerView()` function.
* Create actions for A/B and XT activities on Views in the VEC.
* Retrieve views with the latest audience data after the initial page load by using `getOffers()` and `applyOffers()`.
* Check which activity types, integrations and features the SPA VEC supports.
* Configure Page Delivery settings so that actions apply to the Views of an SPA.

**Glossary:**

* **View** *(product-specific)*: a logical group of visual elements that together make up an SPA experience. A View can typically represent a whole site or grouped visual elements within a site.
* **`triggerView()`** *(product-specific)*: the at.js 2.x function, `adobe.target.triggerView(viewName, options)`, implemented with the Views passed in as a parameter.
* **Modifications panel** *(product-specific)*: the VEC panel that captures the actions created for a particular view, with all actions for a View grouped under that View.
* **Page Load Event** *(product-specific)*: any actions corresponding to the page load event are applied on the initial page load of your web application.
* **Page Delivery** *(product-specific)*: settings that let you configure rules to determine when a Target activity should qualify and execute for an audience.
* **Clone** *(product-specific)*: an action icon that clones the action to one or more Views that exist on the Modifications panel or to one or more Views that you have browsed and navigated to in the VEC. The action does not have to necessarily exist in the Modifications panel.
* **Move** *(product-specific)*: an action icon that moves the action to a Page Load Event or any other View that already exists in the modifications panel.

**Guardrails:**

* Previous versions of at.js do not support Adobe Target Views and the VEC for SPA.
* `triggerView()` parameter `viewName` (required, String): no trailing spaces; cannot be empty; the View name should be unique for all pages; warning: the View name should not start or end with `/`.
* `triggerView()` warning: the same view should not be consecutively triggered multiple times with the `{page: true}` option.
* When at.js 2.x is deployed via tags in Adobe Experience Platform, the Adobe Target extensions are not currently up to date and supported.
* The Page Delivery settings must be configured in a way that allows all actions to be applied to the Views as defined in the SPA VEC activity.
* A View such as CHECKOUT-EXPRESS does not show up in the Modifications panel until its `triggerView()` function is triggered, which happens when the Express Delivery radio button is selected.

**Prerequisites and permissions:**

* A one-time developer setup is required for marketers to run A/B and XT tests on SPAs via the VEC.
* at.js 2.x installed. It can be downloaded via the Adobe Target UI in Administration > Implementation, and can also be deployed via tags in Adobe Experience Platform.
* `triggerView()` implemented with the Views passed in as a parameter, for the Views of the SPA where you want to run an A/B or XT test. If the `triggerView()` function is not defined for those Views, the VEC does not detect the Views and marketers cannot use the VEC to design and run A/B and XT tests.
* For A4T on SPAs through `triggerView()`: Adobe Analytics and the Experience Cloud Visitor ID Service implemented.

**Applicability:**

* The VEC for SPAs applies to creating A/B Test and Experience Targeting (XT) activities on popular frameworks, such as React and Angular.
* SPA VEC supported activity types: A/B Test; Recommendations as an offer in A/B Test and Experience Targeting (XT) activities; Auto-Allocate; Experience Targeting.
* SPA VEC unsupported activity types: Multivariate Test; Auto-Target; Automated Personalization; Recommendations.
* SPA VEC supported integrations: Analytics for Target (A4T); Experience Cloud Audiences; Customer Attributes; AEM Experience Fragments.
* SPA VEC supported features: Workspaces and Properties; QA Links; Custom Code; Click-tracking; Multi-Activity Delivery; VEC options (All).
* SPA VEC unsupported feature: Form-based Experience Composer.

**Terminology:**

* Canonical name: Single Page App (SPA) Visual Experience Composer — variants: VEC for SPAs, SPA VEC
* Acronym: VEC (Visual Experience Composer)
* Acronym: SPA (Single Page Application)
* Acronym: XT (Experience Targeting)
* Acronym: A4T (Analytics for Target)
* Variants: Adobe Target, Target
* Do not confuse: "home" ≠ "/home" (as View names, they are different)

**FAQ:**

* **What are Views in the SPA VEC?** A View is a logical group of visual elements that together make up an SPA experience, and a SPA can be considered as transitioning through views instead of URLs, based on user interactions.
* **What must be in place so that marketers can use the VEC to run A/B and XT tests on an SPA?** A one-time developer setup: install at.js 2.x and implement `triggerView()` with the Views passed in as a parameter.
* **How can I retrieve views for the latest audience data hydrated by actions after the initial page load on my SPA?** Call `getOffers()` and `applyOffers()` with the latest audience user or profile data passed; the response of `getOffers()` is passed to `applyOffers()`, so that all views and actions associated with the passed parameters update the at.js cache.
* **Does at.js 2.x support A4T for Single Page Applications?** Yes, via the `triggerView()` function, given that you have implemented Adobe Analytics and the Experience Cloud Visitor ID Service.
* **How do I run Auto-Target A/B activities, since the SPA VEC does not support Auto-Target?** Move all of your actions to be executed on Page Load Event in the VEC by hovering over each action and clicking the Move to Page Load Event button; then, in the next step, select Auto-Target for the traffic allocation method.
* **How do I avoid inflated impression counting when a view is triggered multiple times for a component that re-renders constantly?** Pass in `{page: false}` to the `triggerView()` function so that notifications are not sent to Adobe Analytics for impression counting every time a view is triggered.

**Troubleshooting:**

* You will not see the expected action, even if you defined `triggerView()` for the Products View and made an action to the Products View through the SPA VEC: a user navigates directly to the Products URL and the Page Delivery settings include only the Home URL, so no activities qualify for the Products URL and there are no actions and Views to be cached for at.js 2.x to trigger from.
* If the action cannot be applied to the View, you will see an error: this applies after a clone or move operation. After the operation, navigate to the View in the VEC via Browse to see whether the operation was valid.

**Examples:**

* React, home site: a View named "home" extracted from the URL, so that marketers can run A/B tests on the whole home site; `triggerView(viewName)` is called on route changes.
* React, products site: `triggerView('PRODUCTS-PAGE-' + page)` is called when the Load More button is clicked, so that marketers can personalize the second row of products by changing the price label color to red.
* React, checkout: a View named "Normal Delivery" or "Express Delivery" is triggered when the delivery preference changes, so that marketers can run an A/B test on changing a button color from blue to red when Express Delivery is selected.
* Telecom SPA: the views "Logged Out Home" and "Logged In Home" are named by developers; `getOffers()` with the parameter `loggedIn` set to true, passed to `applyOffers()`, retrieves the logged-in views and actions with the most up-to-date audience data.
* Page Delivery settings, multi-page application: a Target activity qualifies and executes when a visitor lands directly on `https://www.adobe.com` or when a visitor lands on any URL that contains `https://www.adobe.com/products`; this works for any multi-page application in which every interaction with the page invokes a page reload.

**Best practices:**

* It is best to specify a Page Delivery rule that includes the base URL, so that it includes the entire SPA and you do not need to think about all the different journeys and paths that a user might take to get to a page on which you want to show an A/B Test or Experience Targeting (XT) activity.

**Related pages:**

* Creating A/B Test activities with the VEC for SPAs: A/B Test (c-activities/t-test-ab/test-ab.md)
* Creating Experience Targeting activities with the VEC for SPAs: Experience Targeting (c-activities/t-experience-target/experience-target.md)
* Modifications panel and actions of the VEC: Modifications (c-experiences/c-visual-experience-composer/c-vec-code-editor/vec-code-editor.md)
* Checking whether Recommendations as an offer in A/B Test and XT activities is supported: Recommendations as an offer (c-recommendations/recommendations-as-an-offer.md)
* Checking whether Auto-Allocate is supported: Auto-Allocate (c-activities/automated-traffic-allocation/automated-traffic-allocation.md)
* Checking whether Multivariate Test is supported: Multivariate Test (c-activities/c-multivariate-testing/multivariate-testing.md)
* Checking whether Auto-Target is supported: Auto-Target (c-activities/auto-target/auto-target-to-optimize.md)
* Checking whether Automated Personalization is supported: Automated Personalization (c-activities/t-automated-personalization/automated-personalization.md)
* Checking whether Recommendations is supported: Recommendations (c-recommendations/recommendations.md)
* Checking whether Analytics for Target is supported as an integration: Analytics for Target (A4T) (c-integrating-target-with-mac/a4t/a4t.md)
* Checking whether Experience Cloud Audiences is supported as an integration: Experience Cloud Audiences (c-integrating-target-with-mac/mmp.md)
* Checking whether AEM Experience Fragments is supported as an integration: AEM Experience Fragments (c-experiences/c-manage-content/aem-experience-fragments.md)
* Checking whether Workspaces and Properties is supported as a feature: Workspaces and Properties (administrating-target/c-user-management/property-channel/property-channel.md)
* Checking whether QA Links is supported as a feature: QA Links (c-activities/c-activity-qa/activity-qa.md)
* Checking whether Form-based Experience Composer is supported as a feature: Form-based Experience Composer (c-experiences/form-experience-composer.md)
* Checking whether Custom Code is supported as a feature: Custom Code (c-experiences/c-visual-experience-composer/c-vec-code-editor/vec-code-editor.md)
* Checking which VEC options are supported as a feature: VEC options (c-experiences/c-visual-experience-composer/viztarget-options.md)
* Checking whether Click-tracking is supported as a feature: Click-tracking (c-activities/r-success-metrics/click-tracking.md)
* Checking whether Multi-Activity Delivery is supported as a feature: Multi-Activity Delivery (c-experiences/c-visual-experience-composer/multipage-activity.md)

**Personas:**

* **marketer:** Can find the actions created for a particular view grouped under that View in the Modifications panel. Can clone an action to one or more Views, or move it to a Page Load Event or to any other View that already exists in the Modifications panel. Where: "Glossary".
* **developer:** Can call `adobe.target.triggerView(viewName, options)` with a required String `viewName`. The page states that the View name cannot be empty, has no trailing spaces, and should not start or end with `/`. Where: "Guardrails".

**Onboarding:**

* **Level:** Experienced
* **First minimal step:** Download at.js 2.x in the Adobe Target UI under Administration > Implementation and install it.

+++

<!-- ai-section-version: 1 | source-hash: 5dbbfb58 -->
