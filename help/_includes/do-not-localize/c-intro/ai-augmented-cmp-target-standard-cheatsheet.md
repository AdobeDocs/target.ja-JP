---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** This page answers frequently asked questions about Adobe Target features (activities, audiences, experiences, offers, reports, Response Tokens, troubleshooting and APIs) and links most answers to the page that covers them.

**Intents:**

* Find which Target feature or activity type fits a goal, such as a statistically rigorous test, personalization, or multiple pages.
* Find how to set up goals, scheduling, priority and QA for an activity.
* Find how to target audiences, including activity-only, geo, custom and reporting audiences.
* Find what to try when a site does not load in the Visual Experience Composer (VEC), or when the wrong activity is shown.
* Find where to read release notes, the system status, the troubleshooting guide and the API documentation.

**Glossary:**

* Activity-Only Audience *(product-specific)*: a feature to define audiences that are local to the activity.
* Profile Scripts *(product-specific)*: a Target feature to personalize experiences based on visitor attributes across multiple visits; it requires you to write code.
* Metrics Dependency *(product-specific)*: a feature to chain goals as a funnel by adding dependencies on other success metrics, with options such as "Reached" and "Not Reached".
* Audiences for Reporting *(product-specific)*: an option on the Goals & Settings page in Step 3 of the three-part guided activity workflow to slice and dice reporting on multiple segments, with an application point (Activity Entry or a specific metric).
* Mixed content: a site that fetches both HTTP and HTTPS resources.

**Guardrails:**

* Safari is supported for the Target interface. Form-based activities can be created in Safari with all functionality, except the Visual Experience Composer (VEC) and the Enhanced Experience Composer (EEC), which are not supported in Safari.
* Mobile Viewports works only when the Enhanced Experience Composer is enabled.
* Only live activities adhere to the specified schedule. After the end date is reached, the activity goes into the Ended state.
* Priority, Custom option: a range from 0 to 999.
* Audiences for Reporting: the option to add 50 such segments. Target collects the data from the time you add these audiences.
* The traffic requirement increases with Full Factorial Multivariate (MVT) activities.

**Prerequisites and permissions:**

* To use the Custom priority option, enable the Fine-Grained Priorities feature (Administration > Visual Experience Composer).

**Terminology:**

* Canonical name: Visual Experience Composer
* Acronym: VEC (Visual Experience Composer)
* Acronym: EEC (Enhanced Experience Composer)
* Acronym: A4T (Analytics for Target)
* Acronym: MVT (Full Factorial Multivariate)
* Acronym: SPAs (Single Page Applications)

**FAQ:**

* Which browsers does Target support? Read the Supported Browsers matrix, which covers the Target Standard/Premium interface support and the end-user browser support on desktop/devices. Safari is supported for the Target interface, but the VEC and the EEC are not supported in Safari, so use Google Chrome to edit experiences in the VEC or EEC.
* Can I schedule an activity to start and end at a fixed time? Use the Scheduling feature in the Goals & Settings step of the three-part activity workflow by specifying the start and end dates, and remember to activate the activity, because only live activities adhere to the specified schedule.
* Can I set the priority order of a few activities? Use the Priority setting available on Step 3 of the Target three-part guided workflow (Goals & Settings page), with Default (Low / Medium / High) or Custom (a range from 0 to 999, which requires the Fine-Grained Priorities feature).
* How can I ensure that once a goal (Primary or Secondary) has been reached, a user never enters the activity again and instead sees a different activity going forward? Use the Advanced Settings option available with every goal, for example "Increment Count, Release User & Bar from Reentry" along with "Default/Other Activity Content".
* Can I slice and dice the reporting on multiple user segments? Use the Audiences for Reporting feature on the Goals & Settings page in Step 3 of the three-part guided activity workflow, and add the segments before running the test.
* Why is my site not loading within the Visual Experience Composer (VEC)? Try the troubleshooting information, reach out to Adobe Support if none of these approaches work, or use the form-based approach, which can unblock you.

**Troubleshooting:**

