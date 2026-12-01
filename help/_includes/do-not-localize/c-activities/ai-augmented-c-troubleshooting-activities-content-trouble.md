---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** Explains how to debug content delivery in Adobe Target when a page does not display the expected content, by using mboxTrace, mboxDebug, or the Adobe Experience Cloud Debugger, and lists common problems with their remedies.

**Intents:**

* Retrieve the authorization token that mboxTrace and mboxDebug require.
* Use mboxTrace to examine and debug a page in detail.
* Use mboxDebug URL parameters to check that the Target request fires and that the cookie is set, to disable mboxes, or to test geotargeting.
* Resolve common content delivery problems such as a Target cookie that does not get set or Target requests that are not firing.
* Define additional template rules for an Activity URL that contains query string parameters.
* Send double quotes in a Target profile attribute value.

**Glossary:**

* **mboxTrace** *(product-specific)*: Debugging tool that receives trace information attached to Target responses. Trace information reflects the outcome of a Target call (for example, a conversion or an impression) and any additional data that may help in determining why this outcome happened. Options: `?mboxTrace=console` prints into the console log as objects (for at.js, instead of popping a new browser window or outputting to the console as was in mbox.js, now deprecated, you need to inspect the Network request and look under Preview (Chrome) or Response (Firefox)), `?mboxTrace=json` prints into the console log as a literal JSON string, `?mboxTrace=window` prints into a popup window as a JSON string, and `?mboxTrace=disable` turns off tracing session mode.
* **mboxDebug** *(product-specific)*: Debugging tool enabled by appending an mboxDebug parameter to the end of a URL. `mboxDebug=1` opens a pop-up window with debugging details (cookie information, PCid and Session ID values, and all of the URLs). `mboxDisable=1` disables mboxes on the page. `mboxOverride.browserIp=<Insert IP address>` tests geotargeting by evaluating the IP address against any geotargeting or segmentation set in a campaign.
* **Adobe Experience Cloud Debugger** *(product-specific)*: Tool that helps you understand your Target implementation: view the library configuration, verify that custom parameters are passed correctly, turn on console logging, and disable all Target requests.
* **Authorization token** *(product-specific)*: Token retrieved in the Target UI and added as a parameter to the URL to enable mboxTrace or mboxDebug. Some mboxDebug parameters are available with or without authentication.
* **SegmentId** *(product-specific)*: In mboxTrace output, the IDs of segments, either from the reusable segments library or anonymous ones created for the particular campaign.
* **TargetId** *(product-specific)*: In mboxTrace output, the IDs of targets, either from the target expression library or anonymous targets for any segments from the campaign.
* **Matched** and **Unmatched** *(product-specific)*: In mboxTrace output, Matched means the request qualified for the specified segments or targets; Unmatched means the request did not qualify in this call for those segments or targets.
* **Activity URL** *(product-specific)*: The URL field that determines the page that qualifies visitors for the activity and renders the activity experiences to users.

**Guardrails:**

* The authorization token is valid for six hours.
* The URL fragment must be after the query string parameters: anything after the first `#` is a fragment identifier and causes debugging parameters not to function correctly.
* When you send values containing double quotes in a Target profile attribute, you must double escape them.

**Prerequisites and permissions:**

* To generate an authentication token, you must have one of the following user permissions:
  * At least Editor permission (or Approver).
  * Admin role on the workspace/product profile level. Workspaces are available to Target Premium customers only.
  * Admin Rights (Sysadmin permission) on the Adobe Target product level.

**Terminology:**

* Canonical name: mboxTrace, mboxDebug
* Acronym: VEC (Visual Experience Composer)
* Acronym: AEM (Adobe Experience Manager)
* **Do not confuse:** "mboxDebug" ≠ "mboxTrace". mboxDebug is especially useful when you set up Target on your page, to make sure that the Target request fires and that the cookie is set, but it does not go into the detail that is useful when debugging content delivery. mboxTrace is used to examine and debug the page in detail.

**FAQ:**

* **Why is an authorization token required to use mboxTrace and mboxDebug?** Because mboxTrace and mboxDebug can expose campaign data and profile data to external parties.
* **How do I retrieve the authorization token?** Access Administration > Implementation, click Generate New Authentication Token in the Debugger Tools section, and add the generated token as a parameter to your URL.
* **What should I use if my activity does not appear on my page or undesired content appears?** Use mboxTrace to examine and debug the page in detail.
* **What can cause a page not to display the expected content?** The cause can be an error in the activity code, a missing or misplaced Target request, or a conflict with another activity.
* **Does mboxTrace affect the normal functioning and appearance of my site?** No. The normal functioning and appearance of your site is not affected by mboxTrace. On pages with recommendations, visitors see your regular Recommendations design.

