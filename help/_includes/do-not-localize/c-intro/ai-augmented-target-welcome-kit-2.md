---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** This chapter gives a high-level overview of Adobe Target: its capabilities and activity types, channels, implementation options, activity elements, activity-creation tools, governance features, and integrations.

**Intents:**

* Identify the testing and personalization capabilities Target offers and the activity type that matches each one.
* Identify the channels on which Target can test and personalize digital experiences.
* Distinguish the client-side, server-side, and hybrid implementation options.
* Identify the elements of an activity: experiences, offers, audiences, success metrics, and reports.
* Choose among the three activity-creation tools: the Visual Experience Composer, the Form-based Experience Composer, and the Single Page Application (SPA) Visual Experience Composer.
* Identify the governance features and the integrations available with Target.

**Glossary:**

* **Activity** *(product-specific)*: Created in Target when using its testing and personalization capabilities. Each activity has key elements: experiences or offers, audiences, success metrics, and reports.
* **Testing activity** *(product-specific)*: An activity in which one variation of a digital experience is compared against one or more other variations to discover the one that causes the most visitors to take a desired action.
* **Personalization activity** *(product-specific)*: An activity that delivers a digital experience tailored to a specific group of visitors or to each individual visitor.
* **A/B Testing** *(product-specific)*: Compares two or more variations of experiences or offers to see which variation most improves key business measures during a pre-specified test period.
* **Multivariate Testing (MVT)** *(product-specific)*: Compares all possible combinations of variations of elements on a page or digital experience, and determines which combination performs best for a specific audience and which elements most affect the results.
* **Auto-Allocate** *(product-specific)*: Identifies the best-performing experience among two or more experiences and automatically reallocates more traffic to the winner while the test continues to run and learn.
* **Auto-Target** *(product-specific)*: Uses Adobe AI in Target to determine and deliver the best of several experiences to each visitor, based on the individual customer profile and the behavior of previous visitors with similar profiles.
* **Automated Personalization** *(product-specific)*: Uses advanced machine learning algorithms and automation powered by Adobe AI to review different combinations of images, copy, and other elements in an offer and deliver the best combination to each visitor.
* **Experience Targeting (XT)** *(product-specific)*: Delivers content to a specific audience, based on a set of user-defined rules and criteria.
* **Recommendations** *(product-specific)*: Uses Adobe AI to automatically suggest products or content that might interest customers, based on their previous activity and that of other customers.
* **Client-side implementation**: Target delivers the experiences associated with an activity directly to the client browser, and the browser decides which experience to display.
* **Server-side implementation**: A client device requests an experience through the server, the server sends the request to Target, Target sends the response back to the server, and the server decides which experience to deliver to the client device.
* **Hybrid implementation**: The approach that works best for a given use case is chosen.
* **Experiences**: An offer, image, text, button, video, combination of these elements on a page, an entire web page, or a set of pages. Experiences are tested or personalized in Target activities.
* **Offers**: A block of content that might contain images, text, HTML, links, video, a call to action button, a voice assistant response, or any other type of content.
* **Audiences**: A group of people with the same characteristics, such as a new visitor, a returning visitor, or returning visitors from the Midwest.
* **Success metrics**: Key business measures that determine the success of a given experience or offer in a Target activity.
* **Reports**: Information about the progress and results of activities that supports decisions based on data.
* **Visual Experience Composer (VEC)** *(product-specific)*: A WYSIWYG user interface for creating and testing personalized experiences and offers in the context of the site.
* **Form-based Experience Composer** *(product-specific)*: A non-visual experience and offer creation interface.
* **Single Page Application (SPA) Visual Experience Composer** *(product-specific)*: The VEC for SPAs, which enables marketers to create tests and personalize content on SPAs without continuous development dependencies.
* **Adobe Admin Console for Enterprise** *(product-specific)*: Adds users to Adobe Target and assigns permissions from the Adobe Admin Console.
* **Enterprise Permissions** *(product-specific)*: A means of formally administering enterprise-wide user access to Target, with permissions assigned based on roles and workspaces created for teams.

**Prerequisites and permissions:**

* Mobile App channel: using Target on a mobile app requires the Adobe Mobile Services SDK.

**Applicability:**

* Applies to both Adobe Target Premium and Adobe Target Standard: the items described in the chapter, unless they are noted as Adobe Target Premium features.
* Noted as Premium on the page: Auto-Target, Automated Personalization, Recommendations, Enterprise Permissions, and Target APIs.

**Terminology:**

