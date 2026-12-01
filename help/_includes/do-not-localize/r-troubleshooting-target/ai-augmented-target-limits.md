---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** This page lists the character limits and other limits (offer size, audiences, profiles, values, parameters, and so on) that affect activities and other elements in Adobe Target.

**Intents:**

* Find the limit that applies to a given element, such as names, audiences, experiences, mboxes, offers, entities, profile scripts, or targeting rules.
* Tell a hard limit from a recommended limit.
* Find the limits that apply to a given endpoint or implementation, such as Batch mbox v2, the Delivery API endpoint, at.js 1.x, or at.js 2.x.
* Identify the error or behavior that results when a limit is exceeded.
* Find the limits on API calls, content delivery requests, and uploads of customer attributes.

**Glossary:**

* **Concurrent requests** *(product-specific)*: two or more requests that are all sent to the Target server before the response is received for any of them. Target processes concurrent requests for the same session sequentially.

**Guardrails:**

* The limits on this page should be considered "hard" limits unless specified as "recommended".
* When the limits designated as "recommended" are approached or exceeded, performance can slow. Slow interface load times can also be caused by a very complex activity, such as many audiences, targets, and experiences all in one activity.
* Activities:
  * Activity names: 250 characters (hard limit).
  * Active live activities per account: 10,000 (recommended).
  * Active saved (and not ended) activities per account: 10,000 (recommended).
* Target API calls: 50 calls per minute for the Admin, Reporting, and bulk profile update APIs (hard limit). This limit does not apply to the Delivery and single profile update APIs.
* Audiences:
  * Audience names: 255 characters (hard limit).
  * Reusable audiences per account: 20,000 (recommended).
  * Audiences per mbox, metric, or experience: 50 (hard limit).
  * Reporting audiences/segments per activity: 50 (hard limit).
* categoryId parameter: 256 characters (hard limit).
* Content delivery:
  * Concurrent Target content delivery requests per user session: 100 (hard limit).
  * Mboxes per Target content delivery batch mbox request: 50 (hard limit).
  * HTTP POST body size for Target content delivery requests: 60 MB (hard limit).
  * Notifications per Target delivery batch request: 50 (recommended).
* Customer attributes:
  * Customer attribute names: 250 characters through feed or API (hard limit).
  * Customer attribute alias ID: 50 characters (hard limit).
  * Maximum file size for each upload using the HTTP method: 100 MB.
  * Maximum file size for each upload using the FTP method: 4 GB.
  * Number of attributes allowed to subscribe: 5 for Target Standard and 200 for Target Premium.
* Entities:
  * Maximum number of entities that can be referenced in a design, either hardcoded or via loops: 99.
  * Catalog size, recommended for best performance: fewer than one million items per environment and fewer than ten million items across all environments.
  * Catalog size, maximum: ten million items per environment and 100 million items across all environments. If you have between one million and ten million items per environment, performance of the Catalog Search UI is impacted. Target Recommendations, however, continues to produce and deliver recommendations.
  * Custom entity attributes: 100.
  * Single-value entity custom attributes: 15,000 characters for one-byte and two-byte UTF-8 encoded languages such as English and other Latin-script alphabets, or 10,000 characters for three-byte UTF-8 encoded languages such as Chinese, Japanese, and Korean.
  * Multi-value entity custom attributes: no more than 500 values, each value limited to 100 characters. The total number of characters across all values must conform to the limitations for the maximum length of single-value entity custom attributes.
  * entity.id for implementations that require capturing purchase information: 50 characters (hard limit), because the `productPurchasedId` mbox parameter captures the entity.ids.
  * entity.id for implementations that require view-based algorithms only: 1,000 characters (hard limit). View-based algorithms include view/view, most viewed, recently viewed, and so forth.
