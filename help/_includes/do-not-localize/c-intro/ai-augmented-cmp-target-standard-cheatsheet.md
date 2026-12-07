---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** This FAQ answers common questions about optimizing experiments, personalizing experiences, and finding resources in Adobe Target, and each answer links to the topics that give more detail.

**Intents:**

* Find which Target feature answers a need, such as A/B Testing, Auto-Target, Full Factorial Multivariate (MVT) activities, or Recommendations activities.
* Find how to set goals, priorities, scheduling, and QA Mode for an activity.
* Find how to target visitors with Geo audiences, custom audiences, Profile Scripts, or Activity-Only Audiences.
* Find how to work around Visual Experience Composer (VEC) loading problems.
* Find how to analyze reports with Audiences for Reporting, Analytics for Target (A4T), or CSV exports.
* Find where to read release notes, system status, troubleshooting information, and the community forum.

**Glossary:**

* **Visual Experience Composer (VEC)** *(product-specific)*: the composer used to edit experiences on a page.
* **Enhanced Experience Composer (EEC)** *(product-specific)*: a composer option enabled in Administration > Visual Experience Composer, which can be overridden at the activity level.
* **Form-based activities** *(product-specific)*: activities created with the form experience composer; the page also names them as the approach for Single Page Applications (SPAs), server-side integrations, and former Target Classic users.
* **Three-part guided workflow** *(product-specific)*: the activity workflow in which Step 2 is Targeting and Step 3 is Goals & Settings.
* **Metrics Dependency** *(product-specific)*: a feature that chains goals, with options such as "Reached" and "Not Reached".
* **Audiences for Reporting** *(product-specific)*: a Goals & Settings feature that slices reports on multiple user segments, with an application point of Activity Entry or a specific metric.
* **Activity-Only Audience** *(product-specific)*: an audience defined locally to one activity, not created in the Audience Library.
* **Profile Scripts** *(product-specific)*: a feature that personalizes experiences based on visitor attributes across visits; it requires writing code.
* **Response Tokens** *(product-specific)*: the feature used to pass activity information delivered to an end user to a third-party system.
* **Fine-Grained Priorities** *(product-specific)*: the feature to enable for Custom activity priorities.

**Guardrails:**

* Up to 50 Audiences for Reporting segments can be added to an activity (hard limit).
* Custom activity priority uses a range from 0 to 999.
* Target collects the data for Audiences for Reporting only from the time they are added.
* The traffic requirement increases with MVT activities.

**Applicability:**

* Does not apply: the Visual Experience Composer and the Enhanced Experience Composer are not supported in Safari. Safari is supported for the Target interface, and form-based activities can be created in Safari with all other functionality.
* Applies: the Mobile Viewports feature works only when the Enhanced Experience Composer is enabled.

**Terminology:**

* Canonical name: Adobe Target (also written Target).
* Canonical name: Visual Experience Composer — Acronym: VEC.
* Canonical name: Enhanced Experience Composer — Acronym: EEC.
* Canonical name: Analytics for Target — Acronym: A4T.
* Canonical name: Full Factorial Multivariate — Acronym: MVT.
* Canonical name: Single Page Applications — Acronym: SPAs.
* Target Classic: the page names it only for former users, who can use the form-based approach to create activities.
* Do not confuse: "Visitors" ≠ "Visits" (the counting methodology in report settings can change from Visitors to Visits).

**FAQ:**

* Which browsers does Target support? The Supported Browsers matrix has the details; use Google Chrome to edit experiences in the VEC or EEC.
* How do I know when to stop an activity? Stopping activities prematurely can result in wrong conclusions; see the common pitfalls page and "How long should you run an A/B Test?".
* Can I schedule an activity to start and end at a fixed time? Specify the start and end dates in the Goals & Settings step; only live activities adhere to the schedule, so activate the activity.
* Can I slice and dice the reporting on multiple user segments? Use Audiences for Reporting in Step 3, and add the segments before the test runs.
* How can I make reporting audiences less restrictive? Analytics for Target (A4T) removes this restriction when Analytics is chosen as the source.
* Why do I not see an option to swap images? Contact Adobe to ensure that the account is set up for Scene7.

**Troubleshooting:**

* "allow your browser to load scripts" message in the VEC: the site has mixed content, which means it fetches both HTTP and HTTPS resources. Request that the IT team move to HTTPS completely; until then, enable mixed content in the browser.
* Site not loading within the VEC: try the troubleshooting information; if that does not work, contact Adobe Support. The form-based approach and the Enhanced Experience Composer can also help, and the IT department might have to allowlist Adobe proxy servers.
* Content delivery not happening in the QA process: the site might have dynamic IDs, duplicate IDs, or dynamic classes on elements. Evaluate the site preference options at the account level, or at the activity level if the issue is specific to a domain or a page.
* Seeing another activity instead of the desired offer or experience: use the debugger and check for activity collisions.

**Examples:**

* To ensure a user never enters an activity again after reaching a goal, choose "Increment Count, Release User & Bar from Reentry" with "Default/Other Activity Content" in the goal Advanced Settings.
* Multiple Experience Versions: test Flat discount versus Percentage discount, with different locale text or currency for people coming from different countries.
* Redirect URL feature: send users to a landing page for a new launch instead of making minor changes.

**Related pages:**

