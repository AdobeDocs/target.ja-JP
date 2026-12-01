---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** This page lists common problems in which an Adobe Target activity does not appear on your site or does not behave as expected, with the validation steps, explanations, or suggested solutions for each.

**Intents:**

* Identify why an Adobe Target activity does not display as expected on your site.
* Find the validation step and the options for the problems that list them.
* Resolve the problem when you cannot create activities after being added to Target.
* Understand what happens when an activity is activated with the Target API but shows a status of Inactive in the Target UI.
* Understand why some ajax Target calls do not work, or why a visitor is not in any experience after activity conversion.

**Guardrails:**

* The Collisions tab does not work with the Template Testing module.

**Prerequisites and permissions:**

* After you are added as a user in Target, you need the Approver role to create activities.

**Terminology:**

* Canonical name: Adobe Target — variants: Target

**FAQ:**

* Q: What should I check when I am seeing default content?
  A: Make sure that your activity is complete and has been activated.
* Q: Which role do I need to create activities after I am added as a user in Target?
  A: You need the Approver role.
* Q: Which tab do I use to see whether other activities are running on the same page?
  A: Use the Collisions tab.
* Q: How long can it take for an activity activated with the Target API to show as active in the Target UI?
  A: The update can take up to ten minutes to propagate to the UI.

**Troubleshooting:**

* You are seeing default content: make sure that your activity is complete and has been activated.
* Activity is not live: on the Overview tab, check whether the activity is marked inactive or draft. Options: activate the activity, or use preview links to display the inactive activity.
* You do not qualify for the audience-targeting conditions: review the targeting conditions on the Overview page. Options: qualify for the audience, then try again, or use preview links to bypass the targeting conditions.
* The page does not qualify for the page-targeting conditions: on the Overview page, determine whether the page falls outside of the targeting conditions. Option: go to the Visual Experience Composer, then click URL > Advanced > current page.
* A previous experience displays rather than the new experience: try one of the following options, then attempt to view the experience again: clear the cache and cookies, try a different browser, or use private or incognito mode.
* The structure of the page changed since setting up the activity: go to the Visual Experience Composer for the existing activity and look for a warning message that indicates that the selectors (or structure) changed. Option: rebuild the activity.
* The structure of the page is modified during page load (at run time): ask your developer. For Target to recognize where the activity changes must be applied, avoid dynamically inserting an element with the same class or dynamically modifying the class of any siblings. Options: update the page code to uniquely identify each element that is tested, by using an ID, or stop dynamically modifying the class or the siblings as described above.
* Other activities are running on the same page: use the Collisions tab to see whether other activities are running. Options: increase the priority of this activity, decrease the priority of the other activities, or deactivate the other activities.
* I created an activity using the Target UI and I cannot update it via API: activities created using the Target UI should be updated via the Target UI, and activities created via API should be updated via API. If you create an activity using the API but later edit it via the Target UI, not all changes are updated. All changes are stored on the backend and can be updated by making another API call.
* You were recently added to Target but cannot create activities: click Create Activity; if the option is not available, you most likely have not been given sufficient rights to create an activity. Options: ask the administrator of your account to make you an approver, or, if you are the administrator, give yourself the Approver role from Administration > Users in Target.
* You activated an activity using the Target API, but the activity shows a status of Inactive in the Target UI: when you perform certain actions, such as activating an activity outside of the UI by using the Target API, the update can take up to ten minutes to propagate to the UI.
* An error message appears when you delete a profile script: deleting a profile script from Target displays the error message "Failed to delete profile script." Options: delete the profile script again (the success message appears), or wait about 10 minutes for the Target importer to run (the importer updates the profile script list).
* Some ajax Target calls are not working: multiple ajax Target calls with the same name but different parameters do not work on the same page. Only the first call is made.
* After activity conversion, the visitor is not in any experience: in rare cases, if the conversion metric of the activity that qualifies a visitor for an experience is sent in the same request as the activity qualification, the visitor might not be in any experience after the request is sent. The visitor sees default content and the experience ID captured via tokens is -1. If you want to send both metrics in the same request, you can use Advanced Settings to specify that the visitor stays in the same experience after conversion.

**Best practices:**

* As a best practice, update an activity by using the same method (UI or API) that was used to create it.
* Adobe does not recommend sending activity qualification and conversion in the same Target request.

**Related pages:**

* Additional troubleshooting topics, FAQs, and other useful information about troubleshooting activities and other features in Target: Troubleshoot Target (r-troubleshooting-target/troubleshooting-target.md)
* How page modifications affect the ability of Target to display content: Page Modification Scenarios (c-experiences/c-visual-experience-composer/r-troubleshoot-composer/vec-scenarios.md)
* Giving yourself the Approver role when you are the administrator: Assign yourself the Approver role (administrating-target/start-target.md)

**Personas:**

* **marketer:** Can check on the Overview tab whether an activity is marked inactive or draft, then activate the activity or use preview links to display it. Can use the Collisions tab to see whether other activities are running, then increase the priority of this activity, decrease the priority of the other activities, or deactivate the other activities. The page states that the Collisions tab does not work with the Template Testing module. Where: "The activity does not display as expected".
* **developer:** Can update activities created using the Target UI via the Target UI, and activities created via API via API, as a best practice. Can activate an activity by using the Target API. The page states that the update can take up to ten minutes to propagate to the UI. Where: "Users, API, and the UI".

**Onboarding:**

* **Level:** Beginner, Intermediate
* **First minimal step:** On the Overview tab, check whether the activity is marked inactive or draft.
* **Next:** Find additional troubleshooting topics and FAQs: Troubleshoot Target (r-troubleshooting-target/troubleshooting-target.md); Learn how page modifications affect Target displaying content: Page Modification Scenarios (c-experiences/c-visual-experience-composer/r-troubleshoot-composer/vec-scenarios.md)

+++

<!-- ai-section-version: 1 | source-hash: 94bf20f9 -->
