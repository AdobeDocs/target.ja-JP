---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** The page explains how Adobe Target is implemented with the Experience Platform Web SDK or at.js, how each activity type chooses content, and how the Target Edge Network, SEO-friendly testing guidelines, and bot detection affect the experience.

**Intents:**

* Choose between the Experience Platform Web SDK and at.js to integrate Target with a website.
* Identify how content is chosen by each activity type.
* Describe how an A/B test delivers content and how traffic is distributed between experiences.
* Locate the Target Edge Clusters and Central Clusters and understand where data is collected, processed, and stored.
* Follow the SEO guidelines for testing with Target.
* Identify what Target does and does not do for known bot traffic.

**Glossary:**

* **Experience Platform Web SDK** *(product-specific)*: A client-side JavaScript library that allows Adobe Experience Cloud customers to interact with various services through the Experience Platform Edge Network.
* **at.js** *(product-specific)*: An implementation library for Target that improves page-load times for web implementations and offers better options for single-page applications.
* **mbox.js** *(product-specific)*: A legacy implementation library for Target.
* **Activity types** *(product-specific)*: A/B Test, Auto-Allocate, Auto-Target, Automated Personalization, Experience Targeting, Multivariate Test, and Recommendations. The content displayed depends on the type of activity.
* **Edge:** A geographically distributed serving architecture that ensures optimal response times for visitors requesting content, regardless of their location.
* **Target Edges:** Host only activity logic, cached profiles, and offer information. All 1:1 modeling is also stored on each edge.
* **Central Clusters** *(product-specific)*: Adobe Central Clusters, which house the activity and content databases, Analytics data, APIs, and marketer user interfaces. Central Cluster locations house both data collection and data processing centers.
* **Edge Cluster** *(product-specific)*: Contains all the information necessary to respond to visitor content requests and track analytics data.
* **Default content:** Content, defined by the client, that is displayed if the browser of the visitor cannot connect to Target.
* **Known bot traffic:** Bots that Target detects with the DeviceAtlas metric "isRobot", based on the User Agent String passed in the Request Header.

**Guardrails:**

* The mbox.js library is no longer supported after March 31, 2021.
* Target currently lacks an Edge Cluster in China, which limits visitor performance for Target customers in the region. The firewall and the absence of Edge Clusters can affect site experiences, causing slow rendering and page load times. Marketers can also experience latency when using the Target authoring UI.

**Terminology:**

* Canonical name: Experience Platform Web SDK — variant: Adobe Experience Platform Web SDK.

**FAQ:**

* **Which library does Adobe recommend for new Target customers?** Adobe recommends that new Target customers implement the Experience Platform Web SDK.
* **What does Adobe recommend for at.js users?** Adobe recommends that all at.js users update to the latest version.
* **Where are the Target clusters located?** Oregon, USA; Dublin, Ireland; and the Republic of Singapore have both a Central Cluster and an Edge Cluster. Mumbai, India; Tokyo, Japan; Virginia, USA; and Sydney, Australia have an Edge Cluster only. The clusters are hosted on Amazon Web Services (AWS).
* **Where is customer site activity data processed?** Customer site activity data is collected by the nearest of seven Edge Clusters. This data is then directed to a pre-determined Central Cluster destination (Oregon, Dublin, or Singapore) for processing. Visitor profile data is stored on the Edge Cluster closest to the site visitor.
* **Where is the Target Recommendations service hosted?** In an Adobe data center in Oregon.
* **Are bots served content?** Yes. Traffic identified as bot-generated is still served content, and bots are treated like regular users to ensure that Target aligns with SEO guidelines.

**Related pages:**

* More information on the A/B Test activity: Create an A/B Test (c-activities/t-test-ab/t-test-create-ab/test-create-ab.md)
* More information on the Auto-Allocate activity: Auto-Allocate (c-activities/automated-traffic-allocation/automated-traffic-allocation.md)
* More information on the Auto-Target activity: Auto-Target (c-activities/auto-target/auto-target-to-optimize.md)
* More information on the Automated Personalization activity: Automated Personalization (c-activities/t-automated-personalization/automated-personalization.md)
* More information on the Experience Targeting activity: Experience Targeting (c-activities/t-experience-target/experience-target.md)
* More information on the Multivariate Test activity: Multivariate Test (c-activities/c-multivariate-testing/multivariate-testing.md)
* More information on the Recommendations activity: Recommendations (c-recommendations/recommendations.md)
* To determine when a test has reached statistical significance: Sample Size Calculator (c-activities/t-test-ab/sample-size-determination.md)

**Personas:**

* **marketer:** Can use the activity types A/B Test, Auto-Allocate, Auto-Target, Automated Personalization, Experience Targeting, Multivariate Test, and Recommendations to deliver content. In an A/B Test, content is randomly chosen according to the traffic allocation percentage set for each experience. The page states that Target currently lacks an Edge Cluster in China, and marketers can experience latency when using the Target authoring UI. Where: "Activity types".
* **developer:** Can implement Target with the Experience Platform Web SDK or at.js, referenced on every page of the site, or use tags in Adobe Experience Platform. The page states that the mbox.js library is no longer supported after March 31, 2021. Where: "Guardrails".

**Onboarding:**

* **Level:** Intermediate
* **First minimal step:** Reference the Experience Platform Web SDK or at.js on every page of the site, for example in the global header.
* **Success check:** The page calls the targeting system, and content is displayed based on the activity rules.
* **Next:** More information on the A/B Test activity: Create an A/B Test (c-activities/t-test-ab/t-test-create-ab/test-create-ab.md); More information on the Auto-Target activity: Auto-Target (c-activities/auto-target/auto-target-to-optimize.md)

+++

<!-- ai-section-version: 1 | source-hash: 3ef6ef81 -->
