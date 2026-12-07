---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** Explains how to set up Experience Fragments (XFs) created in Adobe Experience Manager (AEM) and how to use them in Target activities.

**Intents:**

* Identify what is required to use AEM Experience Fragments in Target.
* Set up AEM Experience Fragments for Target: integrate AEM with Target, create the Experience Fragment, configure AEM to share it with Target, then publish and export it.
* Understand how Experience Fragments are imported into Target and how they are displayed in the list of offers.
* Use Experience Fragments in Target activities with the Visual Experience Composer (VEC) or the Form-Based Experience Composer.
* Choose between HTML and JSON Experience Fragments depending on the composer.
* Prepare an Experience Fragment exported to Target so that it does not carry clientlibs or extraneous HTML.

**Glossary:**

* **Experience Fragments (XFs):** Content created in Adobe Experience Manager (AEM) that can be used in Target activities to aid optimization and personalization. *(product-specific)*
* **Primary version:** The version of the Experience Fragment that remains in AEM after it is imported into Target as an HTML or JSON offer.
* **HTML XFs / JSON XFs:** The two Experience Fragment types exported to Target; the list of offers can be filtered and searched by these two values. *(product-specific)*
* **Offers page:** The Target page on which the Experience Fragment is displayed after the setup tasks are performed.
* **Replace Content > Experience Fragment:** The VEC option used to insert an Experience Fragment at a location on the page. *(product-specific)*
* **Change Experience Fragment:** The Form-Based Experience Composer option, found under the More Details icon, used to insert an Experience Fragment. *(product-specific)*
* **Cloud Service Configuration:** The drop-down list on the Cloud Services tab of the AEM Properties of an Experience Fragment or its containing folder, where Adobe Target is selected. *(product-specific)*

**Guardrails:**

* Target currently looks for Experience Fragments to import every ten minutes; an imported Experience Fragment should be available in Target within ten minutes.
* An Experience Fragment cannot be edited in Target.
* Experience Fragments cannot be created using Adobe Developer; they are created using AEM.
* If an Experience Fragment is updated in AEM, it must be published and exported to Target again so that Target can use the latest changes.
* The Replace Content option is not available for images in the VEC; to use it with an image, select the container element that contains the image.

**Prerequisites and permissions:**

* An Adobe Experience Manager (AEM) customer account.
* The Experience Fragments functionality must be provisioned within Target.
* Adobe Experience Manager as a Cloud Service or Adobe Experience Manager 6.5 (or later).
* An Adobe Target Standard or Adobe Target Premium account.
* The steps to configure AEM to share the Experience Fragment assume that someone in the organization has created the Adobe Target configuration.

**Applicability:**

* VEC-based activities: applies to HTML Experience Fragments only; JSON Experience Fragments exported in Target cannot be used.
* Activities created using the Form-Based Experience Composer: Experience Fragments can be used, including JSON Experience Fragments.
* Recommendations activities: does not apply; Experience Fragments are not supported. To use Experience Fragments for recommendations, create an A/B Test activity (including Auto-Allocate and Auto-Target) or an Experience Targeting (XT) activity and include recommendations as an offer.

**Terminology:**

* Canonical name: Experience Fragments — Acronym: XF (plural XFs).
* Canonical name: Adobe Experience Manager — Acronym: AEM.
* Canonical name: Visual Experience Composer — Acronym: VEC.
* Canonical name: Experience Targeting — Acronym: XT.
* Canonical name: Automated Personalization — Acronym: AP.
* Canonical name: Adobe Target — Acronym: AT; short form: Target.
* Do not confuse: "HTML XFs" ≠ "JSON XFs" (two exported types with different composer support).
* Do not confuse: "Experience Fragments" ≠ "Content Fragments" (two fragment types; the page links to an overview for the comparison).

**FAQ:**

