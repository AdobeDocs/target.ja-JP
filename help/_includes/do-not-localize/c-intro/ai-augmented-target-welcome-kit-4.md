---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** Chapter 4 of the Target welcome kit gives 22 tips, grouped by data and audiences, administration and activity setup, test design and traffic, results and communication, and mobile, for getting more value from Target.

**Intents:**
* Enrich the visitor profile with data from Adobe Analytics, Adobe Audience Manager and Customer Attributes.
* Combine audiences from different Adobe Experience Cloud solutions, or use response tokens to export Target data to third-party tools.
* Choose activity setup options such as multipage activities, Experience Versions, similar-page replication and activity-only audiences.
* Design tests that reach significant results, are simple enough to launch and are placed close to the end of the conversion funnel.
* Act on test results by iterating, comparing tests and sharing findings.
* Apply mobile tips on touch-driven design, mobile search and time-of-day targeting.

**Glossary:**
* **Customer Attributes** *(product-specific)*: a feature within the People core service in Adobe Experience Cloud that brings CRM data, second-party partner data and third-party purchased data into Target.
* **Response tokens** *(product-specific)*: the way administrators get data out of Target and into third-party tools, such as a survey tool or an internal data warehouse.
* **Combine Multiple Audiences** *(product-specific)*: the option used when creating an activity to blend audiences that live in different Adobe Experience Cloud solutions.
* **Experience Versions** *(product-specific)*: the way one test can run with variations for as many audiences as needed.
* **Activity-only audience** *(product-specific)*: a one-time-use audience that is not automatically saved to the Audience Library.
* **Audience Library** *(product-specific)*: the place where audiences that are used over and over again are found.
* **Behavioral, Referrer, Temporal, Offline, Environment**: the five key variables to consider first when building audiences for targeting or testing promotions and offers.
* **Day parting**: dividing mobile campaigns into different segments throughout the day.

**Guardrails:**
* A CSV file of Customer Attributes can hold up to 200 offline variables.
* Up to twenty audiences can be selected when combining multiple audiences.
* Changing the URL after a page range is specified resets the experience, so the variations that were specified no longer appear; when the URL needs to change, redefine the experience.

**Prerequisites and permissions:**
* Response tokens: make sure that at.js version 1.1 or later is used; with a previous version, the response tokens are visible, but at.js cannot use them.
* Response tokens associated with a third party: a developer needs to set up a partnership with that third-party company before an administrator can activate the response token.

**Terminology:**
* Canonical name: Adobe Target — Acronym: AT — variants: Target, Adobe Target
* Do not confuse: "Target Premium" ≠ "Target Standard" (the page describes Target Premium as letting administrators control the level of access given to internal and external teams, and says that Target Standard can still assign three levels of access: read-only, editor and approver)
* Do not confuse: "Adobe Audience Manager audiences" ≠ "Adobe Analytics audiences" (Audience Manager audiences are available in Target automatically; Analytics audience sharing requires manual setup)

**FAQ:**
* **How many offline variables can a CSV file of Customer Attributes contain?** Up to 200 offline variables.
* **How many audiences can be combined when creating an activity?** Up to twenty audiences.
* **Which at.js version is needed to use response tokens?** Version 1.1 or later; with a previous version, the response tokens are visible, but at.js cannot use them.
* **What happens if the URL changes after a page range is specified in a multipage activity?** The experience is reset, so the variations that were specified no longer appear; redefine the experience.
* **What access levels exist in Target Standard?** Three levels of access, with read-only, editor and approver roles.

**Examples:**
* Customer Attributes: purchase data from a point-of-sale system can be associated with a visitor profile, using a CSV file uploaded through a file upload or hosted with FTP and updated on a schedule.
* Response tokens: survey results (an experience scored "9" and another scored "4") combined with Target data showing who saw experience A and who saw experience B.
* Experience Versions: a banner ad offering free shipping with imagery and currency variations for customers in the U.S., U.K. and the U.A.E., in one test.
* Activity-only audience: customers affected by an unexpected weather event.

**Best practices:**
* Recommendation: it is better to start small than not to perform the test at all.
* Recommendation: if an organization has not yet fully embraced testing, it is best to first conduct simpler, smaller scope tests so that changes from test results can be made incrementally.
* Recommendation: it is a good idea to prepare a template to use each time for sharing findings and key learnings.

**Related pages:**
* For step-by-step instructions on combining audiences: Combining multiple audiences (c-target/combining-multiple-audiences.md)
* For step-by-step instructions on exporting data with response tokens: Response tokens (administrating-target/response-tokens.md)
* For more information on user access in Target Premium: Enterprise user permissions (administrating-target/c-user-management/property-channel/property-channel.md)
* For the three levels of access in Target Standard: three levels of access (administrating-target/c-user-management/c-user-management/user-management.md)
* For step-by-step instructions on testing an offer across each page of a journey: Multipage activity (c-experiences/c-visual-experience-composer/multipage-activity.md)
* For step-by-step instructions on running one test for several audiences: Multiple experience audiences in an A/B Test (c-activities/t-test-ab/t-test-create-ab/target-experience-to-multiple-audiences.md)
* For step-by-step instructions on applying a variation to similar pages: Include the same experience on similar pages (c-experiences/c-visual-experience-composer/temtest.md)
* For step-by-step instructions on one-time audiences: Create an activity-only audience (c-target/creating-activity-only-audience.md)
* For step-by-step instructions on QA of activities: Activity QA (c-activities/c-activity-qa/activity-qa.md)
* To determine the sample size needed for a successful test: Sample Size Calculator (c-activities/t-test-ab/sample-size-determination.md)
* Before moving on: Chapter 5: Inspiration for testing and personalization activities (c-intro/target-welcome-kit-5.md)

**Personas:**

* **marketer:** Can combine up to twenty audiences by selecting the drop-down menu next to All Visitors when creating an activity, selecting the check boxes, selecting Combine Multiple Audiences and selecting Save. Where: "Data and audiences".
* **admin:** Can use response tokens to export Target data to third-party tools by selecting Administration and toggling the switch next to the desired response token to the on position. The page says to make sure that at.js version 1.1 or later is used. The page also states that a developer needs to set up a partnership with the third-party company before an administrator can activate a response token associated with it. Where: "Data and audiences".

**Onboarding:**

* **Level:** Beginner, Intermediate
* **First minimal step:** Create a CSV file with up to 200 offline variables and upload it directly into Adobe Experience Cloud through a file upload, or use FTP to host the file and schedule regular updates.
* **Success check:** Once the Customer Attributes are in Adobe Experience Cloud, they can be mapped to Experience Cloud solutions like Adobe Analytics and Target, where they are available for analysis, testing, and personalization.
* **Next:** Before moving on: Chapter 5: Inspiration for testing and personalization activities (c-intro/target-welcome-kit-5.md)

+++

<!-- ai-section-version: 1 | source-hash: 6f51dcea -->
