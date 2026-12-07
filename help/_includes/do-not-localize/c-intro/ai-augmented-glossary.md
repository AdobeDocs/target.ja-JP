---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** The Glossary defines, in alphabetical order, the common terms used in Target activities, reporting, and implementation.

**Intents:**

* Find the definition of a term used in Target activities, reporting, or implementation.
* Tell apart the New Visitor and Returning Visitor definitions.
* Identify the Target terms used for experiences, offers, mboxes, and audiences.
* Find the implementation libraries named on the page (at.js and mbox.js).
* Find the engagement definitions on the page (capture score, page count, time on site).

**Glossary:**

* **activity** *(product-specific)*: Enables testing page designs and targeting content to specific audiences.
* **experience** *(product-specific)*: An offer, image, text, button, video, combination of these elements on a page, an entire web page, or a set of pages that perhaps form a purchase funnel or some other logical sequence of pages. Experiences are tested or personalized in Target activities.
* **offer** *(product-specific)*: The content displayed within an mbox during activities and tests. An experience determines which offer displays when particular conditions are met.
* **mbox** *(product-specific)*: "Marketing box," the location on a web page where content is displayed and visitor behavior is recorded. Some mboxes do not display anything. One such type of mbox is a conversion mbox.
* **conversion mbox** *(product-specific)*: Logs the results of a test or activity, such as registrations, orders, or sales. Typically, a conversion mbox displays nothing and only listens.
* **audience** *(product-specific)*: A group of similar activity entrants who see a targeted activity, that is, a group of people with the same characteristics.
* **segment** *(product-specific)*: A specified set of criteria used for targeting an activity. Only visitors who meet the criteria see the content of an activity targeted to that segment. Some segments are reusable across multiple activities and others are specific to an activity.
* **entrant**: A visitor who meets the criteria to enter an activity.
* **New Visitor** *(product-specific)*: A visitor is included in the New Visitors segment if it is the first time the visitor visits the site, the first time since clearing cookies, or the first time since the visitor profile lifetime expired.
* **Returning Visitor** *(product-specific)*: A visitor is included in the Returning Visitors segment if the visitor previously visited the site, left for at least 30 minutes, and returned to the site again with the same cookies. As long as a visitor returns within the profile lifetime, the visitor is a returning visitor.
* **visit**: Sometimes called a session. A visit ends after 30 minutes of inactivity, meaning at least 30 minutes have passed between server requests to Target.
* **Experience Targeting** *(product-specific)*: Delivers content to a specific audience based on a set of marketer-defined rules and criteria. The landing page activity is replaced by Experience Targeting in Target Standard.
* **multivariate test** *(product-specific)*: Multivariate Testing (MVT) compares combinations of offers in elements on a page to determine which combination performs the best for a specific audience, and identifies which element most affects the success of the activity.
* **Visual Experience Composer** *(product-specific)*: In Target Standard, a WYSIWYG user interface for creating and testing personalized experiences and offers in the context of the site.
* **Enhanced Experience Composer** *(product-specific)*: An extension of the Visual Experience Composer that helps edit an experience for an iframe-busting site or for pages that do not yet include the Target implementation.
* **Form-Based Experience Composer** *(product-specific)*: A non-visual experience and offer creation interface that is useful when the Visual Experience Composer is not available or practical to use.
* **at.js** and **mbox.js** *(product-specific)*: Target implementation libraries. at.js is designed for both typical web implementations and single-page applications and replaces mbox.js. mbox.js is a Target JavaScript implementation library that has been deprecated.

**Terminology:**

* Canonical name: Adobe Target (also written Target) — Acronym: AT — product names used on the page: Target Standard, Target Premium.
* Acronyms used on the page: MVT (Multivariate Testing), XT (Experience Targeting), AP (Automated Personalization), SPA (single-page application), DAM (Digital Asset Manager), RIAs (Rich Internet Applications).
* Synonyms: "campaign" = "activity" (the page says "Same as activity"); "mbox parameter" = "page parameter"; "geo location parameter" = "geo targeting parameter"; "host group" = "environment" (the page says host groups are called "environments" in Target Standard and Target Premium); "visit" = "session" (the page says "Sometimes called a session"); in a multivariate test, "combination" = "experience" (the page says a combination is "also referred to as an experience").
* Do not confuse: "New Visitor" ≠ "Returning Visitor" (the page tells you to contrast one with the other).

**FAQ:**

* **What does the Glossary cover?** It defines the common terms used in Target activities, reporting, and implementation, listed alphabetically.
* **When is a visitor a New Visitor?** A visitor is included in the New Visitors segment if it is the first time the visitor visits the site, the first time since clearing cookies, or the first time since the visitor profile lifetime expired.
* **When is a visitor a Returning Visitor?** When the visitor previously visited the site, left for at least 30 minutes, and returned to the site again with the same cookies. As long as a visitor returns within the profile lifetime, the visitor is a returning visitor.
* **When does a visit end?** A visit ends after 30 minutes of inactivity, meaning at least 30 minutes have passed between server requests to Target.
* **What is the difference between at.js and mbox.js?** at.js is the implementation library that replaces mbox.js. The page states that mbox.js has been deprecated.
* **What are content and location sometimes called in MVT methodology?** The page says that in MVT methodology the content is sometimes referred to as a level, and a location is sometimes referred to as a factor.

**Related pages:**

* For how the New Visitors and Returning Visitors metrics are counted: How are the New Visitors and Returning Visitors metrics counted? (c-reports/reporting-frequently-asked-questions.md)
* For the visitor profile lifetime mentioned in the New Visitor definition: visitor profile lifetime (c-target/c-visitor-profile/visitor-profile-lifetime.md)

**Personas:**

* **marketer:** Can look up the definition of a Target term in the alphabetical list, such as activity, experience, offer, mbox, audience, segment, entrant, Experience Targeting or multivariate test. Can also tell New Visitor and Returning Visitor apart: a Returning Visitor previously visited the site, left for at least 30 minutes, and returned with the same cookies. The page states that a visit ends after 30 minutes of inactivity. Where: "FAQ".

**Onboarding:**

* **Level:** Beginner
* **First minimal step:** Find the term you need in the alphabetical list of definitions, under the heading for its first letter.

+++

<!-- ai-section-version: 1 | source-hash: 21eee3e8 -->
