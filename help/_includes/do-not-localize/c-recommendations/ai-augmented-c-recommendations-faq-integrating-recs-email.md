---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** This page describes the three methods to integrate Target Recommendations with an Email Service Provider (ESP) for send-time personalization of recommendations in email: the Adobe Target Delivery API, the Adobe Target Rawbox API (rawbox email template) and the Recommendations Download API.

**Intents:**

* Choose among the three methods to integrate Target Recommendations with an ESP.
* Use the Delivery API to make per-customer, per-email requests for recommendations at email build time.
* Use a rawbox email template, including its required and optional parameters.
* Handle the scenarios a rawbox email system must handle, such as a response with no recommendations or a Target server timeout.
* Use the Recommendations Download API to request bulk recommendations for a list of products or categories in CSV format.

**Glossary:**

* **Rawbox** *(product-specific)*: similar to an mbox request, but for non-web environments, such as email service providers (ESPs).

**Guardrails:**

* Adobe Target supports send-time personalization of recommendations in email. Open-time personalization of recommendations is not supported.
* Capacity guidelines for the Delivery API and rawbox email template methods (methods 1 and 2): requests should be rate-limited to the lower of 1,000 requests per second or 25 times the peak daily traffic, and traffic should be ramped in steps of 200 requests per second each minute. To use higher rate limits, contact the account manager.
* Delivery API: default content cannot be returned with the Delivery API.
* Delivery API: provide a unique value for both `sessionId` and one of `tntId` or `thirdPartyId` for each email recipient (for each API call). Without unique values for these fields, the API response can slow or fail because of the many events generated within a single profile.
* Rawbox: the Adobe Experience Platform Web SDK and at.js are not available for rawbox requests, so the requests must be created manually.
* Rawbox: to use Recommendations in email, the rawbox call must usually include either `entity.id` or `entity.categoryId`, or both, depending on the type of recommendation criteria. `entity.id` is required for the criteria view/view, view/bought and bought/bought. `entity.categoryId` is required for the criteria most viewed by category and top sellers by category.
* Rawbox: the `mbox` parameter has a 250 character limit and cannot contain any of the following characters: `', ", %22, %27, <, >, %3C, %3E`.
* Rawbox: `mboxXDomain` is set to disabled to prevent the response from setting a cookie in non-web environments.
* Rawbox: `mboxPC` is required for recommendations that use a visitor's profile. Its validation is 1 < Length < 128, and it cannot contain more than a single "." (dot); the only dot allowed is for the profile location suffix.
* Rawbox: for `mboxSession` and `mboxPC`, provide a unique value for each email recipient (for each API call). Without unique values for these fields, the API response can slow or fail because of the large number of events generated within a single profile.
* Recommendations Download API: the recommendations server cannot directly track the performance of a recommendation or split traffic across multiple algorithm and template combinations. The recommendations are not tied to a visitor profile.

**Prerequisites and permissions:**

* Methods 1 and 2 require the ESP to make calls to an external API on a per-customer, per-email basis, and to wait for the content to be returned. Not all ESPs support these methods, so the ESP must be contacted to determine whether it is compatible with this integration pattern.
* Method 3 requires the ESP to join a list of recommendations by product ID or category ID to the list of emails. The ESP must have access to this data in its customer profile to perform the join, so the ESP must be contacted to determine whether it has access to this data and is compatible with this integration pattern.

**Terminology:**

* Acronym: ESP (Email Service Provider)
* Synonyms: "Delivery API" = "Adobe Target Delivery API"

**FAQ:**

* Which integration methods are available for Target Recommendations with an ESP? Three methods are available: Method 1, the Adobe Target Delivery API (Preferred); Method 2, the Adobe Target Rawbox API; and Method 3, the Recommendations Download API.
* Which method should be used? The capabilities of the ESP determine which method to use, and the account manager or consultant can help choose the best option.
* Is open-time personalization of recommendations supported? No. Adobe Target supports send-time personalization of recommendations in email.
* What is the Recommendations Download API used for? It is used to request bulk recommendations for a list of products or categories in CSV format.
* How is a recommendation set up for the Recommendations Download API? Set up a recommendation as usual, but choose download only in the presentation section instead of a template and mbox combination, then provide the ESP with the ID of the recommendation that was created.

