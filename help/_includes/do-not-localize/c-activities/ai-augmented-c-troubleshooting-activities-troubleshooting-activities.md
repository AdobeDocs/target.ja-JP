---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** Lists common problems that prevent an Adobe Target activity from appearing or behaving as expected, with the suggested validations, options or explanations.

**Intents:**

* Identify why an Adobe Target activity does not display as expected on a site.
* Check whether an activity is live, whether the visitor and the page meet the targeting conditions, and whether a previous experience is displayed.
* Check whether page structure changes or other activities running on the same page affect the activity.
* Resolve problems related to users, the API and the UI, such as not being able to create activities or an activity showing Inactive after activation through the API.
* Resolve the case of a visitor not being in any experience after conversion.

**Glossary:**

* **Overview tab** *(product-specific)*: Where you check whether an activity is marked inactive or draft.
* **Preview links** *(product-specific)*: Links used to display an inactive activity or to bypass the targeting conditions.
* **Visual Experience Composer** *(product-specific)*: Where you look for a warning message that the selectors (or structure) changed.
* **Collisions tab** *(product-specific)*: Used to see whether other activities are running on the same page.
* **Target importer** *(product-specific)*: Updates the profile script list; the page says to wait about 10 minutes for it to run.

**Guardrails:**

* The Collisions tab does not work with the Template Testing module.

**Terminology:**

* Canonical name: Adobe Target — variants: Target
* Canonical name: Visual Experience Composer
* Canonical name: Approver role (UI label Approver)

**FAQ:**

* **What should I check first when I am seeing default content?** Make sure that your activity is complete and has been activated.
* **How do I check whether an activity is live?** On the Overview tab, check whether the activity is marked inactive or draft. You can activate the activity or use preview links to display the inactive activity.
* **Why can I not create activities after being added to Target?** You most likely have not been given sufficient rights. After you are added as a user in Target, you need the Approver role to create activities.
* **Why does an activity activated through the Target API show Inactive in the Target UI?** When you perform certain actions, such as activating an activity outside of the UI by using the Target API, the update can take up to ten minutes to propagate to the UI.
* **What can I do when a previous experience displays rather than the new experience?** The page suggests clearing the cache and cookies, trying a different browser, or using private or incognito mode.
* **Why is the visitor not in any experience after activity conversion?** In rare cases, if the conversion metric of the activity that qualifies a visitor for an experience is sent in the same request as the activity qualification, the visitor might not be in any experience after the request is sent. In this situation, the visitor sees default content and the experience ID captured via tokens is -1.

**Troubleshooting:**

* You are seeing default content: make sure that your activity is complete and has been activated.
* Activity is not live: on the Overview tab, check whether the activity is marked inactive or draft. Activate the activity, or use preview links to display the inactive activity.
* You do not qualify for the audience-targeting conditions: review the targeting conditions on the Overview page. Qualify for the audience then try again, or use preview links to bypass the targeting conditions.
* The page does not qualify for the page-targeting conditions: on the Overview page, determine whether the page falls outside of the targeting conditions. Go to the Visual Experience Composer, then select URL > Advanced > current page.
* A previous experience displays rather than the new experience: try one of the options, then attempt to view the experience again. Clear the cache and cookies, try a different browser, or use private or incognito mode.
* The structure of the page changed since setting up the activity: in the Visual Experience Composer for the existing activity, look for a warning message that indicates that the selectors (or structure) changed. Rebuild the activity.
* The structure of the page is modified during page load (at run time): ask your developer. Update the page code to uniquely identify each element that is tested, by using an ID, or stop dynamically modifying the class or the siblings.
* Other activities are running on the same page: use the Collisions tab to see whether other activities are running. Increase the priority of this activity, decrease the priority of the other activities, or deactivate the other activities.
* I created an activity using the Target UI and I cannot update it via API: activities created using the Target UI should be updated via the Target UI, and activities created via API should be updated via API. If you create an activity using the API but later edit it via the Target UI, not all changes are updated. All changes are stored on the backend and can be updated by making another API call.
* You were recently added to Target but cannot create activities: select Create Activity. If the option is not available, you most likely have not been given sufficient rights. Ask the administrator of your account to make you an approver, or, if you are the administrator, give yourself the Approver role from Administration > Users in Target.
* You activated an activity using the Target API, but the activity shows a status of Inactive in the Target UI: the update can take up to ten minutes to propagate to the UI.
* An error message appears when you delete a profile script: deleting a profile script from Target displays the error message "Failed to delete profile script." Delete the profile script again (the success message appears), or wait about 10 minutes for the Target importer to run.
* Some ajax Target calls are not working: multiple ajax Target calls with the same name but different parameters do not work on the same page. Only the first call is made.
* After activity conversion, the visitor is not in any experience: if you want to send both metrics in the same request, use Advanced Settings to specify that the visitor stays in the same experience after conversion.

**Best practices:**

* Adobe does not recommend sending activity qualification and conversion in the same Target request.

**Related pages:**

* For additional troubleshooting topics, FAQs, and other useful information about troubleshooting activities and other features in Target: Troubleshoot Target (r-troubleshooting-target/troubleshooting-target.md)
* For how page modifications affect the ability of Target to display content: Page Modification Scenarios (c-experiences/c-visual-experience-composer/r-troubleshoot-composer/vec-scenarios.md)
* To give yourself the Approver role as the administrator: Assign yourself the Approver role (administrating-target/start-target.md)

**Personas:**

* **marketer:** Can check on the Overview tab whether an activity is marked inactive or draft, then activate it or use preview links to display it. Can use preview links to bypass the targeting conditions, review the targeting conditions on the Overview page, and use the Collisions tab to see whether other activities are running on the same page. Can increase the priority of the activity, decrease the priority of the other activities, or deactivate them. The page states that the Collisions tab does not work with the Template Testing module. Where: "The activity does not display as expected".
* **developer:** Can update the page code to uniquely identify each element that is tested by using an ID, and stop dynamically modifying the class or the siblings. The page states that an activity activated through the Target API can take up to ten minutes to propagate to the UI. Where: "Users, API, and the UI".

**Onboarding:**

* **Level:** Beginner, Intermediate
* **First minimal step:** Make sure that your activity is complete and has been activated when you are seeing default content.
* **Next:** For additional troubleshooting topics and FAQs: Troubleshoot Target (r-troubleshooting-target/troubleshooting-target.md); For how page modifications affect the ability of Target to display content: Page Modification Scenarios (c-experiences/c-visual-experience-composer/r-troubleshoot-composer/vec-scenarios.md)

+++

<!-- ai-section-version: 1 | source-hash: e27f7b45 -->
