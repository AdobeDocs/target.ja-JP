---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** This page introduces the key concepts that help you understand the features and capabilities of Adobe Target: activities and tests, locations, experiences and page designs, offers, and audiences.

**Intents:**

* Identify the activity types included in Target and find the page to learn more about each one.
* Explain what a location is and what a location can do.
* Explain what an experience is and how it relates to offers and locations.
* Explain what an offer is and which types of content an offer can contain.
* Explain what an audience is and distinguish reusable audiences, custom segments, and shared audiences.

**Glossary:**

* **Activity:** determines the experiences a site visitor might encounter. It determines the conditions that control when each experience appears and the metrics that determine which one is more successful. An activity is configured to start and end when specific conditions are met, for example between specific dates, or from when the activity is approved until it is deactivated.
* **A/B Test:** compares two or more versions of your Web site content to see which version best improves your conversions during a pre-specified test period.
* **Auto-Allocate:** identifies a winner among two or more experiences and automatically reallocates more traffic to the winner to increase conversions while the test continues to run and learn.
* **Auto-Target:** uses advanced machine learning to identify multiple high performing marketer-defined experiences, and serves the most tailored experience to each visitor based on the individual customer profile and the behavior of previous visitors with similar profiles.
* **Using Analytics Data:** an activity type that you configure to use Adobe Analytics as the reporting source.
* **Multivariate Test:** compares combinations of offers in elements on a page to determine which combination performs the best for a specific audience, and identifies which element most impacts the activity's success.
* **Experience Targeting:** delivers content to a specific audience based on a set of marketer-defined rules and criteria.
* **Automated Personalization:** combines offers or messages, and uses advanced machine learning to match different variations to each visitor based on the individual customer profile.
* **Recommendations:** a recommendation determines how a product is suggested to a website user, depending on that user's activities on the site.
* **Location:** primarily a page on your website. It could also refer to a place in a mobile app, an email, or any other place where you run an optimization. You decide whether any location can display and swap content for visitors, log visitor behavior, both, or none.
* **Experience:** defines the content that displays on your page, and other page elements, such as links. It determines which offer displays in a certain location when specific targeting conditions are met. An experience consists of the offers, image assets, or other HTML elements (such as links) that appear on the page. An experience can also be a different page design.
* **Offer:** the content displayed on your webpages during campaigns or activities. An offer can contain an image, text, HTML, a link, or a button.
* **Audience:** a defined set of visitor criteria. Offers can be targeted to specific audiences, and only visitors who belong to that audience see the experience that is targeted to them. Audiences define the target for your activity and are used anywhere where targeting is available. Audiences can be saved for reuse in multiple activities, or they can be created for a specific activity.
* **Reusable audiences:** can be selected for any activity. Changing one of these audiences changes it for all activities that use it.
* **Custom segments:** specific to a campaign in Target Classic and created as a part of the campaign.
* **Shared audiences:** audiences that can be shared across Adobe Experience Cloud solutions.

**Guardrails:**

* In Target Classic, custom segments are created as a part of a campaign and cannot be reused in other campaigns.

**Prerequisites and permissions:**

* Using Analytics Data activity type: you must link your Adobe Experience Cloud account with both Analytics and Target.
* Including recommendations inside A/B Test, Auto-Allocate, Auto-Target, or Experience Targeting activities: requires that you have a Target Premium license.
* In Target Standard, a location can be any element on a page, as long as the page contains a single line of code that enables Target in the `<head>` section of each page you want to track.

**Terminology:**

* Canonical name: Experience — variant: recipe (an experience is sometimes called a recipe)
* Canonical name: Audience — variant: segment (offers can be targeted to specific audiences, or segments)
* Canonical name: Custom segments — variant: campaign-specific segments
* Canonical name: Auto-Allocate — variant: Auto Allocate
* Canonical name: Auto-Target — variant: Auto Target
* Canonical name: Using Analytics Data — Acronym: A4T
* Canonical name: Multivariate Test — Acronym: MVT (Multivariate Testing)
* Canonical name: Experience Targeting — Acronym: XT
* Canonical name: Automated Personalization — Acronym: AP
* Product names used on the page: Target Standard, Target Premium, Target Classic, Adobe Experience Cloud, Adobe Analytics