* To understand the Target UI and VEC: Understand the Target UI (c-intro/understand-the-target-ui.md)
* To learn about the latest features: Target release notes (current) (r-release-notes/release-notes.md)
* To preview upcoming features: Target release notes (prerelease) (r-release-notes/target-release-notes.md)
* To read earlier updates: Release notes for previous releases (r-release-notes/release-notes-for-previous-releases.md)
* To run a statistically rigorous test: A/B Testing (c-activities/t-test-ab/test-ab.md)
* To size a test: Sample Size Calculator (c-activities/t-test-ab/sample-size-determination.md)
* To avoid testing mistakes: common pitfalls and how to avoid them (c-activities/t-test-ab/common-ab-testing-pitfalls.md)
* To optimize while testing: reports to determine the winning experience (c-activities/automated-traffic-allocation/determine-winner.md)
* To personalize within an activity: Auto-Target (c-activities/auto-target/auto-target-to-optimize.md)
* To choose an activity type: Target Activities Guide (c-activities/target-activities-guide.md)
* To explore Recommendations: Recommendations activities (c-recommendations/recommendations.md)
* To analyze element combinations: Full Factorial Multivariate (MVT) activities (c-activities/c-multivariate-testing/multivariate-testing.md)
* To span multiple pages: Multi-page activity feature (c-experiences/c-visual-experience-composer/multipage-activity.md)
* To set goals and settings: Goals (c-activities/t-test-ab/t-test-create-ab/ab-goals-and-settings.md)
* To chain goals: add dependencies on other success metrics (c-activities/r-success-metrics/success-metrics.md)
* To edit one step: Enter the desired step directly from the Activity Overview page (c-activities/edit-activity.md)
* To QA an activity: QA Mode feature (c-activities/c-activity-qa/activity-qa.md)
* To serve SPAs or server-side integrations: form-based activities (c-experiences/form-experience-composer.md)
* To serve SPAs or server-side integrations with JSON: JSON offers (c-experiences/c-manage-content/create-json-offer.md)
* To keep an audience local to an activity: Activity-Only Audience feature (c-target/creating-activity-only-audience.md)
* To target by location: Geo audiences (c-target/c-audiences/c-target-rules/geo.md)
* To target by page attributes: custom audiences (c-target/c-audiences/c-target-rules/custom-parameters.md)
* To personalize across visits: Profile Scripts feature (c-target/c-visitor-profile/profile-parameters.md)
* To start with fewer visitors: Step 2 of the Target three-part guided workflow (Targeting page) (c-activities/t-test-ab/t-test-create-ab/ab-audience.md)
* To include similarly structured pages: Template Rules (c-experiences/c-visual-experience-composer/temtest.md)
* To fix the mixed content message: Enabling Mixed Content in Your Browser (c-experiences/c-visual-experience-composer/r-troubleshoot-composer/mixed-content.md)
* To load pages without at.js, or fix VEC loading: Enhanced Experience Composer (c-experiences/c-visual-experience-composer/experience-composer-best-practices.md)
* To fix VEC loading: troubleshooting information (c-experiences/c-visual-experience-composer/r-troubleshoot-composer/troubleshoot-composer.md)
* To preview device sizes: Mobile Viewports (c-experiences/c-visual-experience-composer/mobile-viewports.md)
* To set up image swapping: ensure that the account is set up for Scene7 (administrating-target/scene7-settings.md)
* To target different audiences with versions: Multiple Experience Versions feature (c-activities/t-test-ab/t-test-create-ab/target-experience-to-multiple-audiences.md)
* To see VEC modifications or add JavaScript: Code Editor (c-experiences/c-visual-experience-composer/c-vec-code-editor/vec-code-editor.md)
* To test a new page: Redirect URL feature (c-experiences/c-manage-content/offer-redirect.md)
* To fix content delivery problems in QA (dynamic or duplicate IDs, dynamic classes): CSS Selectors (administrating-target/visual-experience-composer-set-up.md)
* To integrate Adobe Analytics: Analytics for Target (A4T) (c-integrating-target-with-mac/a4t/a4t.md)
* To learn about the Audiences aspect of the Analytics integration: Audiences (c-integrating-target-with-mac/mmp.md)
* To download report data: Export Reports to CSV and Download Order Details to CSV options (c-reports/c-report-settings/downloading-data-in-csv-file.md)
* To change report settings: Settings gear on the reports page (c-reports/c-report-settings/report-settings.md)
* To pass activity data to third parties: Response Tokens feature (administrating-target/response-tokens.md)
* To check system availability: Adobe System Status page (r-release-notes/system-status-updates.md)
* To troubleshoot: Troubleshooting Target (r-troubleshooting-target/troubleshooting-target.md)
* To debug unexpected experiences: debugger (c-activities/c-troubleshooting-activities/content-trouble.md)
* To check for collisions between activities: activity collisions (c-experiences/c-visual-experience-composer/activity-collisions.md)

**Personas:**

* **marketer:** Can choose an activity type with the Target Activities Guide, run A/B Testing (Manual Targeting option) with the Sample Size Calculator, or use Auto-Target for personalization within an activity. Can set goals (Revenue, Conversion, Engagement), a Primary Goal, a schedule with start and end dates, and a Priority (Default with Low, Medium, High, or Custom from 0 to 999). Can target visitors with Geo audiences, custom audiences, Profile Scripts, or an Activity-Only Audience. Can add up to 50 Audiences for Reporting segments in Goals & Settings, use Analytics for Target (A4T), or export reports to CSV. The page states that Target collects Audiences for Reporting data only from the time the segments are added, so add them before the test runs. Where: "Activities".

**Onboarding:**

* **Level:** Beginner, Intermediate
* **First minimal step:** Open the Target Activities Guide to find which activity type fits your needs.
* **Next:** To run a statistically rigorous activity with a control experience: A/B Testing (c-activities/t-test-ab/test-ab.md); To define how an activity is set up to achieve its objectives: Goals (c-activities/t-test-ab/t-test-create-ab/ab-goals-and-settings.md)

+++

<!-- ai-section-version: 1 | source-hash: 013c9ebd -->
