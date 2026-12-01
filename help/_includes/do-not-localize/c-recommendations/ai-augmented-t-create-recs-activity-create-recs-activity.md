---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** This page explains how to create a Recommendations activity in the Target Visual Experience Composer (VEC), from selecting the location to setting up the activity.

**Intents:**

* Create a Recommendations activity in the Target Visual Experience Composer (VEC).
* Select the activity URL and the element where the recommendations display.
* Select one or more criteria for the recommendations.
* Select a design and a collection, and optionally add front and back promotions.
* Review the activity in the flow diagram, specify the activity settings and save the activity.
* Use the Overview page, the Reports page and the Collisions page after the activity is saved.

**Glossary:**

* **Recommendations activity** *(product-specific)*: an activity that displays recommended items on a page.
* **Activity URL**: the page where the recommendations display.
* **Criteria**: determine which items are recommended and how they are chosen for each visitor.
* **Design**: a template that determines the look of the recommendations in the selected location.
* **Collection**: determines which items are eligible to appear in the recommendations.
* **Promotions**: optional front and back promotions that can be added to the recommendations.
* **Preview**: a mode that shows how the activity appears to visitors and allows interaction with the recommendations, as a visitor would interact with them. Compose returns to the VEC.
* **Control group**: the entrants who see the control experience. In a Recommendations activity, the control group sees the page without any recommendations.
* **Collisions**: occur when multiple activities deliver content to the same page, and can cause unexpected content to display.

**Guardrails:**

* Recommendations activities support only one modification or recommendation at a time. To display multiple recommendations, create several Recommendations activities, or use A/B or XT testing.
* When multiple criteria are selected, the traffic is split evenly between them, and the percentages cannot be changed for each criteria. For example, if two criteria are selected and the activity displays default content to 20% of entrants, then 40% of entrants see the recommendations of each criteria.
* Only one design can be selected when multiple criteria were selected.
* Not every criteria runs correctly on every page. For current item or current category recommendations to be compatible, the page or mbox must pass in `entity.id` or `entity.categoryId`.
* To make incompatible criteria available for the activity, clear the Compatible check box. This check box might not display, depending on the Administration > Recommendations > Filter Incompatible Criteria setting.
* Target does not differentiate between URL protocols (https and http), so `http://www.adobe.com` and `https://www.adobe.com` both match the activity URL.
* A name is required for the activity; an objective is optional.

**Terminology:**

* Canonical name: Recommendations activity
* Acronym: VEC (Visual Experience Composer)
* Do not confuse: "Visual Experience Composer" (select Visual) ≠ "Form-Based Experience Composer" (select Form to use it instead)

**FAQ:**

* **Can one Recommendations activity display multiple recommendations?** No. Recommendations activities support only one modification or recommendation at a time; to display multiple recommendations, create several Recommendations activities, or use A/B or XT testing.
* **What happens when I select multiple criteria?** The traffic is split evenly between them, and the percentages cannot be changed for each criteria. Only one design can be selected.
* **What do visitors see if they do not qualify for the recommendation?** Visitors who do not qualify see the default content; visitors who qualify see the recommended items in the specified area.
* **Does the activity URL differentiate between https and http?** No. Target does not differentiate between URL protocols, so both match.
* **What does the control group see in a Recommendations activity?** The page without any recommendations.
* **Which actions are available from the Overview page after the activity is saved?** Activate, edit, or QA the activity; share the activity to the Experience Cloud feed; view the experience URLs and download data; change the percentage of activity entrants who see the control experience; show or hide the criteria details, and view the code for the designs.

**Best practices:**

* It is best to show only compatible criteria.

**Related pages:**

* To use the Form-Based Experience Composer instead of the VEC: Form-Based Experience Composer (c-experiences/form-experience-composer.md)
* For a comparison of the composers, including the Single Page Application VEC: Experiences and Offers (c-experiences/experiences.md)
* For VEC issues: Troubleshooting the Visual Experience Composer (c-experiences/c-visual-experience-composer/r-troubleshoot-composer/troubleshoot-composer.md)
* To choose a workspace: workspace (administrating-target/c-user-management/property-channel/property-channel.md)
* To select criteria: criteria (c-recommendations/c-algorithms/algorithms.md)
* To create a new criteria: Create criteria (c-recommendations/c-algorithms/create-new-algorithm.md)
* To group criteria into a sequence: Create criteria sequences (c-recommendations/c-algorithms/create-criteria-sequence.md)
* To select a design: design (c-recommendations/c-design-overview/design-overview.md)
* For custom designs: Create a design (c-recommendations/c-design-overview/create-design.md)
* For custom designs: Customize a design using Velocity (c-recommendations/c-design-overview/customizing-a-template.md)
* To select a collection and create one: Use a collection in an activity (c-recommendations/c-products/collections.md)
* To add front and back promotions: Add promotions (c-recommendations/t-create-recs-activity/adding-promotions.md)
* To create an activity-only audience instead of a new audience: activity-only audience (c-target/creating-activity-only-audience.md)
* To build an ad hoc audience by combining audiences: multiple audiences can be combined (c-target/combining-multiple-audiences.md)
* For the activity settings, including the rules for the activity name: Recommendations activity settings (c-recommendations/t-create-recs-activity/recs-activity-settings.md)
* For the collisions that might occur when multiple activities deliver content to the same page: activity collisions (c-experiences/c-visual-experience-composer/activity-collisions.md)

**Personas:**

* **marketer:** Can create a Recommendations activity in the Visual Experience Composer by selecting Create Activity > Recommendations, specifying the activity URL, selecting the element where the recommendations should display, and selecting Replace content > Recommendation. The page states that Recommendations activities support only one modification or recommendation at a time. Where: "Create the activity and select the location".

**Onboarding:**

* **Level:** Intermediate
* **First minimal step:** From the Activities menu, select Create Activity > Recommendations.
* **Success check:** Visitors who qualify for the recommendation see the recommended items in the specified area, and visitors who do not qualify see the default content.
* **Next:** Add front and back promotions to the recommendations: Add promotions (c-recommendations/t-create-recs-activity/adding-promotions.md); Specify the activity settings, including the rules for the activity name: Recommendations activity settings (c-recommendations/t-create-recs-activity/recs-activity-settings.md)

+++

<!-- ai-section-version: 1 | source-hash: ba1206c9 -->