**Troubleshooting:**

* **Top sellers are not appearing in Recommendations:** The `SiteCatalyst: purchase` call cannot be used for Purchase algorithm traffic data. Use the `orderConfirmPage` call instead.
* **Form-based activities collide with Target Classic activities:** Form-based activities created with Target Standard/Premium might collide with activities created in the Target Classic UI that have the same priority and use the same Target request.
* **The Target cookie does not get set:** If your site has a sub domain, such as us.domain.com, but you need the Target cookie set on domain.com (instead of us.domain.com), you must override the `cookieDomain` setting.
* **Content flickers or is not shown when an element is also part of Adobe Experience Manager personalization:** If a DOM element is part of Adobe Experience Manager (AEM) personalization targeting and a Target activity, Target content might flicker or not be shown. To remedy this situation, you can disable AEM personalization on pages on which Target is running.
* **Redirect and remote offers fail to deliver because of an invalid URL:** If the redirect or remote offer uses an invalid URL, it might fail to be delivered. For redirect offers, the Target response can contain `/* invalid redirect offer URL */`. For remote offers, the Target response can contain `/* invalid remote offer URL */`. You can check the Target response in the browser or by using mboxTrace.
* **Target requests are not firing on my site:** at.js does not fire Target requests if you are using an invalid doctype. at.js requires the HTML 5 doctype.
* **When the URL contains query string parameters, the page might not qualify for the activity or display the personalized content:** When the Activity URL contains query string parameters, you can include template rules in addition to the base URL to define your query parameters, regardless of your targeted audience.

**Examples:**

* mboxTrace call that uses the window option with an authorization parameter: `https://www.mysite.com/page.html?mboxTrace=window&authorization=f543abf-0111-4061-9619-d41d665c59a6`
* Activity URL `https://shopping.mycart.com?type=Summers%20Offers` with additional template rules separated by an OR operator, with three options:
  * Option 1: replicate the URL and keep it in the template rule with the "contains" option. This ensures that the URL qualifies for the activity, but there are corner cases that can influence your reporting data with additional records to URLs that contain the base URL.
  * Option 2: restrict the URL "contains" condition with only the query string. The corner case discussed for Option 1 is applied, but the conditional setup is limited to the query string only.
  * Option 3: instead of targeting the complete URL, leverage a specific part of the URL, with template rules that specify a Query with type > is (case sensitive) > type=Summers%20Offers.
* Sending a double quote in a Target profile attribute value with `adobe.target.trackEvent`: the value `"Escape \\\"Double Quotes\\\" like this."` is sent in the `profile.tagLine` parameter of the `data-collection` mbox.

**Related pages:**

* Roles and permissions for Target Standard customers who need to generate an authentication token: Specify roles and Permissions (administrating-target/c-user-management/c-user-management/user-management.md)
* Enterprise permissions for Target Premium customers and for the workspace/product profile level Admin role: Configure enterprise permissions (administrating-target/c-user-management/property-channel/properties-overview.md)
* Form-based activities that collide with Target Classic activities with the same priority: Activity priority (c-activities/priority.md)
* Page that the Visual Experience Composer opens by default: Visual Experience Composer settings (administrating-target/visual-experience-composer-set-up.md)

**Personas:**

* **developer:** Can use the mboxTrace URL parameters ?mboxTrace=console, ?mboxTrace=json, ?mboxTrace=window and ?mboxTrace=disable to receive trace information attached to Target responses, with the authorization parameter added to the URL, to debug content delivery. Where: "mboxTrace".
* **marketer:** Can include template rules in addition to the base URL to define query parameters when the Activity URL contains query string parameters. The page describes three options, one of which sets a Query with type and is (case sensitive). Where: "Activities with query string parameters in the URL".

**Onboarding:**

* **Level:** Intermediate, Experienced
* **First minimal step:** Access Administration > Implementation, select Generate New Authentication Token in the Debugger Tools section, then add the generated token as a parameter to your URL, if you have at least Editor permission (or Approver), Admin role on the workspace/product profile level (workspaces are available to Target Premium customers only), or Admin Rights (Sysadmin permission) on the Adobe Target product level.

+++

<!-- ai-section-version: 1 | source-hash: 36c10b71 -->