* excludedIds: 5 KB for POST requests; 2,083 characters minus the length of the URL for GET requests (hard limit). For GET requests, although the limit on the back end is 5 KB, Microsoft Internet Explorer limits the URL to 2,083 characters, so the realistic limit is 2,083 characters minus the current length of the URL.
* Experiences:
  * Experience names: 50 characters (hard limit).
  * Experiences per activity: 2,000 per Experience Targeting (XT), A/B Test, Multivariate Test (MVT), and Auto-Target activity; 30,000 per Automated Personalization (AP) activity (hard limit).
  * Modifications per experience: 50 on any activity (hard limit).
* mboxes:
  * In-mbox profile attribute value: 256 characters (hard limit).
  * In-mbox profile names: 128 characters (hard limit).
  * mbox names: 250 characters (hard limit).
  * mbox request URLs: 2,083 characters (hard limit), due to Microsoft Internet Explorer URL length restrictions.
  * mbox3rdPartyId parameter: 256 characters (hard limit).
  * mbox names for Delivery API (at.js 2.x), Batch mbox V2, and Adobe Experience Platform Web SDK (alloy.js) integrations can contain alphanumeric characters (A-Z, a-z, 0-9) and any of the following characters:

    ```
    - , . _ / = ` : ; & ! @ # $ % ^ & * ( ) _ + | ? ~ [ ] { }
    ```

  * mbox names for at.js 1.x integrations cannot contain any of the following characters:

    ```
    ' " %22 %27 < > %3C %3E
    ```

  * mbox parameters for standard mbox calls (hard limit, unless the request is shortened due to web browser limitations): 500 mbox parameters per mbox; 500 profile parameters per mbox; 50 per mbox for each other parameter type (URL, referring URL, and so on).
  * Batch Delivery API: 50 mboxes per batch request.
  * Batch Delivery API in the Mobile Services SDK: 50 mbox parameters, 50 profile parameters, and 50 for each other parameter type. These are limitations of the API itself, and it is not possible to send a request containing more than these numbers using the Batch Delivery API.
  * Batch mbox v2 and Delivery API endpoint (same limits for both): 100 mbox parameters; mbox parameter name max length 128; mbox parameter value cannot be null; mbox parameter value 5000; 50 profile parameters; profile parameter name max length 128; profile parameter value cannot be null; profile parameter value max length 256.
* Offers:
  * Offer names: 250 characters (hard limit).
  * Total offers: 150,000 (hard limit).
  * Offer size: 1024 KB for HTML offers; 1024 KB (for each experience) for visual offers from the UI; 1024 KB from the API. If you are using a global mbox, the limit is for the whole set of content returned for the page. Limiting offer size improves page load times.
* orderId parameter: 120 characters (recommended).
* orderTotal parameter: 120 characters (recommended).
* productPurchasedId parameter: 50 characters per comma-separated value and 250 characters in total (hard limit).
* Profile scripts:
  * Active profile scripts (those that are enabled): 300 (recommended).
  * Total profile scripts per account: 2,000 (recommended).
  * Profile scripts can execute a limited number of instructions.
* Properties: 5,000 (recommended).
* sessionID: can be any printable string except a space, question mark ( ? ), curly braces ( { } ), or a forward slash ( / ). It should be between 1 and 128 characters in length.
* Script profile input box in the Target UI: 2,000 characters (recommended). It depends on the size of the encoded string, which could be much longer than the raw string. If the string is too large, it fails before it gets to Adobe Target.
* Script profiles:
  * Script profile names: 50 characters (hard limit).
  * Script profile values: 2,048 characters (hard limit).
* Success metrics: 200 per activity (hard limit).
* Targeting:
  * Target conditions: 1,000 values (recommended). This refers to the number of line-separated values in the targeting text area.
  * Targeting rules: 2,500 characters per targeting rule value (recommended).
  * Targeting rules: 50,000 unique values per audience across targeting rules (recommended).
  * Targeting rules: 100,000 unique targeting rule values per activity (recommended).

**Terminology:**

* Acronym: XT (Experience Targeting)
* Acronym: MVT (Multivariate Test)
* Acronym: AP (Automated Personalization)
* Canonical name: Adobe Experience Platform Web SDK — variant: alloy.js

**FAQ:**

* **Are the limits on this page hard limits?** The limits should be considered "hard" limits unless specified as "recommended".
* **What happens when the limits designated as "recommended" are approached or exceeded?** Performance can slow.
* **Does the limit of 50 calls per minute apply to the Delivery API?** No. It applies to the Admin, Reporting, and bulk profile update APIs, and it does not apply to the Delivery and single profile update APIs.
* **What happens if more than 100 concurrent content delivery requests are sent for a user session?** All subsequent requests for that user session are blocked.
* **How many mboxes can a content delivery batch mbox request contain?** The limit is 50 mboxes per Target content delivery batch mbox request.
* **What happens to values of more than 256 characters in an in-mbox profile attribute?** They are truncated when using at.js 1.x. You receive an error message when using at.js 2.x or the Adobe Experience Platform Web SDK, and values are not automatically truncated.

**Troubleshooting:**

* `503 HTTP status` error message: Target returns it when more than 50 API calls per minute are made.
* `HTTP 420 Too Many Requests` with the message "Too many requests with same session ID" (Delivery API and Batch Mbox v2): more than 100 concurrent Target content delivery requests for a given user session. For the legacy mbox API, default content with the comment "Too many requests with same session ID" is returned. For at.js, default content is displayed.
* `HTTP 400` with the message `size must be between 0 and 50`: more than 50 mboxes per Target content delivery batch mbox request. Batch mbox requests are processed sequentially, so the more mboxes on the batch request, the more response latency can be expected, and therefore the potential for timeouts. If experience rendering is blocked on these high latency batch requests, users could wait for experiences to render and the user experience could be degraded.
* `HTTP 413 Request Entity Too Large`: the HTTP POST body size of a Target content delivery request exceeds 60 MB.
* Increased response latency and timeouts: exceeding 50 notifications per Target delivery batch request likely results in them. Batch notification requests are processed sequentially, so timeouts and any subsequent retries could cause even more latency.
* "The number of mboxParameters cannot exceed 50.": a request sent with the Batch Delivery API in the Mobile Services SDK contains more than the limits of the API.
* "The content for the experience is too large to deliver. Please modify the experience to affect less page code.": the offer size limit is exceeded.
* Activity sync errors: the limit of 150,000 offers is exceeded.
* 400 error: the total length of the `productPurchasedId` parameter is above 250 characters. Individual values longer than 50 characters are truncated by the system.
* Script profile disabled by the system: for a String return value, the size of the return value exceeds 2,048 characters; for an array return value, the size of the concatenated values of the array exceeds 2,048 characters.

**Examples:**

* Target conditions limit: entering 1,000 zip codes into a zip code target is an example of the number of line-separated values in the targeting text area.

**Best practices:**

* Highly complex activities should be reviewed with Adobe Consulting and tested in a limited environment before being released to production.
* For performance reasons, a script profile return value no longer than 256 characters is recommended.

**Related pages:**

* Recommendations for limiting profile script complexity: Best practices in Profile attributes (c-target/c-visitor-profile/profile-parameters.md)

**Personas:**

* **admin:** Can check the limit of 50 calls per minute for the Admin, Reporting, and bulk profile update APIs. This limit does not apply to the Delivery and single profile update APIs. If more than 50 API calls per minute are made, Target returns a 503 HTTP status error message. Where: "Target API calls".
* **developer:** Can check the content delivery limits of 100 concurrent requests per user session, 50 mboxes per batch mbox request, and 60 MB for the HTTP POST body. The page states that exceeding 50 mboxes returns HTTP 400 with the message size must be between 0 and 50, and exceeding 60 MB returns HTTP 413 Request Entity Too Large. Where: "Content delivery".

**Onboarding:**

* **Level:** Intermediate
* **First minimal step:** Review highly complex activities with Adobe Consulting and test them in a limited environment before releasing them to production, as the page says they should be.
* **Next:** Find recommendations for limiting profile script complexity: Best practices (c-target/c-visitor-profile/profile-parameters.md)

+++

<!-- ai-section-version: 1 | source-hash: 93de156e -->