**FAQ:**

* **What is an experience?** An experience, sometimes called a recipe, defines the content that displays on your page, and other page elements, such as links.
* **What can a location be?** Primarily, a location is a page on your website. It could also refer to a place in a mobile app, an email, or any other place where you run an optimization.
* **What can an offer contain?** An offer can contain an image, text, HTML, a link, or a button.
* **Which audience types does Target describe?** Reusable audiences, custom segments, and shared audiences.
* **Can audiences be reused in multiple activities?** Audiences can be saved for reuse in multiple activities, or they can be created for a specific activity.
* **What does the Using Analytics Data activity type require?** It requires that you link your Adobe Experience Cloud account with both Analytics and Target.

**Examples:**

* Activity: an activity that tests two different landing pages, one that highlights information about women's summer shoes, and one that highlights more general summer apparel.
* Experience: when a return visitor visits your site, an offer for two-day shipping displays at the top of the page, and when a first-time visitor views the page, a 10% discount appears in the same location.
* Recommendations: showing items that are often purchased together with the "People who bought this also bought that" algorithm, or recommending similar video to the one a visitor is watching with the "People who viewed this viewed that" algorithm.
* Audience: an audience made up of visitors who use a particular browser or operating system, visitors from one geographical region, or people who access your page from a certain search engine.

**Best practices:**

* Plan carefully when designing an activity: determine when the activity starts and how long it lasts, then list your offers and assign a target audience to each one.

**Related pages:**

* To learn more about choosing the best activity type: Adobe Target Activities Guide (c-activities/target-activities-guide.md)
* To learn more about the A/B Test activity type: A/B Test (c-activities/t-test-ab/test-ab.md)
* To learn more about the Auto-Allocate activity type: Auto-Allocate (c-activities/automated-traffic-allocation/automated-traffic-allocation.md)
* To learn more about the Auto-Target activity type: Auto-Target (c-activities/auto-target/auto-target-to-optimize.md)
* To learn more about the Using Analytics Data activity type: Using Analytics Data (c-activities/t-test-ab/t-test-create-ab/create-a4t.md)
* To learn more about the Multivariate Test activity type: Multivariate Test (c-activities/c-multivariate-testing/multivariate-testing.md)
* To learn more about the Experience Targeting activity type: Experience Targeting (c-activities/t-experience-target/experience-target.md)
* To learn more about the Automated Personalization activity type: Automated Personalization (c-activities/t-automated-personalization/automated-personalization.md)
* To learn more about the Recommendations activity type: Recommendations (c-recommendations/recommendations.md)
* To include recommendations inside activities: recommendations inside A/B Test activities (c-recommendations/recommendations-as-an-offer.md)
* To learn how the visitor profile tracks information about visitors to your site: Visitor Profiles (c-target/c-visitor-profile/visitor-profile.md)
* For the Target Premium license that including recommendations in activities requires: Target Premium license (c-intro/intro.md)

**Personas:**

* **marketer:** Can work with activity types such as A/B Test, Auto-Allocate, Auto-Target, Using Analytics Data, Multivariate Test, Experience Targeting, Automated Personalization and Recommendations. Can decide whether a location displays and swaps content for visitors, logs visitor behavior, both, or none. Can select reusable audiences for any activity. Where: "Glossary".

**Onboarding:**

* **Level:** Beginner
* **First minimal step:** Determine when the activity starts and how long it lasts, then list your offers and assign a target audience to each one.
* **Next:** To help you better choose the best activity type: Adobe Target Activities Guide (c-activities/target-activities-guide.md); To learn how the visitor profile tracks information about visitors: Visitor Profiles (c-target/c-visitor-profile/visitor-profile.md)

+++

<!-- ai-section-version: 1 | source-hash: 9c9e02cd -->
