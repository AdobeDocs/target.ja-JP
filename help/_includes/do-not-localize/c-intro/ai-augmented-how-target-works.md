---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** Adobe Target works through the Adobe Experience Platform Web SDK or at.js JavaScript libraries that request content in real time, with activity types that determine the content displayed, an Edge Network that serves visitors, protection of the user experience, SEO-friendly testing guidelines, and bot detection.

**Intents:**

* Choose between the Adobe Experience Platform Web SDK and at.js to implement Target on a website.
* Understand what each activity type does (A/B Test, Auto-Allocate, Auto-Target, Automated Personalization, Experience Targeting, Multivariate Test, Recommendations).
* Understand how Target Edge Clusters and Central Clusters serve visitors and where they are located.
* Understand how Target protects the user experience when a visitor's browser cannot connect to Target.
* Follow SEO guidelines when running tests with Target.
* Understand how Target handles known bot traffic.

**Glossary:**

* **Experience** *(product-specific)*: in Target, each element on the page is part of a single experience, which can include multiple elements.
* **A/B Test** *(product-specific)*: an activity type in which content is randomly chosen from the assigned experiences, with a traffic allocation percentage that you can set for each experience.
* **Auto-Allocate** *(product-specific)*: an activity type that identifies the winning experience among two or more options and automatically reallocates more traffic to the winner.
* **Auto-Target** *(product-specific)*: an activity type that uses advanced machine learning to choose from multiple high-performing, marketer-defined experiences and delivers the most tailored experience to each visitor based on individual customer profiles and the behavior of previous visitors with similar profiles.
* **Automated Personalization** *(product-specific)*: an activity type that combines offers or messages and uses advanced machine learning to match different variations to each visitor, based on individual customer profiles.
* **Experience Targeting** *(product-specific)*: an activity type that delivers content to specific audiences based on marketer-defined rules and criteria, including geotargeting.
* **Multivariate Test** *(product-specific)*: an activity type that compares combinations of offers in page elements to determine which combination performs best for a specific audience.
* **Recommendations** *(product-specific)*: an activity type that automatically displays products or content that might interest customers based on their previous activity or other algorithms.
* **Edge** *(product-specific)*: a geographically distributed serving architecture that ensures optimal response times for visitors requesting content, regardless of their location. Target Edges host only activity logic, cached profiles, and offer information.
* **Edge Cluster** *(product-specific)*: contains all necessary information to respond to visitor content requests and track analytics data. Visitor requests are routed to the nearest Edge Cluster. The Edge Clusters, hosted on AWS, are Mumbai (India), Tokyo (Japan), Virginia (USA), Oregon (USA), Sydney (Australia), Dublin (Ireland), and Republic of Singapore.
* **Central Cluster** *(product-specific)*: Adobe Central Clusters house the activity and content databases, Analytics data, APIs, and marketer user interfaces. The Central Clusters, hosted on AWS, are Oregon (USA), Dublin (Ireland), and Republic of Singapore.
* **Target Recommendations service**: hosted in an Adobe data center in Oregon.
* **Default content**: content defined by the client for all locations, displayed if the visitor's browser cannot connect to Target.
* **Cloaking**: showing one set of content to users and a different set to search engine bots by specifically identifying bots and feeding them different content.
* **isRobot**: the DeviceAtlas metric that Target uses to detect known bots based on the User Agent String passed in the Request Header.

**Guardrails:**

* The mbox.js library is a legacy implementation for Target and is no longer supported after March 31, 2021.
* Target currently lacks an Edge Cluster in China, which limits visitor performance for Target customers in the region. The firewall and the absence of Edge Clusters can affect site experiences, causing slow rendering and page load times. Marketers can also experience latency when using the Target authoring UI.
* Timeout period before default location content is displayed when the visitor's browser cannot connect to Target: 15 seconds (default).
* Target is not fully compliant with Google's recommendations for redirects: a 302 redirect is a server-side redirect, while Target and most optimization providers use client-side capabilities. This impacts only a small fraction of tests.

**Terminology:**

* Canonical name: Adobe Target. Variant: Target.
* Canonical name: Adobe Experience Platform Web SDK. Variant: Experience Platform Web SDK.
* Canonical name: Adobe Experience Platform Edge Network. Variant: Experience Platform Edge Network, Edge Network.
* Canonical name: Multivariate Test. Variant: Multivariate Testing.
* Acronym: MVT (Multivariate Test)
* Acronym: AP (Automated Personalization)
* Acronym: XT (Experience Targeting)
* Acronym: A4T (Analytics for Target)
* Acronym: AAM (Adobe Audience Manager)
* Acronym: SEO (Search Engine Optimization)
* Acronym: AWS (Amazon Web Services)

**FAQ:**