* Canonical name: Adobe Target — Acronym: AT — variants: Target.
* Canonical name: Visual Experience Composer — Acronym: VEC.
* Canonical name: Experience Targeting — Acronym: XT.
* Canonical name: Multivariate Testing — Acronym: MVT (the page also writes "Multivariate testing").
* Canonical name: Single Page Application — Acronym: SPA.
* Canonical name: Adobe Audience Manager — Acronym: AAM.
* Canonical name: Adobe Experience Manager — Acronym: AEM.
* Synonyms: "testing" = "optimization"; "personalization" = "targeting". The page says these terms are sometimes used interchangeably.
* Do not confuse: "testing activity" ≠ "personalization activity" (the first compares variations of an experience, the second delivers an experience tailored to a group of visitors or to each visitor).
* Do not confuse: "client-side" implementation ≠ "server-side" implementation (in client-side, the browser decides which experience to display; in server-side, the server decides which experience to deliver).

**FAQ:**

* **Which testing capabilities does Target offer?** A/B testing, Multivariate testing (MVT), and Auto-Allocate.
* **Which personalization capabilities does Target offer?** Experience Targeting, Auto-Target, Automated Personalization, and Recommendations.
* **Which implementations can be used?** Client-side, server-side, or a combination of the two.
* **On which channels can Target test and personalize?** Website, Mobile Web, Mobile App, and IoT/Everywhere.
* **Which roles can be assigned with Enterprise Permissions?** Observer, Editor, Publisher, or Approver.
* **In how many steps do the activity-creation tools guide the setup?** Three: defining the experiences, selecting or defining the audiences, and selecting the primary and secondary success metrics.

**Examples:**

* Hybrid implementation: a client-side implementation can A/B test an offer in a hero banner on the home page, while a server-side implementation determines the internal search results to display on a client browser, the experience to display on a smart car dashboard, or the voice response to deliver from a voice assistant.

**Best practices:**

* Good strategy: the objective and hypothesis are defined and aligned. For example, to increase loan application submissions, the hypothesis is that reducing the number of fields in the application form will do that.
* Disciplined methodology: testing starts in the right places; locations need enough traffic and must impact the metrics that matter to the business.
* Proper setup: the activity is set up to achieve the objective.
* Thorough analysis: the page says to run the activity until it achieves between 95% and 99% statistical confidence, and to document why the winning experience won and apply the learning elsewhere.
* Iterative testing: each activity builds on the learnings of previous activities.

**Related pages:**

* For the availability of the items of this chapter in Premium and Standard: Introduction to Target (c-intro/intro.md)
* For a more in-depth understanding of when and how to use each capability: Target activity types (c-activities/target-activities-guide.md)
* For the next chapter, before moving on: Chapter 3: Develop your testing and personalization ideas (c-intro/target-welcome-kit-3.md)
* For using Target with Adobe Analytics: Adobe Analytics (c-integrating-target-with-mac/a4t/a4t.md)
* For using Target with Experience Cloud Audiences: Experience Cloud Audiences (c-integrating-target-with-mac/mmp.md)
* For using Target with Adobe Campaign: Adobe Campaign (c-integrating-target-with-mac/campaign-and-target.md)
* For using Target with Adobe Audience Manager: Adobe Audience Manager (c-integrating-target-with-mac/audience-manager-target-integration.md)
* For using Target with Adobe Experience Manager: Adobe Experience Manager (c-integrating-target-with-mac/aem/aem-experience-and-content-fragments.md)

**Personas:**

* **marketer:** Can choose among testing activities (A/B Testing, Multivariate Testing (MVT), Auto-Allocate) and personalization activities (Experience Targeting, Auto-Target, Automated Personalization, Recommendations) in Target. Can create activities with the Visual Experience Composer (VEC), the Form-based Experience Composer or the Single Page Application (SPA) Visual Experience Composer. These tools guide the setup in three steps: define the experiences, select or define the audiences, and select the primary and secondary success metrics. The page states that Auto-Target, Automated Personalization, Recommendations, Enterprise Permissions and Target APIs are noted as Premium features, and that the activity should run until it achieves between 95% and 99% statistical confidence. Where: "Activity-creation tools".

**Onboarding:**

* **Level:** Beginner
* **First minimal step:** Set up an activity in three steps: define the experiences, select or define the audiences, and select the primary and secondary success metrics.
* **Next:** For the next chapter, before moving on: Chapter 3: Develop your testing and personalization ideas (c-intro/target-welcome-kit-3.md); For a more in-depth understanding of when and how to use each capability: Target activity types (c-activities/target-activities-guide.md)

+++

<!-- ai-section-version: 1 | source-hash: 7319ac8d -->
