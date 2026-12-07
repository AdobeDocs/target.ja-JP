---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** This page introduces the key concepts of Adobe Target (activities, locations, experiences, offers, and audiences), which are the building blocks of every test and personalization, and gives an overview of the activity types.

**Intents:**

* Describe what an activity is and which activity types Target includes.
* Choose among the activity types listed in the overview table.
* Explain what a location is and what a location can do.
* Explain how an experience, an offer, and a location combine to determine the content displayed on a site.
* Distinguish reusable audiences, custom segments, and shared audiences.

**Glossary:**

* **Activity** *(product-specific)*: Determines the experiences a site visitor might encounter. An activity starts and ends when specific conditions are met, such as specific dates, or approval of the activity and its later deactivation.
* **Location** *(product-specific)*: Primarily a page on a website. A location can also be a place in a mobile app, an email, or any other place where an optimization runs. Each location can display and swap content for visitors, log visitor behavior, do both, or do neither.
* **Experience** *(product-specific)*: Defines the content that displays on a page and other page elements, such as links. An experience determines which offer displays in a certain location when specific targeting conditions are met. An experience can also be a different page design.
* **Offer** *(product-specific)*: The content displayed on webpages during campaigns or activities. An offer can contain an image, text, HTML, a link, or a button.
* **Audience** *(product-specific)*: A defined set of visitor criteria that defines the target for an activity and is used anywhere targeting is available. Only visitors who belong to the audience see the experience targeted to them.
* **Reusable audiences:** Audiences that can be selected for any activity.
* **Custom segments:** Audiences specific to a campaign in Target Classic, created as a part of the campaign.
* **Shared audiences:** Audiences that can be shared across Adobe Experience Cloud solutions.

**Guardrails:**

* Changing a reusable audience changes it for all activities that use it.
* Custom segments cannot be reused in other campaigns.

**Prerequisites and permissions:**

* Using Analytics Data (A4T) activity type: the Adobe Experience Cloud account must be linked with both Analytics and Target.
* Including Recommendations inside A/B Test (including Auto-Allocate and Auto-Target) and Experience Targeting activities requires a Target Premium license.

**Terminology:**

* Canonical name: Adobe Target — Acronym: AT — variants: Target.
* Activity type acronyms used on the page: A4T (Using Analytics Data), MVT (Multivariate Testing), XT (Experience Targeting), AP (Automated Personalization).
* Synonyms: "experience" = "recipe" (the page says an experience is sometimes called a recipe); "custom segments" = "campaign-specific segments" (the page says custom segments are also known as campaign-specific segments).
* Do not confuse: "Reusable audiences" ≠ "Custom segments" ≠ "Shared audiences".

**FAQ:**

* **What does an activity determine?** An activity determines the experiences a site visitor might encounter.
* **What can a location be?** Primarily a page on a website. A location can also be a place in a mobile app, an email, or any other place where an optimization runs.
* **What is the difference between an experience and an offer?** An experience defines the content that displays on a page and other page elements, and it determines which offer displays in a certain location when specific targeting conditions are met. An offer is the content displayed on webpages during campaigns or activities.
* **Which content types can an offer contain?** Image, text, HTML, link, and button.
* **Can an audience be reused in several activities?** Audiences can be saved for reuse in multiple activities, or they can be created for a specific activity. Custom segments cannot be reused in other campaigns.
* **Which activity types does Target include?** A/B Test, Auto-Allocate, Auto-Target, Using Analytics Data (A4T), Multivariate Test, Experience Targeting, Automated Personalization, and Recommendations.

**Best practices:**

* Plan carefully when designing an activity: determine when the activity starts and how long it lasts, then list the offers and assign a target audience to each one.

**Related pages:**

* To help choose the best activity type: Adobe Target Activities Guide (c-activities/target-activities-guide.md)
* To learn more about the A/B Test activity type: A/B Test (c-activities/t-test-ab/test-ab.md)
* To learn more about the Auto-Allocate activity type: Auto-Allocate (c-activities/automated-traffic-allocation/automated-traffic-allocation.md)
* To learn more about the Auto-Target activity type: Auto-Target (c-activities/auto-target/auto-target-to-optimize.md)
* To learn more about the Using Analytics Data (A4T) activity type: Using Analytics Data (c-activities/t-test-ab/t-test-create-ab/create-a4t.md)
* To learn more about the Multivariate Test activity type: Multivariate Test (c-activities/c-multivariate-testing/multivariate-testing.md)
* To learn more about the Experience Targeting activity type: Experience Targeting (c-activities/t-experience-target/experience-target.md)
* To learn more about the Automated Personalization activity type: Automated Personalization (c-activities/t-automated-personalization/automated-personalization.md)
* To learn more about the Recommendations activity type: Recommendations (c-recommendations/recommendations.md)
* To include Recommendations inside A/B Test and Experience Targeting activities: Recommendations as an offer (c-recommendations/recommendations-as-an-offer.md)
* For the Target Premium license requirement: Target Premium license (c-intro/intro.md)
* For how the visitor profile tracks information about visitors to a site: Visitor profiles (c-target/c-visitor-profile/visitor-profile.md)

**Personas:**

* **marketer:** Can choose among the activity types listed in the overview table: A/B Test, Auto-Allocate, Auto-Target, Using Analytics Data (A4T), Multivariate Test, Experience Targeting, Automated Personalization and Recommendations. Where: "Activity types".

**Onboarding:**

* **Level:** Beginner
* **First minimal step:** Determine when the activity starts and how long it lasts, then list the offers and assign a target audience to each one.
* **Next:** To help choose the best activity type: Adobe Target Activities Guide (c-activities/target-activities-guide.md); To learn how the visitor profile tracks information about visitors to a site: Visitor profiles (c-target/c-visitor-profile/visitor-profile.md)

+++

<!-- ai-section-version: 1 | source-hash: 01133655 -->
