---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** The page lists the character limits and other limits (offer size, audiences, profiles, values, parameters, and so on) that affect activities and other elements in Adobe Target, grouped by area, and in most tables shows in a Type column whether a limit is hard or recommended.

**Intents:**

* Find the limit for an item such as activity names, experiences, audiences, mbox names, offers, profile scripts, or customer attributes.
* Find, when the page gives it, whether a limit is hard or recommended.
* Find the limits that apply to mbox parameters for standard mbox calls, the Batch Delivery API, and the Batch mbox v2 and Delivery API endpoints.
* Find the limits on API calls and on content delivery requests, and the error behavior when they are exceeded.
* Find the size limits for offers and the limits for entities, entity custom attributes, entity.id, and excludedIds.

**Glossary:**

* **Hard limit:** A limit listed on the page as Hard. The page states that the limits are hard limits unless they are specified as recommended.
* **Recommended limit:** A limit listed on the page as Recommended. The page states that performance can slow when a recommended limit is approached or exceeded.
* **Type column:** The column in the tables that shows whether a limit is hard or recommended.
* **Concurrent requests:** Two or more requests that are all sent to the Target server before the response is received for any of them. *(product-specific)*
* **In-mbox profile attribute value:** The value of an in-mbox profile attribute; the page gives a limit for it. *(product-specific)*
* **Script profile values:** The return values of profile scripts; the page gives a limit for them. *(product-specific)*
* **View-based algorithms:** Algorithms that include view/view, most viewed, recently viewed, and so on. *(product-specific)*
* **Batch Delivery API, Batch mbox v2, and Delivery API:** APIs and endpoints for which the page lists separate parameter limits. *(product-specific)*

**Guardrails:**

* Activities and experiences:
  * Activity names: 250 characters (hard limit).
  * Active live activities per account: 10,000 (recommended).
  * Active saved (and not ended) activities per account: 10,000 (recommended).
  * Experience names: 50 characters (hard limit).
  * Experiences per Experience Targeting (XT), A/B Test, Multivariate Test (MVT), and Auto-Target activity: 2,000 (hard limit).
  * Experiences per Automated Personalization (AP) activity: 30,000 (hard limit).
  * Modifications per experience: 50 (hard limit).
  * Success metrics per activity: 200 (hard limit).
* Audiences, targeting, and reporting:
  * Audience names: 255 characters (hard limit).
  * Reusable audiences per account: 20,000 (recommended).
  * Audiences per mbox, metric, or experience: 50 (hard limit).
  * Reporting audiences/segments per activity: 50 (hard limit).
  * Target condition values: 1,000 (recommended).
  * Characters per targeting rule value: 2,500 (recommended).
  * Unique values per audience across targeting rules: 50,000 (recommended).
  * Unique targeting rule values per activity: 100,000 (recommended).
* Mboxes and parameters:
  * In-mbox profile names: 128 characters (hard limit).
  * mbox request URLs: 2,083 characters (hard limit).
  * mbox3rdPartyId parameter: 256 characters (hard limit).
  * mbox names: 250 characters (hard limit).
  * In-mbox profile attribute values: 256 characters (hard limit).
  * Standard mbox calls (hard limits): 500 mbox parameters per mbox, 500 profile parameters per mbox, and 50 per mbox for each other parameter type (URL, referring URL, and so on). These limits apply unless the request is shortened due to web browser limitations.
  * Batch Delivery API (hard limits): 50 mboxes per batch request. In the Mobile Services SDK: 50 mbox parameters, 50 profile parameters, and 50 for each other parameter type.
  * Batch mbox v2 and Delivery API endpoints (hard limits, identical for both): 100 mbox parameters; mbox parameter name with a maximum length of 128; mbox parameter value that cannot be null, with a limit of 5000; 50 profile parameters; profile parameter name with a maximum length of 128; profile parameter value that cannot be null, with a maximum length of 256.
  * sessionID: any printable string except a space, question mark ( ? ), curly braces ( { } ), or a forward slash ( / ); the length must be between 1 and 128 characters.
