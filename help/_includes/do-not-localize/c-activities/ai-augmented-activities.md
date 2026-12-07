---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** The page explains what Adobe Target activities are, how to read, search, filter and customize the Activities list, how to perform quick actions on an activity, and which limits apply to an activity.

**Intents:**

* Identify the activity types in Target and find the page that explains each one.
* Read the columns of the Activities list, such as Type, Status, Priority, Estimated Lift in Revenue, Source and Decisioning Method.
* Search and filter the Activities list, and change which columns are displayed.
* Perform quick actions on an activity: Edit, Deactivate, Activate, Archive, Copy and Delete.
* Use Coworker from the Activities list to review live activities or to ask a question about an activity.
* Check the content limits that apply to an activity before saving it.

**Glossary:**

* **Activity** *(product-specific)*: Content personalized or page designs tested for specific audiences in Target. An activity determines the conditions that control when content displays and the metrics that determine which content is more successful.
* **Activities list** *(product-specific)*: The default view when you open Target. It gives an overview of all activities in your Target implementation, and you create and manage activities from it.
* **Type column codes** *(product-specific)*: AB-M (manual A/B Test), AB-AA (Auto-Allocate), AB-AT (Auto-Target), AP (Automated Personalization), XT (Experience Targeting), MVT (Multivariate Test), REC (Recommendations).
* **Status** *(product-specific)*: Live (the activity is currently running), Scheduled (ready to be activated when the specified start date and time arrives), Inactive (paused or deactivated), Ended (the specified end date and time have been reached and the activity is no longer being served), Archived (the activity has been archived and can be activated to use it again).
* **Priority** *(product-specific)*: Used when multiple activities are assigned to the same location with the same audience. The activity with the highest priority displays. Options are the legacy settings Low, Medium or High, or fine-grained priorities from 0 to 999, depending on your settings.
* **Estimated Lift in Revenue** *(product-specific)*: The predicted increase in revenue if 100% of the audience sees the winning experience, calculated as `(<winning experience> - <control experience>)*<total number of visitors>`.
* **Quick Info**: An icon next to each activity name that opens a pop-up card with the Activity ID, Activity Objective, Activity Location, Goal and Status.
* **Customize Table**: An icon that lets you select or deselect the columns displayed in the Activities list.
* **Quick actions**: The actions in the More actions menu next to each activity name.
* **Coworker** *(product-specific)*: An entry point from the Activities list that reviews live activities (Review my live tests, or Plan my next test when no activity is live) or answers a question about an activity (Ask Coworker).
* **Mobile preview link**: A link used to perform end-to-end QA for mobile app activities, created with Create Mobile Preview Link.

**Guardrails:**

* Each Target activity has these content limits: unique selectors, 300 (a selector repeated in a different experience is counted once, but a selector repeated in the same experience is counted again); offers in each experience, 350; click track selectors in metrics, 50; mboxes in metrics, 50; the number of combinations of audiences and locations (mbox) must not exceed 50 (hard limit for each).
* The activity cannot be saved if you exceed any of these limits.
* Increasing the numbers of these items in an activity also increases the time it takes to synchronize the activity across Target.
* Deleted activities cannot be recovered.
* When an activity is updated outside the Target UI, for example activated with API methods, the update can take up to ten minutes to propagate to the Target UI.
* When activities created in Target are updated from outside Target (for example, via API), these attributes are imported back into Target: `thirdpartyId`, `startDate`, `endDate`, `status`, `priority`, and `marketingCloudMetadata(remoteModifiedBy)`. The import job runs when the Activities list is opened, with a maximum delay of ten minutes.
* The Save as Draft and Syncing states are no longer available in the updated UI, and the Save as Draft functionality is not currently supported.
* If you deactivate or archive an activity and later reactivate it, a visitor continues to be part of that activity after the reactivation if they were in it before. Conversion metrics recorded between the two events are not attributed to that activity.
* Edit applies to any activity, including activities created via the Adobe Target API or the Adobe Target MCP server. After an API-created activity is edited in the UI, it is treated as UI-modified, and previously restricted actions such as Copy and Delete become available, subject to your permissions and the activity status.
* Copying an activity creates a new activity with the same name appended with "Copy". Visual offers are copied with the activity, with the exception of saved offers and images in the Content/Assets folder.
* Archived and Ended activities do not appear in the Activities list; use the filter to display them.