**Troubleshooting:**

* `//ERROR: application server timeout` (the Target server times out and returns without data): the email application should search for that text and must be able to handle the error. The email provider has multiple options: try another server call immediately (recommended, perhaps with an attempt counter); discard that particular email and continue to the next one; or queue that particular email and rerun the failed emails as a batch at the end of the initial run.
* A valid response is received, but no recommendations are present: the response is the value set in the `mboxDefault` parameter.
* `//ERROR:`: generated by the load balancer when it cannot return content.
* `bad request`: listed conditions are that the `mbox` parameter is missing; either `mboxDefault` or the `mboxNoRedirect` parameter is not specified; the `mboxTrace` request parameter is specified but `mboxNoRedirect` is not; the `mboxTarget` parameter is not specified when mbox names end with the `-clicked` suffix.
* `Cannot redirect to default content, please specify mboxDefault parameter`: `mboxDefault` is not specified when no match for the request exists and the `mboxNoRedirect` parameter is not specified.
* `Invalid mbox name:= MBOX_NAME`: the `mbox` parameter contains invalid characters.

**Examples:**

* Delivery API (Method 1): a sample API delivery request, a POST to `https://clientcode.tt.omtrdc.net/rest/v1/mbox/?client=clientcode`, where `clientcode` is the Target client code.
* Rawbox (Method 2): a sample request URL that includes both `entity.id` and `entity.categoryId`: `https://client_code.tt.omtrdc.net/m2/client_code/ubox/raw?mbox=mbox_name&mboxSession=1396032094853-955654&mboxPC=1396032094853-955654&mboxXDomain=disabled&entity.event.detailsOnly=true&mboxDefault=nocontent&mboxNoRedirect=1&entity.id=2A229&entity.categoryId=5674`

**Best practices:**

* Delivery API (Method 1) is the preferred method for build-time email. It is not recommended for open-time use cases, because most email clients do not allow POST requests, and some email clients, such as Gmail or Outlook, can cache the content or block the image, and require the recipient to proactively allow the image to render.
* Rawbox: the email provider should have a default HTML block of recommendations to use when a valid response is received but no recommendations are present.
* Rawbox: if `entity.id` is passed, passing `entity.event.detailsOnly` set to true is highly recommended, to prevent the request from incrementing the number of tallied page views for an item, so as not to skew product view-based algorithms.
* Rawbox: if the `mboxNoRedirect` parameter is not present, `mboxDefault` should be an absolute URL that returns default content if no recommendation is available. If `mboxNoRedirect` is present, `mboxDefault` can be any text that indicates there are no recommendations, for example `no_content`.
* Rawbox: as a security best practice for `mboxDefault`, use authorized hosts to allowlist the default redirect URL domains. If the domain used in the `mboxDefault` URL is not allowlisted, a risk of an Open Redirect Vulnerability can be exposed.

**Related pages:**

* Using a rawbox and Target, for the important security notice: Create allowlists that specify hosts that are authorized to send mbox calls to Target (administrating-target/hosts.md)
* Setting up a Recommendations activity in Target for a rawbox: Form-Based Experience Composer (c-experiences/form-experience-composer.md)

**Personas:**

* **developer:** Can build rawbox requests with the parameters mbox, mboxXDomain set to disabled, entity.id, entity.event.detailsOnly, entity.categoryId, mboxDefault, mboxHost and mboxPC. The page states that the mbox parameter has a 250 character limit and cannot contain ', ", %22, %27, <, >, %3C or %3E. Where: "Required parameters".

**Onboarding:**

* **Level:** Experienced
* **First minimal step:** Set up a Recommendations activity in Target with the Form-Based Experience Composer option, when using a rawbox email template.

+++

<!-- ai-section-version: 1 | source-hash: 8ba8b12c -->
