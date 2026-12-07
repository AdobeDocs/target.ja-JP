---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** Response tokens output Adobe Target information (activity, offer, experience, user profile, geo information, and more) to the web page of a brand, and the page explains how to activate them, how to listen for responses and read their values with Platform Web SDK or at.js, how to send the data to Google Analytics 4, and how to debug.

**Intents:**

* Activate response tokens, such as `activity.id` and `offer.id`, in Administration > Response Tokens.
* Add a response token for a profile parameter that has not been passed through a Target request.
* Listen for Target responses and read response tokens with the Handle object class (Platform Web SDK) or with at.js custom events.
* Send Target data to Google Analytics 4 with Platform Web SDK or at.js.
* Debug response tokens, including with the equivalent of the ttMeta plugin.
* Understand how response tokens differ from plug-ins and how to replicate the functionality of a plugin that included JavaScript using response tokens.

**Glossary:**

* **Response tokens** *(product-specific)*: variables, in key-value pairs, that are sent as part of a Target response. A variable is enabled with a switch, and it is then sent with Target responses, where it can be validated in network calls.
* **Plug-ins** *(product-specific)*: deliver JavaScript to the page that executes upon delivery.
* **Handle object class:** the class, with a metadata object and a data object, that Platform Web SDK uses to listen for Target responses and read the response tokens.
* **Meta:** metadata that is passed to the page. **Data:** values of the metadata passed to the page.
* **Type – Personalization.decision:** indicates whether the decision was made by the Target or Offer Decisioning provider.
* **DecisionProvider – TGT:** TGT stands for Target, which provides the response token metadata and values to the page.
* **Built-in Profiles, Activity, Geo, Traffic Allocation Method:** the types under which the parameters available by default are listed. User profile attributes and Customer Attributes also display in the list.
* **`profile.activeActivities`:** returns an array of the `activityIds` that the visitor is qualified for. It increments as users are qualified.
* **`experience.trafficAllocationId`:** returns 0 if a visitor received an experience from being in "control" traffic and 1 if a visitor received an experience from the "targeted" traffic distribution. **`experience.trafficAllocationType`:** returns "control" or "targeted."

**Guardrails:**

* Parameters with special characters do not display in the list. Only alphanumeric characters and underscores are supported.
* Response tokens are delivered only through Target responses delivering an activity.
* With at.js, some plugins that rely on internal methods that existed in mbox.js (now deprecated), but not in at.js, are delivered but fail.

**Prerequisites and permissions:**

* Platform Web SDK version 2.6.0 or later, or at.js version 1.1 or later.
* Response tokens can be activated or deactivated only by users with the Target Administrator role.

**Applicability:**

* The traffic allocation parameters `experience.trafficAllocationId` and `experience.trafficAllocationType` apply to Auto-Target and Automated Personalization activities only.
* Response tokens also work in Preview mode.

**Terminology:**

* Canonical name: Response tokens — variants: Response Tokens (the Administration menu entry).
* Canonical name: Adobe Experience Platform Web SDK — variants: Platform Web SDK.
* Synonyms: "plug-ins" = "plugins".
* Do not confuse: "plug-ins" ≠ "response tokens". Plug-ins deliver JavaScript to the page that executes upon delivery, while response tokens deliver an object that can then be read and acted upon with event listeners.
* Do not confuse: "Platform Web SDK" (Handle object class) ≠ "at.js" (custom events) when listening for responses.

**FAQ:**

* **Which role is required to activate or deactivate response tokens?** Only users with the Target Administrator role.
* **What happens if I am running at.js 1.0 (or earlier)?** The response tokens are visible, but at.js cannot use them.
* **Can I have both Target Classic plugins and response tokens active at the same time?** Plugins and response tokens are available in parallel. However, plugins will be deprecated in the future.
* **Are response tokens delivered through all Target responses or only through Target responses delivering an activity?** Only through Target responses delivering an activity.
* **My Target Classic plugin included JavaScript. How do I replicate its functionality using response tokens?** When migrating to response tokens, this type of JavaScript must be kept in the codebase or tag management solution. The code can be triggered with Platform Web SDK or at.js custom events, passing the response token values to the JavaScript functions.
* **When are attributes that have changed removed from the list?** Target refreshes the attributes at regular intervals, and any attribute that is not toggled on is removed during the next refresh. An attribute that was toggled on and has since been removed stays in the attribute list until it is toggled off.

**Troubleshooting:**

* A profile or Customer Attributes parameter does not display in the response tokens list: Target normally refreshes parameters every 15 minutes, the refresh depends on user action, and data is refreshed only when the response tokens page is viewed. When the parameters do not display in the list, Target has not yet refreshed the data.
* A response token still delivers content after its profile script or profile parameter was deleted: response tokens extract information from user profiles and then deliver it, and deleting a profile script or parameter does not remove the information from the user profiles. For users that do not have that information saved in their profiles, or for new visitors, the token is not delivered. Target does not toggle off the token automatically, so when a profile script is deleted and the token should no longer be delivered, toggle off the token.
* A token still uses the old name of a renamed profile script: users who have visited the website have the old profile script value saved in their profiles, and the token continues to pick up that old value. To deliver content on the new name, toggle off the previous token and toggle on the new token.

**Examples:**

* On a page with two Target requests delivering two different activities, the second request includes both activities in `profile.activeActivities`.

**Best practices:**

* Recommendation: customers using at.js are encouraged to use response tokens and move away from plugins.

**Related pages:**

* For more information about using geo targeting in activities: Geo (c-target/c-audiences/c-target-rules/geo.md)

**Personas:**

* **admin:** Can activate or deactivate response tokens in Administration > Response Tokens, such as `activity.id` and `offer.id`. Can add a response token for a profile parameter that has not been passed through a Target request by providing the token name and selecting Activate. Can toggle off a token when its profile script is deleted, or toggle off the previous token and toggle on the new one when a profile script is renamed. The page states that only users with the Target Administrator role can activate or deactivate response tokens. Where: "Response token FAQs".

**Onboarding:**

* **Level:** Intermediate, Experienced
* **First minimal step:** In Target, select Administration > Response Tokens and activate the response tokens you want, such as `activity.id` and `offer.id`.
* **Success check:** The activated response token is sent with Target responses, where its value can be validated in network calls. Response tokens also work in Preview mode.

+++

<!-- ai-section-version: 1 | source-hash: dd73d118 -->
