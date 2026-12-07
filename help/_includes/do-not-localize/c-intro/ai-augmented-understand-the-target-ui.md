---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** The page describes how the Adobe Target user interface is organized: the header tabs, the header options, and the Requests, Notifications, and Announcements panels.

**Intents:**

* Identify the header tabs that give access to Activities, Audiences, Offers, Recommendations, and Administration.
* Identify the options on the right side of the header: Organization, Beta Feedback, Coworker, Help, Notifications, Apps switcher, and Profile.
* Find out which Target event notifications exist and who receives them by default.
* Mark a notification as read or snooze it.
* Configure how and when Target notifications are delivered.

**Glossary:**

* **Activities** *(product-specific)*: the list that is the default view when Target opens.
* **Audience** *(product-specific)*: a group of activity entrants with the same characteristics, such as a new visitor, a returning visitor, or returning visitors from the Midwest, who see a targeted activity. If a visitor is identified as part of a target audience, Target determines which experience to display, based on criteria defined during activity creation.
* **Experience** *(product-specific)*: an offer, image, text, button, video, a combination of these elements on a page, an entire web page, or a set of pages that perhaps form a purchase funnel or some other logical sequence of pages. It can also be the response of a voice assistant, a customer service script, or a personalized flavor from a drink machine. Experiences are tested or personalized in Target activities.
* **Recommendations activities** *(product-specific)*: activities that automatically display products or content that might interest customers, based on previous user activity or other algorithms.
* **Administration** *(product-specific)*: the pages used to administer Target, including configuration settings for the Visual Experience Composer (VEC), reporting, Scene7 configuration, implementation, hosts, environments, response tokens, users, and recommendations.
* **Organization**: the entity that enables an administrator to configure groups and users, and to control single sign-on in the Adobe Experience Cloud. It spans all the Experience Cloud products and solutions and is most often the company, but a company can have many organizations.
* **Requests**: the panel that provides important information about Adobe products and solutions, collaboration with fellow users, and other relevant updates. A request to approve an object or to grant access to an object displays there.
* **Notifications**: reports of the status of Adobe Experience Cloud solutions and Target events.
* **Announcements**: alerts to outage events and maintenance events.

**Prerequisites and permissions:**

* Coworker: the option is available if the organization has granted the rights.
* Beta Feedback: the icon can display for participants in an official Target Beta program.

**Applicability:**

* Recommendations activities: applies to Target Premium; they are not available in Target Standard without a Target Premium license.
* Recommendations feeds notifications: apply to Target Premium accounts; Recommendations is a Target Premium feature and is not available in Target Standard.
* Notification categories: New releases and Updates on content are the only notification categories that apply to Target; the other categories apply to other Adobe solutions.

**Terminology:**

* Canonical name: Adobe Target — Acronym: AT — variants: Target.
* Canonical name: Visual Experience Composer — Acronym: VEC.
* The page names the options on the right side of the header "Header options" and the tabs on the left side of the header "tabs".

**FAQ:**

* **Which view is the default when Target opens?** The Activities list.
* **Who receives an activity notification by default?** For Target Premium accounts, product admins, publishers, and approvers in the workspace of the activity. For Target Standard accounts, all publishers and approvers.
* **Who receives profile script notifications by default?** Product admins and approvers, for both Target Premium and Target Standard accounts.
* **How do I snooze a notification?** Hover over a notification, select the Snooze icon, then select when to be notified: 5 minutes, 15 minutes, one hour, or tomorrow.
* **How can I be notified about Target notifications?** Under Target in the notification preferences, select In-app, Email, or Slack.
* **Where can I find more information about outage and maintenance events?** On the Adobe Status page.

**Examples:**

* Activity notification sample messages: `Activity {target.activity.name} has been activated` and `Activity {target.activity.name} has been deactivated`.
* Profile script notification sample messages: `Profile Script {target.profileScript.name} has been activated` and `Profile Script {target.profileScript.name} has been deactivated`.
* Recommendations feed notification sample messages: `Feed {target.feed.name} has been activated`, `Feed {target.feed.name} has been deactivated`, `Feed {target.feed.name} has failed`, and `Feed {target.feed.name} has failed to import from source`.

**Best practices:**

* Familiarity with the VEC user interface is recommended, in addition to the Target UI.

**Related pages:**

* For the Activities tab: Activities (c-activities/activities.md)
* For creating and managing audiences: Create audiences (c-target/c-audiences/create-audience.md)
* For creating and managing experiences and offers: Offers (c-experiences/c-manage-content/manage-content.md)
* For the Recommendations tab: Recommendations (c-recommendations/recommendations.md)
* For Recommendations availability in Target Premium: Target Premium (c-intro/intro.md)
* For the Administration tab: Administer Target overview (administrating-target/administrating-target.md)
* For the VEC user interface: Visual Experience Composer options (c-experiences/c-visual-experience-composer/viztarget-options.md)
* For the Coworker option: Coworker skills for Adobe Target (c-intro/coworker-skills.md)

**Personas:**

* **marketer:** Can use the header tabs Activities, Audiences, Offers, Recommendations and Administration to reach each capability of Target. Can create and manage audiences in the Audiences list, and create and manage experiences and offers in the Offers list. Can mark a notification as read, snooze it for 5 minutes, 15 minutes, one hour or tomorrow, and choose In-app, Email or Slack delivery in the notification preferences. The page states that Recommendations activities are available as part of Target Premium and are not available in Target Standard without a Target Premium license. Where: "Intents".

**Onboarding:**

* **Level:** Beginner
* **First minimal step:** Select the Notifications icon in the header to open the panel with the Requests, Notifications and Announcements tabs.
* **Success check:** The Notifications panel opens with tabs for Requests, Notifications and Announcements, and Target opens on the Activities list by default.
* **Next:** To get more in-depth information about the Activities tab: Activities (c-activities/activities.md); To create audiences and manage existing audiences: Create audiences (c-target/c-audiences/create-audience.md)

+++

<!-- ai-section-version: 1 | source-hash: 7ca6fddd -->