**Prerequisites and permissions:**

* The available quick actions and bulk operations depend on your permissions and the activity status.
* Review my live tests is displayed only if your organization has granted you the rights to use Coworker.
* Auto-Target, Automated Personalization and Recommendations are marked as Target Premium activity types.
* Including recommendations inside A/B Test, Auto-Allocate, Auto-Target and Experience Targeting (XT) activities requires a Target Premium license.
* Enterprise user permissions is a Target Premium feature (it relates to the Property column).

**Applicability:**

* Applies: activities are available to web and mobile sites; internet-connected screens and devices, including kiosks and ATMs; email and other acquisition channels or partner sites; mobile apps; and anywhere else you can deliver tagged content.
* Applies: all activity types other than Automated Personalization (AP), Auto-Allocate and Auto-Target give the choice to use either Target or Adobe Analytics as the data source.
* Does not apply: Automated Personalization, Auto-Allocate and Auto-Target always use Target data.
* Applies only to activities created in Target Standard/Premium: the archived folder functionality.
* Does not apply to activities originally created in Target Classic: when such an activity is deactivated or deleted, it is deleted from Target Standard/Premium and is not sent to the Archive folder.

**Terminology:**

* Canonical name: Adobe Target (short form on the page: Target). Activity types: A/B Test, Auto-Allocate, Auto-Target, Multivariate Test, Experience Targeting, Automated Personalization, Recommendations.
* Acronyms used on the page: MVT = Multivariate Testing; XT = Experience Targeting; AP = Automated Personalization; A4T = Analytics for Target; VEC = Visual Experience Composer.
* Synonym: "Multivariate Test" = "Multivariate Testing".
* Statuses to keep exact: Live, Scheduled, Inactive, Ended, Archived. The statuses Save as Draft and Syncing are deprecated.
* Do not confuse: "Deactivate" (stops a live or scheduled activity, which can be reactivated or archived) ≠ "Archive" (sends the activity to the archive) ≠ "Delete" (deleted activities cannot be recovered).

**FAQ:**

* **How do I find an activity in the Activities list?** Use the search fields to search by Activity Name, URL or ID, or click Show Filters to filter by Type, Status, Reporting Source, Experience Composer, Metrics Type, Decisioning Method, Activity Source and Property.
* **Are my filters and search options kept?** Filters and search options you configure are persistent across the current session. Column changes made with Customize Table are applied to your account and remain active even after you log out of Target.
* **Why does an activity not appear in the Activities list?** Archived and Ended activities do not appear in the list; filter them with the Show Filters icon to view them.
* **Can I recover a deleted activity?** No. Deleted activities cannot be recovered. Use the Archive action, and you can then activate the archived activity to use it again.
* **Why does an activity updated through the API not show its new status immediately?** The update can take up to ten minutes to propagate to the Target UI.
* **What happens if an activity exceeds a content limit?** The activity cannot be saved.

**Examples:**

* Activity design: an activity that tests two landing pages, one highlighting women's summer shoes and the other more general summer apparel. The activity determines the conditions that control when each page displays and the metrics that determine which page is more successful.
* Copy: a test called "Browser Offers" is copied to "Browser Offers Copy".
* Estimated Lift in Revenue display: $1.6M, $60K, $900, $8.5K, $205K. The column shows "---" for activities that do not have enough data to call a winner or do not have a cost estimate.
* Recommendations: encourage people who purchase a backpack to consider hiking shoes and trekking poles with the "People who bought this also bought that" algorithm, or recommend similar videos with the "People who viewed this viewed that" algorithm.

**Related pages:**

