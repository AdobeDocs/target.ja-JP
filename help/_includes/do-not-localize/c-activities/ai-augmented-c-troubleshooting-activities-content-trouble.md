---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** This page explains how to debug content delivery in Adobe Target when a page does not display the expected content, using mboxTrace, mboxDebug, or the Adobe Experience Cloud Debugger, and lists common problems and their remedies.

**Intents:**

* Retrieve the authorization token needed to use mboxTrace and mboxDebug.
* Examine a Target request with mboxTrace, mboxDebug, or the Adobe Experience Cloud Debugger.
* Use mboxTrace on pages with recommendations.
* Test geotargeting with the `mboxOverride.browserIp` URL parameter.
* Resolve common content delivery problems such as a Target cookie that does not get set or requests that are not firing.
* Define template rules for activities whose URL contains query string parameters.
* Escape double quotes in profile attribute values.

**Glossary:**

* **mboxTrace** *(product-specific)*: Debugging tool, used through the mboxTrace URL parameter, that lets you receive trace information attached to Target responses. Trace information reflects the outcome of a Target call (for example, a conversion or an impression) and additional data that may help determine why the outcome happened.
* **mboxDebug** *(product-specific)*: Parameter appended to the end of a URL. It is especially useful when you set up Target on your page, to make sure that the Target request fires and that the cookie is set. It does not go into the detail that is useful when debugging content delivery.
* **Adobe Experience Cloud Debugger** *(product-specific)*: Tool that helps you understand your Target implementation. You can view your library configuration, verify that your custom parameters are passed correctly, turn on console logging, and disable all Target requests.
* **Authorization token** *(product-specific)*: Token retrieved in the Target UI that is added as a parameter to your URL.
* **SegmentId** *(product-specific)*: In mboxTrace output, the IDs of segments, either from the reusable segments library or anonymous ones created for the particular campaign.
* **TargetId** *(product-specific)*: In mboxTrace output, the IDs of targets, either from the target expression library or anonymous targets for any segments from the campaign.
* **Matched** and **Unmatched** *(product-specific)*: In mboxTrace output, Matched means the request qualified for the specified segments or targets. Unmatched means the request did not qualify in this call for those segments or targets.
* **Activity URL** *(product-specific)*: Field that determines the page that qualifies visitors for the activity and renders the activity experiences to users.
* **Page Delivery** *(product-specific)*: Setting, reached through the Configure gear icon in the Visual Experience Composer (VEC), where you specify a different page in the Activity URL field.

**Guardrails:**

* The authorization token is valid for six hours.
* mboxTrace and mboxDebug can expose campaign data and profile data to external parties, so an authorization token is required. Some mboxDebug parameters are available with or without authentication.
* Ensure that the URL fragment is after query string parameters. Anything after the first `#` is a fragment identifier and causes debugging parameters not to function correctly.
* When you send values containing double quotes in a Target profile attribute, you must double escape them.

**Prerequisites and permissions:**

To generate an authentication token, you must have one of the following user permissions:

* At least Editor permission (or Approver).
* Admin role on the workspace/product profile level.
* Admin Rights (Sysadmin permission) on the Adobe Target product level.

**Applicability:**

* Workspaces are available to Target Premium customers only.

**Terminology:**

* Canonical name: Adobe Target. Variant: Target.
* Synonyms: "authorization token" = "authentication token" (the page uses both forms for the token generated with Generate New Authentication Token).
* Acronym: AEM (Adobe Experience Manager), as used on the page.

**FAQ:**

* **How long is the authorization token valid?** The token is valid for six hours.
* **Where do I retrieve the authorization token?** Access Administration > Implementation, then select Generate New Authentication Token in the Debugger Tools section.
* **What should I use if my activity does not appear on my page or undesired content appears?** Use mboxTrace to examine and debug the page in detail.
* **Does mboxTrace affect my site?** On pages with recommendations, the normal functioning and appearance of your site is not affected by mboxTrace. Visitors see your regular Recommendations design.
* **How do I return to the normal display mode after using mboxTrace?** When you are done with the mboxTrace details on pages with recommendations, add `=disable` and press Enter.
* **Why are top sellers not appearing in Recommendations?** The `SiteCatalyst: purchase` call cannot be used for Purchase algorithm traffic data. Use the `orderConfirmPage` call instead.