* API calls and content delivery:
  * Admin, Reporting, and bulk profile update APIs: 50 calls per minute (hard limit). This limit does not apply to the Delivery and single profile update APIs.
  * Concurrent content delivery requests per user session: 100 (hard limit).
  * mboxes per content delivery batch mbox request: 50 (hard limit).
  * HTTP POST body size for content delivery requests: 60 MB (hard limit).
  * Notifications per delivery batch request: 50 (recommended).
* Offers:
  * Offer names: 250 characters (hard limit).
  * Number of offers: 150,000 total offers (hard limit).
  * Offer size (hard limits): 1024 KB for HTML offers, 1024 KB (for each experience) for visual offers from the UI, and 1024 KB from the API. If you are using a global mbox, the limit is for the whole set of content returned for the page.
* Profiles and scripts:
  * Active profile scripts (those that are enabled): 300 (recommended).
  * Total profile scripts per account: 2,000 (recommended).
  * Script profile input box in the Target UI: 2,000 characters (recommended).
  * Script profile names: 50 characters (hard limit).
  * Script profile values: 2,048 characters (hard limit).
* Recommendations section of the page (hard limits, recommended values, and maximums):
  * categoryId parameter: 256 characters (hard limit).
  * orderId parameter: 120 characters (recommended).
  * orderTotal parameter: 120 characters (recommended).
  * productPurchasedId parameter: 50 characters per comma-separated value and 250 characters in total (hard limit).
  * Entities referenced in a design, either hardcoded or through loops: 99 (maximum).
  * Catalog size for best performance: fewer than one million items per environment and fewer than ten million items across all environments (recommended).
  * Catalog size: ten million items per environment and 100 million items across all environments (maximum).
  * Entity custom attributes: the maximum number is 100.
  * Single-value entity custom attribute: 15,000 characters for one-byte and two-byte UTF-8 encoded languages such as English and other Latin-script alphabets; 10,000 characters for three-byte UTF-8 encoded languages such as Chinese, Japanese, and Korean.
  * Multi-value entity custom attribute: 500 values, with 100 characters per value. The total number of characters across all values must conform to the limits for the maximum length of single-value entity custom attributes.
  * entity.id: 50 characters for implementations that require capturing purchase information; 1,000 characters for implementations that require view-based algorithms only.
  * excludedIds: 5 KB for POST requests; 2,083 characters minus the length of the URL for GET requests.
* Customer attributes and properties:
  * Customer attribute names: 250 characters (hard limit), through feed or API.
  * Customer attribute alias ID: 50 characters (hard limit).
  * Maximum file size for each customer attribute upload using the HTTP method: 100 MB (hard limit).
  * Maximum file size for each customer attribute upload using the FTP method: 4 GB (hard limit).
  * Customer attributes allowed to subscribe: 5 for Target Standard and 200 for Target Premium (hard limit).
  * Properties: 5,000 (recommended).

**Applicability:**

