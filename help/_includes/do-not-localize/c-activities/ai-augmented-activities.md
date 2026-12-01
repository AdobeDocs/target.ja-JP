---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** Adobe Target activities personalize content and test page designs for specific audiences, and this page explains how to read, filter and act on the Activities list, which activity types exist, and which content limits apply to an activity.

**Intents:**

* Understand what an Adobe Target activity is and which activity types exist.
* Read the columns of the Activities list and identify an activity by its type, status, priority and source.
* Filter and search the Activities list.
* Perform quick actions on an activity (Edit, Deactivate, Activate, Archive, Copy, Delete).
* Use Coworker from the Activities list.
* Find the content limits of an activity.

**Glossary:**

* **Activity** *(product-specific)*: Personalizes content and tests page designs for specific audiences. An activity determines the conditions that control when content displays and the metrics that determine which content is more successful. It can start and end when specific conditions are met, such as between specific dates, or start when the activity is approved and end when it is deactivated.
* **Activities list** *(product-specific)*: The default view when you open Target. You can create activities from it and manage existing activities. It gives an overview of all activities in your Target implementation.
* **Type codes** *(product-specific)*: Shown in the Type column. AB-M is a manual A/B Test, AB-AA is Auto-Allocate, AB-AT is Auto-Target, AP is Automated Personalization, XT is Experience Targeting, MVT is Multivariate Test, REC is Recommendations.
* **Activity types** *(product-specific)*:
  * A/B Test: compares two or more versions of your website content to see which version best improves your conversions during a pre-specified test period.
  * Auto-Allocate: a type of A/B test that identifies a winner among two or more experiences and automatically reallocates more traffic to the winner while the test continues to run and learn.
  * Auto-Target: a type of A/B test that uses advanced machine learning to identify multiple high performing marketer-defined experiences and serves the most tailored experience to each visitor.
  * Multivariate Test: compares combinations of offers in elements on a page to determine which combination performs the best for a specific audience, and identifies which element most impacts the success of the activity.
  * Experience Targeting: delivers content to a specific audience based on a set of marketer-defined rules and criteria.
  * Automated Personalization: combines offers or messages and uses advanced machine learning to match different variations to each visitor based on their individual customer profile.
  * Recommendations: a recommendation determines how a product is suggested to a website visitor, depending on that visitor's activities on the site.
* **Status values** *(product-specific)*:
  * Live: the activity is currently running.
  * Scheduled: the activity is ready to be activated when the specified start date and time arrives.
  * Inactive: the activity has been paused or deactivated.
  * Ended: the specified end date and time of the activity have been reached and the activity is no longer being served.
  * Archived: the activity has been archived. You can activate an archived activity to use it again.
* **Priority**: Used if multiple activities are assigned to the same location with the same audience. If two or more activities are assigned to the location, the activity with the highest priority displays. Depending on your settings, you can use the legacy settings of Low, Medium, or High, or enable fine-grained priorities from 0 to 999.
* **Estimated Lift in Revenue**: The predicted increase in revenue if 100% of the audience sees the winning experience, calculated as `(<winning experience> - <control experience>)*<total number of visitors>`. The column shows "---" for activities that do not have enough data to call a winner or do not have a cost estimate.
* **Source**: Where the activity was created: Adobe Target, Adobe Target API, the Adobe Target MCP server, Adobe Experience Platform, Adobe Experience Manager, or Adobe Mobile Services.
* **Coworker** *(product-specific)*: Offers two entry points from the Activities list. Review my live tests has Coworker review your live activities and recommend which ones to ship, fix, or stop (the button changes to Plan my next test if you have no live activities). Ask Coworker is a menu next to an activity to ask Coworker a question about that activity, such as asking for a summary, checking for configuration issues, or getting suggestions to improve the test.

**Guardrails:**

* Each Target activity has these content limits (hard limit, since the activity cannot be saved if you exceed any of them):
  * Unique selectors: 300. If a selector is repeated in a different experience, it is counted once. If it is repeated in the same experience, it is counted again.
  * Offers in each experience: 350.
  * Click track selectors in metrics: 50.
  * Mboxes in metrics: 50.
  * The number of combinations of audiences and locations (mbox) must not exceed 50.
* Deleted activities cannot be recovered.
* The Save as Draft and Syncing states are no longer available in the updated UI, and the Save as Draft functionality is not currently supported.
* When an activity is copied, visual offers are copied with the activity. The only exception is saved offers and images in the Content/Assets folder.

**Prerequisites and permissions:**

* Review my live tests button: displayed to the left of Create Activity only if your organization has granted you the rights to use Coworker.
* Quick actions and bulk operations: the available actions depend on your permissions and the activity status.
* Recommendations inside A/B Test, Auto-Allocate, Auto-Target and Experience Targeting (XT) activities: requires a Target Premium license.
* Enterprise user permissions (the Property column and filter): a Target Premium feature.

**Applicability:**

* Applies: activities are available to web and mobile sites; internet-connected screens and devices, including kiosks and ATMs; email and other acquisition channels or partner sites; mobile apps; and anywhere else you can deliver tagged content.
* Applies: all activity types other than Automated Personalization (AP), Auto-Allocate and Auto-Target give you the choice to use either Target or Adobe Analytics as the data source.
* Applies: Automated Personalization, Auto-Allocate and Auto-Target always use Target data.
* Applies: the archived folder functionality applies only to activities created in Target Standard/Premium.
* Does not apply: deleted activities originally created in Target Classic are not sent to the Archive folder in Target Standard/Premium. When an activity originally created in Target Classic is deactivated or deleted, it is deleted from Target Standard/Premium.