**Troubleshooting:**

* **Top sellers are not appearing in Recommendations:** The `SiteCatalyst: purchase` call cannot be used for Purchase algorithm traffic data. Use the `orderConfirmPage` call instead.
* **Form-based activities collide with Target Classic activities:** Form-based activities created with Target Standard/Premium might collide with activities created in the Target Classic UI that have the same priority and use the same Target request.
* **The Target cookie does not get set:** If your site has a sub domain, such as us.domain.com, but you need the Target cookie set on domain.com, you must override the `cookieDomain` setting.
* **Content flickers or is not shown when an element is also part of Adobe Experience Manager personalization:** If a DOM element is part of AEM personalization targeting and a Target activity, Target content might flicker or not be shown. To remedy this situation, you can disable AEM personalization on pages on which Target is running.
* **Redirect and remote offers fail to deliver because of an invalid URL:** If the redirect or remote offer uses an invalid URL, it might fail to be delivered. For redirect offers, the Target response can contain `/* invalid redirect offer URL */`. For remote offers, the Target response can contain `/* invalid remote offer URL */`. You can check the Target response in the browser or by using mboxTrace.
* **Target requests are not firing on my site:** at.js does not fire Target requests if you are using an invalid doctype. at.js requires the HTML 5 doctype.
* **When the URL contains query string parameters, the page might not qualify for the activity or display the personalized content:** You can include template rules in addition to the base URL to define your query parameters.

**Examples:**

* mboxTrace call: `https://www.mysite.com/page.html?mboxTrace=window&authorization=f543abf-0111-4061-9619-d41d665c59a6`
* Template rules for the URL `https://shopping.mycart.com?type=Summers%20Offers`, separated by an OR operator: Option 1 replicates the URL with the "contains" option, Option 2 restricts the "contains" condition to the query string only, and Option 3 specifies a Query with type > is (case sensitive) > type=Summers%20Offers.
* Profile attribute value with double quotes: `"profile.tagLine": "Escape \\\"Double Quotes\\\" like this."`

**Related pages:**

* To understand roles and permissions for Target Standard customers: Specify roles and Permissions (administrating-target/c-user-management/c-user-management/user-management.md)
* To understand enterprise permissions for Target Premium customers: Configure enterprise permissions (administrating-target/c-user-management/property-channel/properties-overview.md)
* For activities that collide because they have the same priority and use the same Target request: Activity priority (c-activities/priority.md)
* To set the page the VEC opens by default: Visual Experience Composer settings (administrating-target/visual-experience-composer-set-up.md)

**Personas:**

* **developer:** Can add the authorization token as a parameter to a URL and use mboxTrace with the console, json, window or disable values, or mboxDebug=1, mboxDisable=1 and mboxOverride.browserIp, to examine a Target request. Can double escape double quotes in profile attribute values sent with adobe.target.trackEvent. The page states that the authorization token is valid for six hours. Where: "Debugging tools".
* **marketer:** Can set the Activity URL in the Visual Experience Composer through the Configure gear icon and Page Delivery. Can add template rules to the base URL when it contains query string parameters, using Option 1, Option 2 or Option 3. The page states that the page might not qualify for the activity when the URL contains query string parameters. Where: "Activities with query string parameters in the URL".

**Onboarding:**

* **Level:** Intermediate, Experienced
* **First minimal step:** Access Administration > Implementation and select Generate New Authentication Token in the Debugger Tools section.
* **Success check:** Trace information is attached to the Target response, and mboxTrace shows details about your campaign or activity and profile, including which activities were evaluated for each location.
* **Previous:** To understand roles and permissions for Target Standard customers: Specify roles and Permissions (administrating-target/c-user-management/c-user-management/user-management.md); To understand enterprise permissions for Target Premium customers: Configure enterprise permissions (administrating-target/c-user-management/property-channel/properties-overview.md)
* **Next:** For activities that collide because they have the same priority and use the same Target request: Activity priority (c-activities/priority.md)

+++

<!-- ai-section-version: 1 | source-hash: 1a96f62b -->