* Modifications per experience limit: applies to any activity.
* Allowed mbox name characters (alphanumeric characters A-Z, a-z, 0-9 and a listed set of special characters): applies to Delivery API (at.js 2.*x*), Batch mbox V2, and Adobe Experience Platform Web SDK (alloy.js) integrations.
* Forbidden mbox name characters (' " %22 %27 < > %3C %3E): applies to at.js 1.*x* integrations.
* Values of more than 256 characters for in-mbox profile attributes: truncated when using at.js 1.*x*; sending them returns an error message when using at.js 2.*x* or the Adobe Experience Platform Web SDK, and values are not automatically truncated.
* The Mobile Services SDK limits for the Batch Delivery API are limitations of the API itself, so it is not possible to send a request that contains more than these numbers.

**Terminology:**

* Canonical name: Adobe Target — variants: Target
* Acronyms used on the page: XT = Experience Targeting; MVT = Multivariate Test; AP = Automated Personalization

**FAQ:**

* **Are the limits on this page hard or recommended?** The limits are hard limits unless they are specified as recommended; the Type column shows which one applies.
* **What happens when a recommended limit is approached or exceeded?** Performance can slow. Slow interface load times can also be caused by a very complex activity, such as many audiences, targets, and experiences all in one activity.
* **What is the limit for API calls per minute?** 50 calls per minute for the Admin, Reporting, and bulk profile update APIs; the limit does not apply to the Delivery and single profile update APIs.
* **What is the limit for mbox names?** 250 characters (hard limit).
* **What is the size limit for offers?** 1024 KB for HTML offers, 1024 KB (for each experience) for visual offers from the UI, and 1024 KB from the API (hard limits).
* **How many mboxes can a batch mbox request contain?** 50 mboxes per content delivery batch mbox request (hard limit).

**Troubleshooting:**

* "503 HTTP status": returned by Target when more than 50 API calls per minute are made. The page gives no resolution.
* "The number of mboxParameters cannot exceed 50.": returned by the API when a request exceeds the limits of the Batch Delivery API in the Mobile Services SDK (50 mbox parameters, 50 profile parameters, and 50 for each other parameter type). The page gives no resolution.
* Error code HTTP 420 Too Many Requests with the message "Too many requests with same session ID": returned by the Delivery API and Batch Mbox v2 when more than 100 concurrent content delivery requests are sent for a given user session. All subsequent requests for that user session are blocked. For the legacy mbox API the response is default content with the comment "Too many requests with same session ID"; for at.js, default content is displayed.
* `HTTP 400` with the message `size must be between 0 and 50`: result of exceeding 50 mboxes per content delivery batch mbox request.
* `HTTP 413 Request Entity Too Large`: result of exceeding 60 MB on the HTTP POST body size of a content delivery request.
* Increased response latency and timeouts: likely result of exceeding 50 notifications per delivery batch request.
* "The content for the experience is too large to deliver. Please modify the experience to affect less page code.": appears when the offer size limit is exceeded.
* Activity sync errors: occur if the limit of 150,000 offers is exceeded.
* Script disabled by the system: happens when the size of a string return value, or of the concatenated values of an array return value, exceeds 2,048 characters.
* Individual productPurchasedId values longer than 50 characters are truncated by the system; total lengths above 250 characters result in a 400 error.
* Catalog Search UI performance impacted: happens with between one million and ten million items per environment; Target Recommendations continues to produce and deliver recommendations.

**Examples:**

* Target condition values: the number of line-separated values in the targeting text area, for example entering 1,000 zip codes into a zip code target.

**Best practices:**

* Review highly complex activities with Adobe Consulting and test them in a limited environment before releasing them to production.
* For script profile values, a return value that is no longer than 256 characters is recommended for performance reasons.

**Related pages:**

* Limiting profile script complexity: Best practices (c-target/c-visitor-profile/profile-parameters.md)

**Personas:**

* **admin:** Can review the limits for activities, audiences, offers, profile scripts and customer attributes, and check in the Type column whether each limit is hard or recommended. For example, activity names have 250 characters, offers total 150,000, and customer attributes allowed to subscribe are 5 for Target Standard and 200 for Target Premium. The page states that the limits are hard limits unless they are specified as recommended. Where: "Limits".
* **developer:** Can check the limits for mbox parameters, the Batch Delivery API, the Batch mbox v2 and Delivery API endpoints, sessionID and productPurchasedId. For example, Admin, Reporting and bulk profile update APIs allow 50 calls per minute. The page states that exceeding 50 mboxes per content delivery batch mbox request returns `HTTP 400` with the message `size must be between 0 and 50`. Where: "Content delivery and API calls".

**Onboarding:**

* **Level:** Intermediate
* **First minimal step:** Review highly complex activities with Adobe Consulting and test them in a limited environment before releasing them to production.

+++

<!-- ai-section-version: 1 | source-hash: 6abbabef -->