* Which JavaScript libraries does Target use to integrate with websites? Target integrates with websites using the Experience Platform Web SDK or at.js.
* Which library does Adobe recommend? Adobe recommends that new Target customers implement the Experience Platform Web SDK, and recommends that all at.js users update to the latest version.
* Where should the library be referenced? Reference the Experience Platform Web SDK or at.js on every page of your site, for example in your global header. Alternatively, use tags in Adobe Experience Platform to implement Target.
* What does Target do when a visitor is identified as a known bot? Target still serves content to bot traffic and treats bots like regular users to align with SEO guidelines, but for known bot traffic Target does not create or retrieve a visitor profile, log profile attributes or execute profile scripts, look up Adobe Audience Manager (AAM) segments (if applicable), use bot traffic in modeling or serving personalized content for Recommendations, Auto-Target, Automated Personalization, or Auto-Allocate activities, log an activity visit for reporting, or log data to be sent to the Adobe Experience Cloud platform. When using Analytics for Target (A4T), Target does not send events to Analytics. When using `client_side` logging, Target does not return the `tnta payload`.
* Which value is used for bot detection in Server-Side requests? For Server-Side requests, the value passed in the Request's "Context" node is given precedence over the User Agent String.
* Do A/B and Multivariate Testing harm organic search engine rankings? Google states that A/B and Multivariate Testing do not harm organic search engine rankings if certain guidelines are followed.

**Examples:**

* A/B Test with two experiences: the starting experience is chosen randomly, and low traffic can skew visitor percentages toward one experience, but this situation balances out with more traffic.
* Canonical tag `<link rel="canonical" href="https://www.adobe.com" />`: used when Adobe tests its home page with different URLs for each variation, and placed in the `<head>` tag of each variation so that it references the original (control) URL.
* A dedicated landing page for an email campaign: an example of a page that is not accessible to search engines and was never intended to rank in organic search, for which these considerations do not apply.

**Best practices:**

* Use rel="canonical": when an A/B test requires different URLs for variations, all variations should include a rel="canonical" tag referencing the original (control) URL.
* Use 302 (temporary) redirects: when separate URLs are used for variation pages in a test, Google recommends using a 302 redirect to direct traffic to the test variations.
* Run experiments only as long as necessary: Adobe defines "as long as necessary" as the time required to reach statistical significance. Adobe recommends incorporating the hardcoded implementation of winning tests into your testing workflow and allocating the appropriate resources.
* Using Target to "publish" winning tests is not recommended as a permanent solution. If the winning test is published for 100% of users all the time, this approach can be used temporarily while hard-coding the winning test.
* Minor updates, such as button colors, do not impact organic rankings. Text changes should be hardcoded.
* Adobe recommends being aware of the keyword themes on a page and maintaining those themes. Changes to page content, especially adding or deleting relevant keywords, can result in ranking changes for the URL in organic search.
* Adobe recommends that you engage with your SEO partner as part of your testing protocol.

**Related pages:**

* For more information on the A/B Test activity type: Create an A/B Test (c-activities/t-test-ab/t-test-create-ab/test-create-ab.md)
* For more information on the Auto-Allocate activity type: Auto-Allocate (c-activities/automated-traffic-allocation/automated-traffic-allocation.md)
* For more information on the Auto-Target activity type: Auto-Target (c-activities/auto-target/auto-target-to-optimize.md)
* For more information on the Automated Personalization activity type: Automated Personalization (c-activities/t-automated-personalization/automated-personalization.md)
* For more information on the Experience Targeting activity type: Experience Targeting (c-activities/t-experience-target/experience-target.md)
* For more information on the Multivariate Test activity type: Multivariate Test (c-activities/c-multivariate-testing/multivariate-testing.md)
* For more information on the Recommendations activity type: Recommendations (c-recommendations/recommendations.md)
* To determine when your test has reached statistical significance: Sample Size Calculator (c-activities/t-test-ab/sample-size-determination.md)

**Personas:**

* **marketer:** Can choose among the activity types A/B Test, Auto-Allocate, Auto-Target, Automated Personalization, Experience Targeting, Multivariate Test and Recommendations. Can set a traffic allocation percentage for each experience of an A/B Test. Where: "Glossary".
* **developer:** Can integrate Target with a website using the Experience Platform Web SDK or at.js, referenced on every page of the site, for example in the global header, or use tags in Adobe Experience Platform. For Server-Side requests, the value passed in the Request's "Context" node is given precedence over the User Agent String for bot detection. The page states that Adobe recommends that new Target customers implement the Experience Platform Web SDK. Where: "FAQ".

**Onboarding:**

* **Level:** Intermediate
* **First minimal step:** Reference the Experience Platform Web SDK or at.js on every page of your site, for example in your global header.
* **Next:** To create an A/B Test activity: Create an A/B Test (c-activities/t-test-ab/t-test-create-ab/test-create-ab.md); To learn more about the Recommendations activity type: Recommendations (c-recommendations/recommendations.md)

+++

<!-- ai-section-version: 1 | source-hash: b00f0929 -->
