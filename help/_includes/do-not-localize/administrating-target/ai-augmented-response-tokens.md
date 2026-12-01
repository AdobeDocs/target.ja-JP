---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** Response tokens let you output information specific to Adobe Target (activity, offer, experience, user profile and geo details) to your brand's web page, so you can share it with internal or 3rd-party tools such as Google Analytics or use it for debugging.

**Intents:**

* Activate response tokens in Administration > Response Tokens.
* Add a profile parameter that is not yet in the response tokens list by using Add Response Token.
* Listen for Target responses and read response tokens with Platform Web SDK (Handle object class) or with at.js custom events.
* Send Target data to Google Analytics 4 through Platform Web SDK or at.js.
* Debug response tokens, including with the equivalent of the ttMeta plugin.
* Understand how response tokens differ from plug-ins.

**Glossary:**

* **Response tokens** *(product-specific)*: variables (in key value pairs) that you choose and enable to be sent as part of a Target response, with details about the activity, offer, experience, user profile, geo information, and more.
* **Handle object class** *(product-specific)*: in Platform Web SDK, the object class that has a meta data object and a data object, used to listen for Target responses and read the response tokens.
* **Default parameter types** *(product-specific)*: Built-in Profiles, Activity, Geo and Traffic Allocation Method. User profile attributes and Customer Attributes also display in the response tokens list.

**Guardrails:**

* Response tokens are delivered only through Target responses delivering an activity.
* Parameters with special characters do not display in the response tokens list. Only alphanumeric characters and underscores are supported.
* When sending data to Google Analytics via Platform Web SDK, make sure the response token key value pair are under the `alloy("sendEvent"` object.

**Prerequisites and permissions:**

* Only users with the Target Administrator role can activate or deactivate response tokens.
* Platform Web SDK version 2.6.0 or later, or at.js version 1.1 or later.

**Applicability:**

* The parameters `experience.trafficAllocationId` and `experience.trafficAllocationType` (Traffic Allocation Method) apply to Auto-Target and Automated Personalization activities only.
* Response tokens also work in Preview mode.

**Terminology:**

* Canonical name: Response tokens
* Variants: tokens
* Platform Web SDK = Adobe Experience Platform Web SDK
* Do not confuse: "plug-ins" (also written "plugins") ≠ "response tokens". Plug-ins deliver JavaScript to the page that executes upon delivery. Response tokens deliver an object that can then be read and acted upon using event listeners; this approach is safer and allows for easier development and maintenance of 3rd-party integrations.

**FAQ:**

* **Which role is required to activate or deactivate response tokens?** Response tokens can be activated or deactivated only by users with the Target Administrator role.
* **What happens if I am running at.js 1.0 (or earlier)?** You see the response tokens, but at.js cannot use them.
* **Can I have both Target Classic plugins and response tokens active at the same time?** Plugins and response tokens are available in parallel; however, plugins will be deprecated in the future.
* **Are response tokens delivered through all Target responses or only through Target responses delivering an activity?** Response tokens are delivered only through Target responses delivering an activity.
* **My Target Classic plugin included JavaScript. How do I replicate its functionality using response tokens?** When migrating to response tokens, this type of JavaScript must be kept in your codebase or tag management solution. You can trigger this code using Platform Web SDK or at.js custom events and pass the response token values to your JavaScript functions.
* **Does the response token still deliver content if it uses a deleted profile script or a profile parameter?** Yes, for users whose profiles still have the data corresponding to the profile script. For users that do not have that information saved in their profiles, or for new visitors, the token is not delivered. Target does not toggle off the token automatically, so if you no longer want the token to be delivered, you must toggle it off yourself.

**Troubleshooting:**

* **My profile/Customer Attributes parameter does not display in the response tokens list.** Cause: Target normally refreshes parameters every 15 minutes; this refresh depends on user action and data is refreshed only when you view the response tokens page, so Target has not yet refreshed the data. For a profile parameter that has not been passed through a Target request and has not loaded into the Target UI, use the Add Response Token button to add it.
* **I renamed my profile script, but the token using that script is still active with the old name.** Cause: users who have visited your website have the old profile script value saved in their profiles, and the token continues to pick up that value. Fix: to deliver content on the new name, toggle off the previous token and toggle on the new token.

**Examples:**

* Activating response tokens such as `activity.id` and `offer.id` in Administration > Response Tokens.
* Platform Web SDK: a code sample that adds a custom event handler directly to the HTML page to read response tokens, using the Handle object class; the `meta` object holds items such as `activity.id`, `activity.name`, `profile.foo` and `profile.bar`.
* at.js: a code sample that adds a custom event handler directly to the HTML page, using `adobe.target.event.REQUEST_SUCCEEDED`, to read the response.
* Sending data to Google Analytics 4: code added in the HTML page, via Platform Web SDK version 2.6.0 (or later) or via at.js, that sends the activity names and experience names from the response tokens.
* Google Analytics and debugging (at.js): code that lets you debug using Google Analytics.
* Debugging with the equivalent of the ttMeta plugin: code added to the HTML page, for debugging purposes, that pushes `CampaignName`, `CampaignId`, `RecipeName`, `RecipeId`, `OfferId`, `OfferName` and `MboxName` to `window.ttMETA`.

**Best practices:**

* Customers using at.js are encouraged to use response tokens and move away from plugins.

**Related pages:**

* Using geo targeting in activities (Geo parameters): Geo (c-target/c-audiences/c-target-rules/geo.md)

**Personas:**

* **admin:** Can activate response tokens in Administration > Response Tokens, such as `activity.id` and `offer.id`, from the default parameters of the Built-in Profiles, Activity, Geo and Traffic Allocation Method types. Can add a profile parameter that has not been passed through a Target request and, thus, has not loaded into the Target UI, by selecting Add Response Token, providing the token name and selecting Activate. The page states that parameters with special characters do not display in the list and that only alphanumeric characters and underscores are supported. Where: "Using response tokens".

**Onboarding:**

* **Level:** Intermediate, Experienced
* **First minimal step:** In Target, select Administration > Response Tokens and activate the desired response tokens, such as `activity.id` and `offer.id`.
* **Success check:** The variable is sent with Target responses, which can be validated in network calls.

+++

<!-- ai-section-version: 1 | source-hash: d3bdcb2e -->
