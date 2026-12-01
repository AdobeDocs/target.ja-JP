---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** Chapter 4: Tips for using Target gives 22 tips, plus ideas to keep in mind, for getting more value from Adobe Target in testing and personalization efforts.

**Intents:**

* Deepen personalization by augmenting the visitor profile with additional data and by blending Target audiences with other Adobe Experience Cloud audiences.
* Export data from Target to third-party tools with response tokens.
* Give users the level of access they need to do their job.
* Design, QA, launch and iterate on tests, and communicate their results.
* Run activities across a customer journey, on similar pages and for several audiences.
* Create mobile activities and optimize mobile search.

**Glossary:**

* Customer Attributes *(product-specific)*: a feature within the People core service in Adobe Experience Cloud, used to bring CRM data, second-party partner data, and third-party purchased data into Target.
* Response tokens *(product-specific)*: with response tokens, administrators can get data out of Target and into third-party tools.
* Experience Versions *(product-specific)*: with Experience Versions, you can run one test with variations for as many audiences as you like.

**Guardrails:**

* A CSV file of Customer Attributes holds up to 200 offline variables.
* When creating an activity, you can check the boxes of up to twenty audiences and click "Combine Multiple Audiences".
* Changing the URL after you have specified a page range in a multipage activity resets the experience, so the variations you specified no longer appear. If you need to change the URL, remember to re-define the experience.

**Prerequisites and permissions:**

* Response tokens: make sure you are using at.js version 1.1 or later. With a previous version, you see the response tokens, but at.js is not able to use them.
* Response tokens associated with a third party: a developer needs to set up a partnership with that third-party company before an administrator can activate the response token.
* Adobe Analytics audiences in Target: audience sharing requires a bit of manual set up. Check the box labeled "Make this an Experience Cloud audience" during the audience building process in Analytics, then click "Import Experience Cloud audiences" from Target.

**Terminology:**

* Canonical name: Target — variants: Adobe Target
* Acronym: AT (Adobe Target)
* Acronym: SEO (search engine optimization)
* Acronym: CTAs (Call to Actions)

**FAQ:**

* How can I bring CRM data, second-party partner data, and third-party purchased data into Target? You can use Customer Attributes, a feature within the People core service in Adobe Experience Cloud.
* How can I associate purchase data from my point-of-sale system with a visitor profile? Create a CSV file with up to 200 offline variables, and either upload it directly into Adobe Experience Cloud via a file upload, or use FTP to host and schedule your file to be updated regularly. Then map the Customer Attributes to Experience Cloud solutions such as Adobe Analytics and Target.
* Are Adobe Audience Manager audiences available in Target? Adobe Audience Manager audiences are available in Target automatically.
* How do I turn on a response token? Click "Administration", then toggle the switch next to the desired Response Token to the on position, and create an activity.
* What does Target Premium allow regarding access? Target Premium allows administrators to control the level of access given to different internal and external teams.
* Can I assign levels of access in Target Standard? You can assign three levels of access for your users with read-only, editor, and approver roles.

**Examples:**

* Customer Attributes: associating purchase data from a point-of-sale system with a visitor profile, as an example of adding your own data to personalize more deeply.
* Response tokens: when a survey shows a sample of a population scored an experience a "9" and another scored an experience a "4", the exported data shows who saw experience A and who saw experience B.
* Experience Versions: a banner ad offering free shipping, with imagery and currency variations for customers in the U.S., U.K., and the U.A.E., without running tests for three different audiences.
* Tip 16: a financial services customer used partial factorial multivariate testing of its landing pages for a credit card promotional campaign, to balance messaging about credit card benefits with sporting incentives and target distinct audiences from its customer base.
* Tip 18: an Adobe healthcare services customer showed the value of testing when a hero banner that the team had considered a slam dunk negatively impacted conversion.

**Best practices:**

* When building audiences for targeting or testing promotions and offers, first consider these variables: Behavioral, Referrer, Temporal, Offline, Environment.
* Use a one-time-use audience when you are targeting a segment you know will not be targeted again, to avoid adding clutter to your Audience Library.
* For simple tests, QA most activities by passing around a few QA links to colleagues to try them on various browsers. You will most likely want to do more QA testing for efforts that dramatically change site function.
* Before launching a test on a page, answer these questions in advance: how many daily unique visitors the page has, what its conversion rate is, and how long you anticipate needing to run the test before you can confidently call it complete. Use the Adobe Target Sample Size Calculator to help determine the sample size needed for a successful test.
* Design simpler tests, and break complex tests into smaller test activities with minimal variables.
* Testing as close as possible to the page where visitors complete a conversion tends to deliver the most impactful results. Tests conducted on pages on the purchase path should be socialized to key stakeholders before rolling them out.
* Iterate on test results, even when you have a clear winning result.
* Launch a test only if you know you can act on the data, and make sure the business supports pushing the winner. If your organization has not yet fully embraced testing, it is best to first conduct simpler, smaller scope tests.
* Let everyone know you have launched a test, for example by sharing QA links, and communicate test results and especially lessons learned. It is a good idea to prepare a template that you use each time for sharing your findings and key learnings.
* For mobile, focus on touch-driven controls, use simple, large buttons, and optimize mobile search with explicit navigational cues, auto-suggest and autocorrect.

**Related pages:**

* Step-by-step instructions to combine multiple audiences: Combining multiple audiences (c-target/combining-multiple-audiences.md)
* Step-by-step instructions to export data from Target to third-party tools: Response tokens (administrating-target/response-tokens.md)
* More information on giving users the level of access they need: Enterprise user permissions (administrating-target/c-user-management/property-channel/property-channel.md)
* Assigning three levels of access in Target Standard: assign three levels of access (administrating-target/c-user-management/c-user-management/user-management.md)
* Step-by-step instructions to test an offer across each page in a customer journey: Multipage activity (c-experiences/c-visual-experience-composer/multipage-activity.md)
* Step-by-step instructions to test an offer with different audiences: Multiple experience audiences in an A/B Test (c-activities/t-test-ab/t-test-create-ab/target-experience-to-multiple-audiences.md)
* Step-by-step instructions to replicate activity experiences on similar pages: Include the same experience on similar pages (c-experiences/c-visual-experience-composer/temtest.md)
* Step-by-step instructions to create one-time audiences: Create an activity-only audience (c-target/creating-activity-only-audience.md)
* Step-by-step instructions to QA activities without the standard QA process: Activity QA (c-activities/c-activity-qa/activity-qa.md)
* Determining the sample size needed for a successful test: Sample Size Calculator (c-activities/t-test-ab/sample-size-determination.md)

**Personas:**

* **marketer:** Can check the boxes of up to twenty audiences when creating an activity and select Combine Multiple Audiences. The page states that changing the URL after you have specified a page range in a multipage activity resets the experience, so the variations you specified no longer appear. Where: "Guardrails".
* **admin:** Can control the level of access given to different internal and external teams with Target Premium. Can assign three levels of access with read-only, editor, and approver roles in Target Standard. Where: "FAQ".

**Onboarding:**

* **Level:** Beginner, Intermediate
* **First minimal step:** To use a response token, make sure you are using at.js version 1.1 or later, then select Administration, toggle the switch next to the desired Response Token to the on position, and create an activity. For a response token associated with a third party, a developer needs to set up a partnership with that third-party company before an administrator can activate it.
* **Success check:** You can verify that Target is exporting the data using debugging tools.

+++

<!-- ai-section-version: 1 | source-hash: 98fa20c1 -->
