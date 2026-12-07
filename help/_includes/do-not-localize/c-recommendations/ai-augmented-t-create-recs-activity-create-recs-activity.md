---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** This page explains how to create a Recommendations activity in the Target Visual Experience Composer (VEC), from selecting the location to setting up and saving the activity.

**Intents:**

* Create a Recommendations activity from the Activities menu and specify the activity URL.
* Place the recommendations in the exact location of a Target-enabled page where visitors should see them.
* Select the criteria, the design and the collection, and optionally add front and back promotions.
* Review the activity in the flow diagram and change the audience, the collection, the control group percentage or the design, and view the criteria.
* Specify the activity settings and save the activity.
* Manage the saved activity from the Overview page, and use the two additional pages available from the activity: Reports and Collisions.

**Glossary:**

* **Recommendations activity** *(product-specific)*: An activity that displays recommended items on a page.
* **Visual Experience Composer (VEC)** *(product-specific)*: The Target composer in which the recommendations are placed directly on a Target-enabled page.
* **Activity URL**: The page where the recommendations display.
* **Criteria** *(product-specific)*: Determine which items are recommended and how they are chosen for each visitor. Some criteria are supplied with Recommendations, and the team can also create custom criteria.
* **Design** *(product-specific)*: A template that determines the look of the recommendations in the selected location.
* **Collection** *(product-specific)*: Determines which items are eligible to appear in the recommendations.
* **Promotions**: Front and back promotions that can optionally be added to the recommendations.
* **Control group**: The entrants who see the control experience; its percentage can be changed in the flow diagram. In a Recommendations activity, the control group sees the page without any recommendations.
* **Preview** and **Compose**: Preview shows how the activity appears to visitors and allows interaction with the recommendations as a visitor would. Compose returns to the VEC.
* **Overview page**: The page that displays a summary of the activity after it is saved.

**Guardrails:**

* Recommendations activities support only one modification or recommendation at a time. To display multiple recommendations, create several Recommendations activities, or use A/B or XT testing.
* When multiple criteria are selected, the traffic is split evenly between them, and the percentages cannot be changed for each criteria.
* Only one design can be selected when multiple criteria were selected.
* For current item or current category recommendations to be compatible, the page or mbox must pass in `entity.id` or `entity.categoryId`.
* A name is required in the activity settings.

**Terminology:**

* Canonical name: Visual Experience Composer — Acronym: VEC
* Canonical name: Recommendations activity
* Do not confuse: "Visual Experience Composer" ≠ "Form-Based Experience Composer" (select Visual or Form to choose between them)

**FAQ:**

* **How do I choose where the recommendations display?** Specify the activity URL, then click the element where the recommendations should display and select Replace content > Recommendation.
* **Do I need to enter http or https in the activity URL?** Target does not differentiate between URL protocols (https and http), so `http://www.adobe.com` and `https://www.adobe.com` both match.
* **What do visitors who do not qualify for the recommendation see?** They see the default content.
* **Can I select more than one criteria?** Yes. When multiple criteria are selected, the traffic is split evenly between them, and only one design can be selected.
* **Can one activity display several recommendations?** No. Recommendations activities support only one modification or recommendation at a time.
* **What can I change in the flow diagram?** The audience, the collection (next to the Criteria label), the control group percentage, and the design (view the design code, or change or remove the design).

**Examples:**

* Two criteria are selected and the activity displays default content to 20% of entrants: 40% of entrants see the recommendations of each criteria.

**Best practices:**

* Recommendation: show only compatible criteria. To make incompatible criteria available for the activity, clear the Compatible check box.

**Related pages:**

* For the Form-Based Experience Composer, select Form instead of Visual: Form-Based Experience Composer (c-experiences/form-experience-composer.md)
* For a comparison of the composers, including the Single Page Application VEC: Experiences and Offers (c-experiences/experiences.md)
* For VEC issues: Troubleshooting the Visual Experience Composer (c-experiences/c-visual-experience-composer/r-troubleshoot-composer/troubleshoot-composer.md)
* To choose a workspace: workspace (administrating-target/c-user-management/property-channel/property-channel.md)
* For the criteria to select: criteria (c-recommendations/c-algorithms/algorithms.md)
* To create a new criteria: Create criteria (c-recommendations/c-algorithms/create-new-algorithm.md)
* To group criteria into a sequence: Create criteria sequences (c-recommendations/c-algorithms/create-criteria-sequence.md)
* To select a design: design (c-recommendations/c-design-overview/design-overview.md)
* To create a custom design: Create a design (c-recommendations/c-design-overview/create-design.md)
* To customize a design: Customize a design using Velocity (c-recommendations/c-design-overview/customizing-a-template.md)
* To select the collection and learn how to create one: Use a collection in an activity (c-recommendations/c-products/collections.md)
* To add front and back promotions: Add promotions (c-recommendations/t-create-recs-activity/adding-promotions.md)
* To build an ad hoc audience without creating a new audience: activity-only audience (c-target/creating-activity-only-audience.md)
* To build an ad hoc audience by combining audiences: multiple audiences can be combined (c-target/combining-multiple-audiences.md)
* For the activity settings and the rules for the activity name: Recommendations activity settings (c-recommendations/t-create-recs-activity/recs-activity-settings.md)
* For collisions between activities that deliver content to the same page: activity collisions (c-experiences/c-visual-experience-composer/activity-collisions.md)

**Personas:**

* **marketer:** Can create a Recommendations activity in the Target Visual Experience Composer (VEC) by specifying the activity URL and selecting Replace content > Recommendation on an element. Can select one or more criteria, a design and a collection, optionally add front and back promotions, and use Preview and Compose. Can review the flow diagram, change the audience, the collection, the control group percentage or the design, and set the activity name (required) and objective (optional). After saving, can use the Overview page, Reports and Collisions. The page states that Recommendations activities support only one modification or recommendation at a time, and that when multiple criteria are selected the traffic is split evenly between them. Where: "Create the activity and select the location".

**Onboarding:**

* **Level:** Intermediate
* **First minimal step:** From the Activities menu, select Create Activity > Recommendations, then specify the activity URL and select Create.
* **Success check:** Visitors who qualify for the recommendation see the recommended items in the specified area, and the VEC screen displays the recommendation design on the page. After saving, the Overview page displays a summary of the activity.
* **Next:** To add front and back promotions to the recommendations: Add promotions (c-recommendations/t-create-recs-activity/adding-promotions.md); To specify the activity settings and see the rules for the activity name: Recommendations activity settings (c-recommendations/t-create-recs-activity/recs-activity-settings.md)

+++

<!-- ai-section-version: 1 | source-hash: 6cdabbd1 -->