* "allow your browser to load scripts" message when loading a page in the VEC: the site has mixed content. Request that your IT team move to HTTPS completely; until then, follow the instructions in Enabling Mixed Content in Your Browser to allow your browser to load mixed content.
* Site not loading within the VEC: try the troubleshooting information, reach out to Adobe Support if none of these approaches work, use the form-based approach, read when and why the Enhanced Experience Composer can be useful, and you might have to reach out to your IT department to allowlist Adobe's proxy servers.
* Why do not I see an option to swap images? Reach out to Adobe to ensure that your account is set up for Scene7; once provisioned, you will be able to swap an image with another image.
* Why is content delivery not happening in my QA process? It is possible that your site has dynamic IDs, duplicate IDs, or dynamic classes on elements; you might have to evaluate the site preference options at the account level (or at activity level if the issue is specific to a domain or a page).
* Why am I not seeing the desired offer/experience and am instead seeing some other activity? Use the debugger and check for activity collisions.

**Examples:**

* Goal reached, user never re-enters the activity: choose "Increment Count, Release User & Bar from Reentry" along with "Default/Other Activity Content" in the Advanced Settings of a goal, so that after a goal is reached the user sees a different activity going forward.
* Activities for Single Page Applications (SPAs) or server-side integrations: use form-based activities with JSON offers.

**Best practices:**

* Use A/B Testing (Manual Targeting option) along with the Sample Size Calculator for best results when performing a statistically rigorous activity with a control experience.
* Start by knowing what you want to optimize on (Revenue, Conversion, or Engagement) before setting up goals.
* To target users based on attributes on the page in the session, the best way is to use mboxes and custom audiences.

**Related pages:**