* **Where are Experience Fragments created?** In AEM; they cannot be created using Adobe Developer.
* **Can an Experience Fragment be edited in Target?** No. It is imported as an HTML or JSON offer, and the "primary" version remains in AEM.
* **How long does an exported Experience Fragment take to appear in Target?** Target currently looks for Experience Fragments to import every ten minutes, so the imported Experience Fragment should be available within ten minutes.
* **What happens when an Experience Fragment is updated in AEM?** It must be published and exported to Target again so that Target can use the latest changes.
* **Which composers support Experience Fragments?** The Visual Experience Composer (HTML Experience Fragments only) and the Form-Based Experience Composer.
* **How can the AI and ML functionality of Target be used with Experience Fragments?** Select Auto-Allocate or Auto-Target while creating an activity.

**Best practices:**

* Ensure that the Experience Fragment is a small piece of HTML and not a full HTML page with HTML, HEAD, BODY, and so forth, because entire HTML pages that wrap the Experience Fragment sometimes cause problems.

**Related pages:**

* For the activity types and composers that support Experience Fragments and Content Fragments, and for the two fragment types: AEM Experience Fragments and Content Fragments overview (c-integrating-target-with-mac/aem/aem-experience-and-content-fragments.md)
* To consume Experience Fragments in an activity with the VEC: Visual Experience Composer (c-experiences/c-visual-experience-composer/visual-experience-composer.md)
* To consume Experience Fragments in an activity with the Form-Based Experience Composer, including JSON Experience Fragments: Form-Based Experience Composer (c-experiences/form-experience-composer.md)
* To finish configuring an A/B Test activity: Create an A/B Test (c-activities/t-test-ab/t-test-create-ab/test-create-ab.md)
* To finish configuring an Auto-Allocate activity: Auto-Allocate (c-activities/automated-traffic-allocation/automated-traffic-allocation.md)
* To finish configuring an Auto-Target activity: Auto-Target (c-activities/auto-target/auto-target-to-optimize.md)
* To finish configuring an Automated Personalization activity: Creating an Automated Personalization Activity (c-activities/t-automated-personalization/create-ap-activity.md)
* To finish configuring an Experience Targeting activity: Create an Experience Targeting Activity (c-activities/t-experience-target/t-xt-create/xt-create.md)
* To use recommendations with Experience Fragments, in an A/B Test or XT activity: Recommendations as an offer (c-recommendations/recommendations-as-an-offer.md)

**Personas:**

* **marketer:** Can use Experience Fragments in Target activities with the Visual Experience Composer (VEC) by selecting Replace Content > Experience Fragment, selecting the fragment and selecting Add. Can use the Form-Based Experience Composer by selecting Change Experience Fragment under the More Details icon. Can filter and search the list of offers by HTML XFs and JSON XFs, and select View Full Details to see the activities that reference an offer. The page states that only HTML Experience Fragments are supported in VEC-based activities and that Experience Fragments are not supported in Recommendations activities. Where: "Consume Experience Fragments in activities".
* **admin:** Can set up Experience Fragments for Target by integrating AEM with Target, creating the Experience Fragment, and configuring AEM to share it through Properties, Cloud Services, Cloud Service Configuration and Adobe Target. Can then publish and export it. Can contact Adobe Target Customer Care to enable the integration and obtain the authentication details. The page states that the Experience Fragments functionality must be provisioned within Target. The page states that AEM as a Cloud Service or AEM 6.5 (or later) must be used. The page states that Target looks for Experience Fragments to import every ten minutes. Where: "Requirements".

**Onboarding:**

* **Level:** Intermediate
* **First minimal step:** Contact Adobe Target Customer Care to enable the integration and to obtain the authentication details.
* **Success check:** After the setup tasks are performed, the Experience Fragment displays on the Offers page in Target, and the imported Experience Fragment should be available within ten minutes.
* **Previous:** To learn about the activity types and the composers that support Experience Fragments and Content Fragments, and about the two fragment types: AEM Experience Fragments and Content Fragments overview (c-integrating-target-with-mac/aem/aem-experience-and-content-fragments.md)
* **Next:** To consume Experience Fragments in an activity with the VEC: Visual Experience Composer (c-experiences/c-visual-experience-composer/visual-experience-composer.md); To consume Experience Fragments in an activity with the Form-Based Experience Composer: Form-Based Experience Composer (c-experiences/form-experience-composer.md)

+++

<!-- ai-section-version: 1 | source-hash: afad0af0 -->