**Terminology:**

* Canonical name: Adobe Target. Variant: Target.
* Canonical name: Multivariate Test. Variant: Multivariate Testing.
* Acronym: A4T (Analytics for Target)
* Acronym: MVT (Multivariate Testing)
* Acronym: XT (Experience Targeting)
* Acronym: AP (Automated Personalization)
* Acronym: VEC (Visual Experience Composer)

**FAQ:**

* Q: Do Archived and Ended activities appear in the Activities list? A: No. Archived and Ended activities do not appear in the Activities list. To view them, filter them using the Filters icon at the top of the list.
* Q: Should I use Delete or Archive? A: Deleted activities cannot be recovered. Unless you are sure that you will never need the activity again, use the Archive action, then reactivate the activity if necessary.
* Q: What happens to visitors and conversion metrics if I reactivate a deactivated or archived activity? A: A visitor continues being a part of that activity after the reactivation if they were in it before it was deactivated or archived. Any conversion metrics recorded during the time between the two events are not attributed to that activity.
* Q: Can I edit an activity created with the Adobe Target API or the Adobe Target MCP server? A: Yes. Any activity can be edited. After an API-created activity is edited in the UI, it is treated as UI-modified, and previously restricted actions, including Copy and Delete, become available, subject to your permissions and the activity status.
* Q: How long does it take for an activity update made outside the Target UI to appear in the Target UI? A: The update can take up to ten minutes to propagate to the Target UI. If activities created in Target are updated from outside of Target (for example, via API), the attributes `thirdpartyId`, `startDate`, `endDate`, `status`, `priority`, and `marketingCloudMetadata(remoteModifiedBy)` are imported back into Target when the Activities list is opened, with a maximum delay of ten minutes.
* Q: Do filters and search options persist? A: Filters and search options you configure are persistent across the current session. Changes made with the Customize Table icon are applied to your account and remain active even after you log out of Target.

**Examples:**

* Landing page test: an activity that tests two different landing pages, one that highlights information about women's summer shoes and another that highlights more general summer apparel. The activity determines the conditions that control when each page displays and the metrics that determine which page is more successful.
* Copy naming: copying a test called "Browser Offers" creates a new activity named "Browser Offers Copy".
* Recommendations: encourage people who purchase a backpack to consider hiking shoes and trekking poles with the "People who bought this also bought that" algorithm, or recommend similar videos with the "People who viewed this viewed that" algorithm.

**Best practices:**

* When designing an activity, you should plan carefully: determine when the activity starts and how long it lasts, then list your offers and assign a target audience to each one.
* Unless you are sure that you will never need an activity again, use the Archive action instead of Delete.

**Related pages:**

* Choose the best activity type: Adobe Target Activities Guide (c-activities/target-activities-guide.md)
* Create an A/B Test activity: Create an A/B Test activity (c-activities/t-test-ab/t-test-create-ab/test-create-ab.md)
* Create an Auto-Allocate activity: Create an Auto-Allocate activity (c-activities/automated-traffic-allocation/create-auto-allocate-activity.md)
* Create an Auto-Target activity: Create an Auto-Target activity (c-activities/auto-target/create-auto-target.md)
* Create an Automated Personalization activity: Create an Automated Personalization activity (c-activities/t-automated-personalization/create-ap-activity.md)
* Create an Experience Targeting activity: Create an Experience Targeting activity (c-activities/t-experience-target/t-xt-create/xt-create.md)
* Create a Recommendations activity: Create a Recommendations activity (c-recommendations/recommendations.md)
* Learn more about the A/B Test activity type: A/B Test (c-activities/t-test-ab/test-ab.md)
* Learn more about the Multivariate Test activity type: Multivariate Test (c-activities/c-multivariate-testing/multivariate-testing.md)
* Available Coworker skills: Coworker skills for Adobe Target (c-intro/coworker-skills.md)
* Edit an activity in the various ways: Edit an activity or save as draft (c-activities/edit-activity.md)
* Priority settings: Priority (c-activities/t-test-ab/t-test-create-ab/ab-goals-and-settings.md)
* Estimated Lift in Revenue column: Estimating Lift in Revenue (administrating-target/r-target-account-preferences/estimating-lift-in-revenue.md)
* Recommendations inside other activity types: Recommendations as an offer (c-recommendations/recommendations-as-an-offer.md)
* Filter by Metrics Type: success metric (c-activities/r-success-metrics/success-metrics.md)
* Additional limits of the Visual Experience Composer (VEC): Visual Experience Composer Limitations (c-experiences/c-visual-experience-composer/experience-composer-best-practices.md)

**Personas:**

* **marketer:** Can select the More actions icon next to an activity name to edit, deactivate, activate, archive, copy or delete the activity, depending on permissions and the activity status. Can deactivate a live or scheduled activity, and can activate an archived activity to use it again. The page states that deleted activities cannot be recovered, so unless you are sure that you will never need the activity again, use the Archive action. Where: "Perform quick actions".

**Onboarding:**

* **Level:** Beginner
* **First minimal step:** Select the More actions icon next to an activity name in the Activities list to open the quick actions menu, depending on your permissions and the activity status.
* **Previous:** Choose the best activity type for your purposes: Adobe Target Activities Guide (c-activities/target-activities-guide.md)
* **Next:** Learn the various ways to edit an activity: Edit an activity or save as draft (c-activities/edit-activity.md); Create an A/B Test activity: Create an A/B Test activity (c-activities/t-test-ab/t-test-create-ab/test-create-ab.md)

+++

<!-- ai-section-version: 1 | source-hash: fb3909f4 -->