* Updated Target UI and Visual Experience Composer (VEC): Understand the Target UI (c-intro/understand-the-target-ui.md)
* Details on new features, enhancements and bug fixes of the latest release: Target release notes (current) (r-release-notes/release-notes.md)
* Preview of upcoming releases: Target release notes (prerelease) (r-release-notes/target-release-notes.md)
* Historical updates and changes: Release notes for previous releases (r-release-notes/release-notes-for-previous-releases.md)
* Statistically rigorous activity with a control experience: A/B Testing (c-activities/t-test-ab/test-ab.md)
* Sample size for A/B testing: Sample Size Calculator (c-activities/t-test-ab/sample-size-determination.md)
* Knowing when to stop an activity: common pitfalls and how to avoid them (c-activities/t-test-ab/common-ab-testing-pitfalls.md)
* Small time-window and optimizing for a goal as you test: reports to determine the winning experience (c-activities/automated-traffic-allocation/determine-winner.md)
* Activity with a level of personalization as an integral part: Auto-Target (c-activities/auto-target/auto-target-to-optimize.md)
* Choosing the activity type that best fits your needs: Target Activities Guide (c-activities/target-activities-guide.md)
* Activity type to consider as well when choosing an activity type: Recommendations activities (c-recommendations/recommendations.md)
* Discovering which combinations of elements contribute to the success of a page: Full Factorial Multivariate (MVT) activities (c-activities/c-multivariate-testing/multivariate-testing.md)
* Activity spanning multiple pages with different page structure: Multi-page activity feature (c-experiences/c-visual-experience-composer/multipage-activity.md)
* Preventing a user from re-entering the activity after a goal is reached: Advanced Settings (c-activities/t-test-ab/t-test-create-ab/ab-goals-and-settings.md)
* Chaining goals as a funnel: add dependencies on other success metrics (c-activities/r-success-metrics/success-metrics.md)
* Editing only one step of an activity: directly entering the desired step of your choice from the Activity Overview page (c-activities/edit-activity.md)
* Previewing and QA of an activity: powerful QA Mode feature (c-activities/c-activity-qa/activity-qa.md)
* Experiences or offers for SPAs or server-side integrations, or when the VEC does not load: form-based activities (c-experiences/form-experience-composer.md)
* Experiences or offers for SPAs or server-side integrations: JSON offers (c-experiences/c-manage-content/create-json-offer.md)
* Audience specific to one activity: Activity-Only Audience feature (c-target/creating-activity-only-audience.md)
* Targeting users based on their locations: Geo audiences (c-target/c-audiences/c-target-rules/geo.md)
* Targeting users based on attributes on the page in the session: custom audiences (c-target/c-audiences/c-target-rules/custom-parameters.md)
* Experiences based on visitor attributes across multiple visits: Profile Scripts feature (c-target/c-visitor-profile/profile-parameters.md)
* Starting an activity with fewer visitors: Step 2 of the Target three-part guided workflow (Targeting page) (c-activities/t-test-ab/t-test-create-ab/ab-audience.md)
* Using Adobe Analytics with Target: Analytics for Target (A4T) (c-integrating-target-with-mac/a4t/a4t.md)
* Using Adobe Analytics with Target: Audiences (c-integrating-target-with-mac/mmp.md)
* Running an activity on multiple pages with a common page structure: Template Rules (c-experiences/c-visual-experience-composer/temtest.md)
* "allow your browser to load scripts" message: Enabling Mixed Content in Your Browser (c-experiences/c-visual-experience-composer/r-troubleshoot-composer/mixed-content.md)
* Trying the VEC before at.js is deployed, or when the site does not load in the VEC: Enhanced Experience Composer (c-experiences/c-visual-experience-composer/experience-composer-best-practices.md)
* Site not loading within the VEC: troubleshooting information (c-experiences/c-visual-experience-composer/r-troubleshoot-composer/troubleshoot-composer.md)
* Considering key devices on a responsive site: Mobile Viewports (c-experiences/c-visual-experience-composer/mobile-viewports.md)
* Swapping images: ensure that your account is set up for Scene7 (administrating-target/scene7-settings.md)
* Testing two experiences while targeting each properly: Multiple Experience Versions feature (c-activities/t-test-ab/t-test-create-ab/target-experience-to-multiple-audiences.md)
* Seeing modifications made in the VEC or delivering JavaScript: Code Editor (c-experiences/c-visual-experience-composer/c-vec-code-editor/vec-code-editor.md)
* Seeing another activity than the desired one: debugger (c-activities/c-troubleshooting-activities/content-trouble.md)
* Seeing another activity than the desired one: activity collisions (c-experiences/c-visual-experience-composer/activity-collisions.md)
* Redirecting users to a completely different page: Redirect URL feature (c-experiences/c-manage-content/offer-redirect.md)
* Content delivery not happening in QA: CSS Selectors (administrating-target/visual-experience-composer-set-up.md)
* Downloading reporting data for offline calculations: Export Reports to CSV and Download Order Details to CSV options (c-reports/c-report-settings/downloading-data-in-csv-file.md)
* Changing the control experience or the counting methodology: Settings gear on the reports page (c-reports/c-report-settings/report-settings.md)
* Passing activity information to a 3rd-party system: Response Tokens feature (administrating-target/response-tokens.md)
* Availability status of Target: Adobe System Status page (r-release-notes/system-status-updates.md)
* Links to many troubleshooting topics: Troubleshooting Target (r-troubleshooting-target/troubleshooting-target.md)

**Personas:**

* **marketer:** Can schedule an activity to start and end at a fixed time with the Scheduling feature in the Goals & Settings step of the three-part activity workflow, by specifying the start and end dates. Can set the activity priority with the Priority setting on Step 3, using Default (Low / Medium / High) or Custom (a range from 0 to 999). Can use the Audiences for Reporting feature to slice and dice the reporting on multiple user segments. The page states that only live activities adhere to the specified schedule. Custom priority requires the Fine-Grained Priorities feature. Where: "FAQ".

**Onboarding:**

* **Level:** Beginner, Intermediate
* **First minimal step:** Use the Scheduling feature in the Goals & Settings step of the three-part activity workflow by specifying the start and end dates, and remember to activate the activity.
* **Success check:** Only live activities adhere to the specified schedule, and after the end date is reached, the activity goes into the Ended state.

+++

<!-- ai-section-version: 1 | source-hash: 40dff17d -->
