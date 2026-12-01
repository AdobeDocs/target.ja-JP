---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** This page gives alphabetical definitions of the terms used in Adobe Target, such as activities, audiences, mboxes, experiences, offers, Recommendations terms and reporting metrics.

**Intents:**

* Look up the definition of a Target term.
* Find out which term is a synonym of another, or which term is deprecated.
* Understand the Recommendations terms (catalog, collection, criteria, design, entity attributes, feed).
* Understand the engagement metrics (capture score, page count, time on site).
* Understand how a New Visitor differs from a Returning Visitor.

**Glossary:**

* **activity:** Enables you to test page designs and target content to specific audiences. *(product-specific)*
* **activity collision:** Occurs when multiple activities are set up to deliver content to the same page. If an activity collision occurs, you may not see the expected content on your page. *(product-specific)*
* **entrant:** A visitor who meets the criteria to enter an activity.
* **visitor:** Any person who accesses your site. A visitor is evaluated against activity criteria to determine whether the visitor is included in an activity.
* **visit:** Ends after 30 minutes of inactivity, meaning at least 30 minutes have passed between server requests to Target.
* **experience:** An offer, image, text, button, video, combination of these various elements on a page, an entire web page, or a set of pages that perhaps form a purchase funnel or some other logical sequence of pages. You test or personalize experiences in Target activities.
* **offer:** The content displayed within an mbox during activities and tests. An experience determines which offer displays when particular conditions are met. *(product-specific)*
* **mbox:** "Marketing box," the location on your Web page where content is displayed and visitor behavior is recorded. Some mboxes do not display anything. *(product-specific)*
* **conversion mbox:** Logs your test or activity results, such as registrations, orders, or sales. Typically, a conversion mbox displays nothing but merely listens. *(product-specific)*
* **combination:** The content variations created when you test multiple content options in multiple locations in a multivariate test. A visitor to your site sees one combination, also referred to as an experience.
* **location:** A specific content area on a page, often contained by a single DOM element.
* **priority:** Used if multiple activities are assigned to the same location with the same audience. If two or more activities are assigned to the location, the activity with the highest priority displays.
* **default content:** Displays if the visitor does not meet the requirements of the test, or if default content is used as a control in the test.
* **success metrics:** The parameters used to measure the success of an activity.
* **winning experience:** The best performing experience in a test.
* **New Visitor:** A visitor is included in the New Visitors segment if one of the following conditions is met: it is the visitor's first time visiting the site; it is the visitor's first time visiting the site since clearing cookies; it is the visitor's first time visiting the site since the Visitor profile lifetime has expired.
* **Returning Visitor:** The visitor is included in the Returning Visitors segment if the user previously visited the site, left for at least 30 minutes, and returned to the site again with the same cookies.
* **recipe:** Deprecated term defining the content that displays in a location.
* **mbox.js:** A Target JavaScript implementation library that has been deprecated.

**Terminology:**

* Acronym: MVT (Multivariate Testing); canonical name: multivariate test
* Acronym: AP (Automated Personalization); canonical name: automated personalization
* Acronym: XT (Experience Targeting); canonical name: experience targeting
* Acronym: SPA (single-page application)
* Acronym: DAM (Digital Asset Manager)
* Synonyms: "campaign" = "activity"
* Synonyms: "host group" = "environment" ("environments" in Target Standard/Premium)
* Synonyms: "geo location parameter" = "geo targeting parameter"
* Synonyms: "mbox parameter" = "page parameter"
* Synonyms: "visit" = "session"
* Synonyms: in MVT methodology, "content" = "level" and "location" = "factor" (sometimes referred to as)
* Do not confuse: "New Visitor" ≠ "Returning Visitor"

**FAQ:**

* What is a campaign in Target? A campaign is the same as an activity.
* What is an activity collision? It occurs when multiple activities are set up to deliver content to the same page, and you may not see the expected content on your page.
* When does a visit end? A visit ends after 30 minutes of inactivity, meaning at least 30 minutes have passed between server requests to Target.
* When is a visitor included in the New Visitors segment? When it is the visitor's first time visiting the site, the first time since clearing cookies, or the first time since the Visitor profile lifetime has expired.
* What is the difference between a conversion mbox and an mbox? An mbox is the location on your Web page where content is displayed and visitor behavior is recorded, and a conversion mbox is a type of mbox that logs your test or activity results, such as registrations, orders, or sales.

**Related pages:**

* Visitor profile lifetime expiry in the New Visitor definition: Visitor profile lifetime (c-target/c-visitor-profile/visitor-profile-lifetime.md)
* More information on how the New Visitors and Returning Visitors metrics are counted: How are the New Visitors and Returning Visitors metrics counted? (c-reports/reporting-frequently-asked-questions.md)

**Personas:**

* **marketer:** Can look up the definitions of Target terms such as activity, priority, visit, entrant and New Visitor. Priority is used if multiple activities are assigned to the same location with the same audience. The page states that if an activity collision occurs, you may not see the expected content on your page. Where: "Glossary".

**Onboarding:**

* **Level:** Beginner
* **Next:** Learn about Visitor profile lifetime expiry in the New Visitor definition: Visitor profile lifetime (c-target/c-visitor-profile/visitor-profile-lifetime.md); See how New Visitors and Returning Visitors metrics are counted: How are the New Visitors and Returning Visitors metrics counted? (c-reports/reporting-frequently-asked-questions.md)

+++

<!-- ai-section-version: 1 | source-hash: 2a11e07a -->
