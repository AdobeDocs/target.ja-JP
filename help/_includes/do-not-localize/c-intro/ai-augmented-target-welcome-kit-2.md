---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** This chapter gives a high-level overview of Adobe Target: its testing and personalization capabilities and activity types, channels, implementation options, activity elements, activity-creation tools, governance features, and integrations.

**Intents:**

* Identify the testing and personalization capabilities and the activity types that Target offers.
* Identify the channels on which you can use Target.
* Choose between a client-side, a server-side, or a hybrid implementation.
* Identify the key elements of an activity: experiences or offers, audiences, success metrics, and reports.
* Choose a tool to create experiences and offers: Visual Experience Composer, Form-based Experience Composer, or Single Page Application (SPA) Visual Experience Composer.
* Identify the governance features and the integrations available with Target.

**Glossary:**

* **Activity** *(product-specific)*: What you create in Target with its testing and personalization capabilities. You can create a personalization activity, an optimization activity, or an activity that optimizes your personalization approach.
* **Testing activity** *(product-specific)*: An activity in which you compare one variation of a digital experience against one or more other variations to discover the one that causes the most visitors to take a desired action. Target offers A/B testing, Multivariate testing (MVT), and Auto-Allocate.
* **Personalization activity** *(product-specific)*: An activity in which you deliver a digital experience that is tailored to a specific group of visitors or to each individual visitor. Target offers Experience Targeting, Auto-Target, Automated Personalization, and Recommendations.
* **A/B Testing** *(product-specific)*: Compares two or more variations of your experiences or offers to see which variation most improves key business measures during a pre-specified test period.
* **Auto-Allocate** *(product-specific)*: Identifies the best-performing experience among two or more experiences and automatically re-allocates more traffic to the winner while the test continues to run and learn.
* **Auto-Target** *(product-specific)*: Determines and delivers the best experience of several to each visitor, based on the individual customer profile and the behavior of previous visitors with similar profiles.
* **Automated Personalization** *(product-specific)*: Reviews different combinations of images, copy, and other elements in an offer and delivers the best combination to each visitor, based on which best achieves business goals.
* **Experience Targeting** *(product-specific)*: Delivers content to a specific audience based on a set of user-defined rules and criteria.
* **Multivariate Testing** *(product-specific)*: Compares all possible combinations of variations of elements on a page or digital experience, and determines which combination performs the best for a specific audience and which elements most impact the results.
* **Recommendations** *(product-specific)*: Uses Adobe AI to automatically suggest products or content that might interest customers based on their previous activity and that of other customers.
* **Client-side** *(product-specific)*: An implementation in which Target delivers the experiences associated with an activity directly to the client browser, and the browser decides which experience to display and displays it.
* **Server-side** *(product-specific)*: An implementation in which a client device makes a request for an experience through your server, your server sends that request to Target, Target sends back the response to your server, and your server makes the decision on what experience to deliver to the client device.
* **Hybrid implementation** *(product-specific)*: An implementation in which you choose the implementation approach that works best for a given use case.
* **Experiences** *(product-specific)*: An offer, image, text, button, video, combination of these elements on a page, an entire web page, or a set of pages that perhaps form a purchase funnel or some other logical sequence of pages. You test or personalize experiences in Target activities.
* **Offers** *(product-specific)*: A block of content that might contain images, text, HTML, links, video, a call to action button, a voice assistant response, or any other type of content.
* **Audiences** *(product-specific)*: A group of people with the same characteristics, such as a new visitor, a returning visitor, or returning visitors from the Midwest.
* **Success metrics** *(product-specific)*: Key business measures that enable you to determine the success of a given experience or offer in a Target activity.
* **Reports** *(product-specific)*: Information about the progress and results of your activities.
* **Visual Experience Composer (VEC)** *(product-specific)*: A WYSIWYG user interface for creating and testing personalized experiences and offers in the site context, by dragging and dropping, swapping, and modifying the layout and content of a web page (or offer) or mobile web page.
* **Form-based Experience Composer** *(product-specific)*: A non-visual experience and offer creation interface, useful for creating experiences for A/B tests, Experience Targeting, Automated Personalization, and Recommendations activities when the Visual Experience Composer is not available or practical for use.
* **Single Page Application (SPA) Visual Experience Composer** *(product-specific)*: The VEC for SPAs, which lets marketers create A/B Test and Experience Targeting (XT) activities on popular frameworks, such as React and Angular, without continuous development dependencies.
* **Adobe Admin Console for Enterprise** *(product-specific)*: The tool from which you add users to Adobe Target and assign permissions.
* **Enterprise Permissions** *(product-specific)*: A means of formally administering enterprise-wide user access to Target: add users, assign permissions based on their roles, and create workspaces for teams. The roles are Observer, Editor, Publisher, and Approver.

**Prerequisites and permissions:**