* Create an A/B Test activity: Create an A/B Test activity (c-activities/t-test-ab/t-test-create-ab/test-create-ab.md)
* Create an Auto-Allocate activity: Create an Auto-Allocate activity (c-activities/automated-traffic-allocation/create-auto-allocate-activity.md)
* Create an Auto-Target activity: Create an Auto-Target activity (c-activities/auto-target/create-auto-target.md)
* Create an Automated Personalization activity: Create an Automated Personalization activity (c-activities/t-automated-personalization/create-ap-activity.md)
* Create an Experience Targeting activity: Create an Experience Targeting activity (c-activities/t-experience-target/t-xt-create/xt-create.md)
* Create a Recommendations activity or learn about Recommendations: Create a Recommendations activity (c-recommendations/recommendations.md)
* Choose the best activity type: Adobe Target Activities Guide (c-activities/target-activities-guide.md)
* Learn about the A/B Test type: A/B Test (c-activities/t-test-ab/test-ab.md)
* Learn about the Auto-Allocate type: Auto-Allocate (c-activities/automated-traffic-allocation/automated-traffic-allocation.md)
* Learn about the Auto-Target type: Auto-Target (c-activities/auto-target/auto-target-to-optimize.md)
* Learn about the Multivariate Test type: Multivariate Test (c-activities/c-multivariate-testing/multivariate-testing.md)
* Learn about the Experience Targeting type: Experience Targeting (c-activities/t-experience-target/experience-target.md)
* Learn about the Automated Personalization type: Automated Personalization (c-activities/t-automated-personalization/automated-personalization.md)
* Include recommendations inside other activity types: Recommendations as an offer (c-recommendations/recommendations-as-an-offer.md)
* Learn about the available Coworker skills: Coworker skills for Adobe Target (c-intro/coworker-skills.md)
* Set the Priority of an activity: Priority (c-activities/t-test-ab/t-test-create-ab/ab-goals-and-settings.md)
* Learn about the Property column and filter: property (administrating-target/c-user-management/property-channel/property-channel.md)
* Learn about the Target Premium license: Target Premium (c-intro/intro.md)
* Understand Estimated Lift in Revenue: Estimating Lift in Revenue (administrating-target/r-target-account-preferences/estimating-lift-in-revenue.md)
* Learn about the Source and Activity Source value Adobe Target MCP server: Adobe Target MCP server (c-integrating-target-with-mac/mcp/target-mcp.md)
* Edit an activity: Edit an activity or save as draft (c-activities/edit-activity.md)
* Filter by the Analytics reporting source: Analytics (c-integrating-target-with-mac/a4t/a4t.md)
* Filter by the Target reporting source: Target (c-reports/reports.md)
* Filter by the Customer Journey Analytics reporting source: Customer Journey Analytics (c-integrating-target-with-mac/cja/target-reporting-in-cja.md)
* Filter by the Visual experience composer: Visual (c-experiences/c-visual-experience-composer/visual-experience-composer.md)
* Filter by the Form-Based experience composer: Form Based (c-experiences/form-experience-composer.md)
* Filter by the Metrics Type: success metric (c-activities/r-success-metrics/success-metrics.md)
* Check additional limits of the Visual Experience Composer: Visual Experience Composer Limitations (c-experiences/c-visual-experience-composer/experience-composer-best-practices.md)

**Personas:**

* **marketer:** Can read the Activities list columns such as Type, Status, Priority and Estimated Lift in Revenue, and search by Activity Name, URL or ID. Can filter by Type, Status, Reporting Source, Experience Composer, Metrics Type, Decisioning Method, Activity Source and Property. Can perform the quick actions Edit, Activate, Deactivate, Copy, Delete and Archive, depending on permissions and activity status. The page states that an activity cannot be saved if it exceeds a content limit. The limits are 300 unique selectors, 350 offers in each experience, 50 click track selectors in metrics, 50 mboxes in metrics, and 50 combinations of audiences and locations. Where: "Activities list".

**Onboarding:**

* **Level:** Beginner
* **First minimal step:** Open the Activities list, which is the default view when you open Target, and select the Show Filters icon to filter activities by Type, Status or other attributes.
* **Success check:** The Activities list shows an overview of all activities in your Target implementation, and the Status column shows values such as Live, Scheduled, Inactive, Ended or Archived for each activity.
* **Next:** Choose the best activity type: Adobe Target Activities Guide (c-activities/target-activities-guide.md); Create an A/B Test activity: Create an A/B Test activity (c-activities/t-test-ab/t-test-create-ab/test-create-ab.md)

+++

<!-- ai-section-version: 1 | source-hash: fde67bd9 -->
