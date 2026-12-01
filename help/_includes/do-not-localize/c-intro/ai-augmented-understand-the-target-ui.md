---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** This page gives a brief overview of the Adobe Target user interface (the header options and the Activities, Audiences, Offers, Recommendations and Administration tabs) with links to more in-depth information.

**Intents:**

* Find what the options on the right side of the Target UI header do (organization, Beta Feedback, Coworker, Help, notifications, Apps switcher, profile).
* Switch to another organization when the company has multiple organizations.
* View Requests, Notifications and Announcements, and mark notifications as read or snooze them.
* Edit the notification preferences (in-app, email or Slack, priority categories, browser alerts, email frequency).
* Identify which tab of the Target UI to use for activities, audiences, offers, Recommendations or administration.

**Glossary:**

* **Organization:** the entity that enables an administrator to configure groups and users, and to control single sign-on in the Adobe Experience Cloud. It functions like a log-in company that spans all the Experience Cloud products and solutions. Most often, an organization is your company name, and a company can have many organizations.
* **Audience:** a group of similar activity entrants who see a targeted activity, that is, a group of people with the same characteristics, such as a new visitor, a returning visitor, or returning visitors from the Midwest.
* **Experience:** an offer, image, text, button, video, combination of these various elements on a page, an entire web page, or a set of pages that perhaps form a purchase funnel or some other logical sequence of pages. It can also be the response of a voice assistant, a customer service script, or a personalized flavor from a drink machine. Experiences are tested or personalized in Target activities.
* **Requests panel:** shows a request when someone sends you a request to approve an object or to grant access to an object.
* **Announcements panel:** shows proactive announcements that alert you to outage events and maintenance events.
* **Apps switcher:** lets you quickly access the Adobe Experience Cloud solutions that you have access to.
* **Recommendations activities:** automatically display products or content that might interest your customers based on previous user activity or other algorithms.

**Guardrails:**

* "New releases" and "Updates on content" are the only notification categories that apply to Target. The other categories apply to other Adobe solutions.

**Prerequisites and permissions:**

* Beta Feedback icon (conditional): if you are part of an official Target Beta program, you might see it.
* Coworker icon (conditional): if your organization has granted you the rights to use Coworker, click the Coworker icon.

**Applicability:**

* Recommendations activities: apply to Target Premium; do not apply to Target Standard without a Target Premium license.
* Recommendations feed notifications: configurable; by default received by product admins and approvers for Target Premium accounts. Recommendations is a Target Premium feature and is not available in Target Standard.

**Terminology:**

* Canonical name: Adobe Target — variants: Target
* Acronym: VEC (Visual Experience Composer)
* Target Premium and Target Standard are the two account types named on the page.

**FAQ:**

* **Which Target UI tab is the default view when I open Target?** The Activities list is the default view when you open Target.
* **What do I do if my company has multiple organizations?** Select the desired organization from the Organization drop-down list.
* **Where do I see a request to approve an object or to grant access to an object?** In the Requests panel.
* **What happens when I select the Snooze icon on a notification?** You can set a reminder to be notified again, and then select when you want to be notified: 5 minutes, 15 minutes, one hour, or tomorrow.
* **Which notification categories apply to Target?** "New releases" and "Updates on content".
* **Can I use Recommendations in Target Standard?** Recommendations activities are not available in Target Standard without a Target Premium license.

**Examples:**

* Notification formats for Target events, given on the page as samples of how notifications are formatted:
  * Activities: `Activity {target.activity.name} has been activated`, `Activity {target.activity.name} has been deactivated`
  * Profile scripts: `Profile Script {target.profileScript.name} has been activated`, `Profile Script {target.profileScript.name} has been deactivated`
  * Recommendations feeds: `Feed  {target.feed.name} has been activated`, `Feed {target.feed.name} has been deactivated`, `Feed {target.feed.name} has failed`, `Feed {target.feed.name} has failed to import from source`

**Best practices:**

* In addition to the Target UI, you should familiarize yourself with the VEC UI.

**Related pages:**

* For the Coworker icon, when your organization has granted you the rights to use Coworker: Coworker skills for Adobe Target (c-intro/coworker-skills.md)
* For in-depth information about the activity types available in Target and the Activity list's user interface: Activities (c-activities/activities.md)
* For in-depth information about the audience types in Target and the Audience list's user interface: Create audiences (c-target/c-audiences/create-audience.md)
* For in-depth information about the offer types in Target and the Offer list's user interface: Offers (c-experiences/c-manage-content/manage-content.md)
* For in-depth information about Recommendations in Target and the Recommendations user interface: Recommendations (c-recommendations/recommendations.md)
* For in-depth information about the Administration pages and their user interface: Administer Target overview (administrating-target/administrating-target.md)
* For the VEC UI: Visual Experience Composer options (c-experiences/c-visual-experience-composer/viztarget-options.md)

**Personas:**

* **marketer:** Can edit the notification preferences by selecting the Edit Preferences icon, then Notifications in the left rail. Under Target, can select how to be notified: In-app, Email or Slack. Can select the categories to be considered high priority, the notifications for which alerts display in the browser, and the frequency of notification emails: Do not send emails, Instant notifications, Daily digest or Weekly digest. Can configure Slack notifications for a workspace. The page states that "New releases" and "Updates on content" are the only notification categories that apply to Target. Where: "Configure notifications and announcements".

**Onboarding:**

* **Level:** Beginner
* **First minimal step:** Select the desired organization from the Organization drop-down list if your company has multiple organizations.
* **Next:** For in-depth information about activity types and the Activity list: Activities (c-activities/activities.md); For in-depth information about audience types and the Audience list: Create audiences (c-target/c-audiences/create-audience.md)

+++

<!-- ai-section-version: 1 | source-hash: 88d39a5f -->