* Mobile App channel: to use Target on your mobile app, you must use the Adobe Mobile Services SDK.

**Applicability:**

* Applies to both Adobe Target Premium and Adobe Target Standard: the items described in this chapter, unless they are noted as Adobe Target Premium features.
* Adobe Target Premium only (noted as Premium): Auto-Target, Automated Personalization, Recommendations, Enterprise Permissions, and Target APIs.
* Website and Mobile Web channels: all the activity types listed on the page (A/B Testing, Multivariate Testing, Experience Targeting, Auto-Allocate, Auto-Target, Automated Personalization, and Recommendations).
* IoT/Everywhere channel: the same testing and personalization capabilities apply through a server-side implementation, in emails and on touch points that lack a browser or do not use JavaScript code.

**Terminology:**

* Canonical name: Adobe Target — variant: Target
* Synonyms: "testing" = "optimization"; "personalization" = "targeting" (the page says each pair is used interchangeably)
* Acronym: MVT (Multivariate testing)
* Acronym: XT (Experience Targeting)
* Acronym: VEC (Visual Experience Composer)
* Acronym: SPA (Single Page Application)
* Acronym: AAM (Adobe Audience Manager)
* Acronym: AEM (Adobe Experience Manager)
* Acronym: HIPPO (Highest Paid Person's Opinion)

**FAQ:**

* **What are the two broad types of capabilities that Target offers?** Testing and personalization.
* **Which testing capabilities and which personalization capabilities does Target offer?** The testing capabilities are A/B testing, Multivariate testing (MVT), and Auto-Allocate. The personalization capabilities are Experience Targeting, Auto-Target, Automated Personalization, and Recommendations.
* **In what ways can you implement Target?** Client-side, server-side, or a combination of the two (hybrid implementation).
* **Which activity types are noted as Premium?** Auto-Target, Automated Personalization, and Recommendations.
* **Which tools does Target provide to set up testing and personalization activities?** The Visual Experience Composer (VEC), the Form-based Experience Composer, and the Single Page Application (SPA) Visual Experience Composer.
* **What must you use to run Target on a mobile app?** You must use the Adobe Mobile Services SDK.

**Examples:**

* Hybrid implementation: you might use a client-side implementation to A/B test an offer in a hero banner on the home page, and also use a server-side implementation to determine the internal search results to display on a client browser, the experience to display on a smart car dashboard, or the voice response to deliver from a voice assistant.

**Best practices:**

* Optimization: have a good strategy (an objective and a hypothesis that are aligned), a disciplined methodology (start testing in the right places, with enough traffic and an impact on the metrics that matter to the business), a proper setup (the activity is set up to achieve the objective), a thorough analysis, and iterative testing (build on the learnings of previous activities).
* Thorough analysis: run your activity until it achieves between 95% and 99% statistical confidence, document why you think the winning experience won, and apply the learning elsewhere.
* Iterative testing: if you find a winning tactic, try to improve on it or make changes that work with it to further improve your success metric.
* Opinions (such as the Highest Paid Person's Opinion, attitudes, and biases) and assumptions (such as herd mentality) can negatively affect your results. The page recommends an optimization mindset instead: for example, "I am excited to see which experience wins. Do we have enough options to test?" and "We test everything."

**Related pages:**

* For more information on Target: Introduction to Target (c-intro/intro.md)
* For a more in-depth understanding of when and how to use each capability: Target activity types (c-activities/target-activities-guide.md)
* To use Target together with Adobe Analytics: Adobe Analytics (c-integrating-target-with-mac/a4t/a4t.md)
* To use Target together with Experience Cloud Audiences: Experience Cloud Audiences (c-integrating-target-with-mac/mmp.md)
* To use Target together with Adobe Campaign: Adobe Campaign (c-integrating-target-with-mac/campaign-and-target.md)
* To use Target together with Adobe Audience Manager: Adobe Audience Manager (c-integrating-target-with-mac/audience-manager-target-integration.md)
* To use Target together with Adobe Experience Manager: Adobe Experience Manager (c-experiences/c-manage-content/aem-experience-fragments.md)

**Personas:**

* **marketer:** Can choose between the testing capabilities A/B testing, Multivariate testing (MVT), and Auto-Allocate, and the personalization capabilities Experience Targeting, Auto-Target, Automated Personalization, and Recommendations. Can set up testing and personalization activities with the Visual Experience Composer (VEC), the Form-based Experience Composer, or the Single Page Application (SPA) Visual Experience Composer. The page states that Auto-Target, Automated Personalization, and Recommendations are noted as Premium, and that you must use the Adobe Mobile Services SDK to run Target on a mobile app. Where: "FAQ".

**Onboarding:**

* **Level:** Beginner
* **First minimal step:** See Target activity types for a more in-depth understanding of when and how to use each capability.

+++

<!-- ai-section-version: 1 | source-hash: 0480dadb -->
