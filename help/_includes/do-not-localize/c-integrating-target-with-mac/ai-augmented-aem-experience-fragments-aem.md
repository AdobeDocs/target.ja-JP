---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** Experience Fragments (XFs) created in Adobe Experience Manager (AEM) can be used in Target activities to aid optimization and personalization.

**Intents:**

* Set up Experience Fragments created in AEM so that they can be used in Target.
* Consume Experience Fragments in Target activities using the Visual Experience Composer (VEC).
* Consume Experience Fragments in Target activities using the Form-Based Experience Composer.
* Filter and search by HTML XFs and JSON XFs to distinguish the Experience Fragment types exported to Target.
* Use Experience Fragments for recommendations through an A/B Test or Experience Targeting (XT) activity.

**Glossary:**

* **Experience Fragments (XFs):** content created in AEM and used in Target activities. *(product-specific)*
* **HTML XFs** and **JSON XFs:** the filters in Target to distinguish between the Experience Fragment types exported to Target. *(product-specific)*

**Guardrails:**

* You cannot edit an Experience Fragment in Target; the Experience Fragment "primary" version remains in AEM.
* You cannot create Experience Fragments using Adobe Developer; create them using AEM.
* If you update an Experience Fragment in AEM, it must be published and exported to Target again so that Target can use the latest changes.
* Experience Fragments exported as JSON in Target cannot be used in activities created using the VEC; only HTML Experience Fragments are supported in VEC-based activities. JSON Experience Fragments can be used in activities created using the Form-based experience composer.
* In the VEC, the Replace Content option is not available for images; to use this option with an image, click the container element that contains the desired image.

**Prerequisites and permissions:**

* You must be provisioned with the Experience Fragments functionality within Target.
* You must be using AEM as a Cloud Service or AEM 6.4 (or later). AEM 6.3 and 6.4 have reached end-of-life and are no longer supported (except for customers who purchased extended support).
* You need an Adobe Target Standard or Adobe Target Premium account.
* Contact Adobe Target Customer Care to enable the integration and to provide you with authentication details.
* Configuring AEM to share the Experience Fragment with Target assumes that someone in your organization has created the Adobe Target configuration.

**Applicability:**

* Experience Fragments and Content Fragments are available for these activity types: A/B Test, Auto-Allocate, Auto-Target, Automated Personalization (AP), Experience Targeting (XT).
* Experience Fragments and Content Fragments are not available for these activity types: Multivariate Test (MVT), Recommendations.

**Terminology:**

* Canonical name: Experience Fragments
* Acronym: XFs (Experience Fragments)
* Acronym: AEM (Adobe Experience Manager)
* Acronym: VEC (Visual Experience Composer)
* Acronym: AP (Automated Personalization)
* Acronym: XT (Experience Targeting)
* Acronym: MVT (Multivariate Test)

**FAQ:**

* **Which activity types can use Experience Fragments?** Experience Fragments and Content Fragments are available for A/B Test, Auto-Allocate, Auto-Target, Automated Personalization (AP) and Experience Targeting (XT) activities, and are not available for Multivariate Test (MVT) and Recommendations activities.
* **Where does an Experience Fragment display in Target after it is exported from AEM?** The Experience Fragment displays on the Offers page in Target.
* **How often does Target import Experience Fragments?** Target currently looks for Experience Fragments to import every ten minutes, and the imported Experience Fragment should be available in Target within ten minutes.
* **In which format is an Experience Fragment imported into Target?** The Experience Fragment is imported into Target as an HTML or JSON offer.
* **Which composers can consume Experience Fragments in Target activities?** You can consume Experience Fragments in Target activities using the Visual Experience Composer (VEC) and the Form-Based Experience Composer.
* **How can I use the Target AI and ML functionality with Experience Fragments?** To fully use the Target AI and ML functionality, you can select Auto-Allocate or Auto-Target while creating an activity.

**Troubleshooting:**

* Symptom: entire HTML pages wrap the Experience Fragment and cause problems. Context: when using Experience Fragment offers with Target on a page delivered by AEM, the targeted page already contains the necessary Client Libraries, and extraneous HTML elements in the offer are not necessary. Fix: ensure that the Experience Fragment is a small piece of HTML and not a full HTML page with HTML, HEAD, BODY, and so forth.

**Related pages:**

* More information about AEM Experience Fragments and Content Fragments: AEM Experience Fragments and Content Fragments overview (c-integrating-target-with-mac/aem/aem-experience-and-content-fragments.md)
* Consuming Experience Fragments in Target activities: Visual Experience Composer (c-experiences/c-visual-experience-composer/visual-experience-composer.md)
* Consuming Experience Fragments in Target activities, including JSON Experience Fragments: Form-Based Experience Composer (c-experiences/form-experience-composer.md)
* Configuring an A/B Test activity: Create an A/B Test (c-activities/t-test-ab/t-test-create-ab/test-create-ab.md)
* Configuring an Auto-Allocate activity: Auto-Allocate (c-activities/automated-traffic-allocation/automated-traffic-allocation.md)
* Configuring an Auto-Target activity: Auto-Target (c-activities/auto-target/auto-target-to-optimize.md)
* Configuring an Automated Personalization (AP) activity: Creating an Automated Personalization Activity (c-activities/t-automated-personalization/create-ap-activity.md)
* Configuring an Experience Targeting (XT) activity: Create an Experience Targeting Activity (c-activities/t-experience-target/t-xt-create/xt-create.md)
* Using recommendations in an A/B Test or XT activity: Recommendations as an offer (c-recommendations/recommendations-as-an-offer.md)

**Personas:**

* **marketer:** Can consume Experience Fragments in Target activities using the Visual Experience Composer (VEC) and the Form-Based Experience Composer. Can filter and search by HTML XFs and JSON XFs to distinguish the Experience Fragment types exported to Target. Can use Experience Fragments for recommendations through an A/B Test or Experience Targeting (XT) activity. Where: "Intents".
* **admin:** Can set up Experience Fragments for Target by following the prerequisites. The page states that you must be provisioned with the Experience Fragments functionality within Target, and that you must be using AEM as a Cloud Service or AEM 6.4 (or later) and an Adobe Target Standard or Adobe Target Premium account. The page instructs you to contact Adobe Target Customer Care to enable the integration and to provide you with authentication details. Where: "Prerequisites and permissions".

**Onboarding:**

* **Level:** Intermediate
* **First minimal step:** Integrate AEM with Target by following the documentation for your AEM version, once you are provisioned with the Experience Fragments functionality within Target.
* **Success check:** After you integrate AEM with Target, create the Experience Fragment, configure AEM to share it with Target, and publish and export it, the Experience Fragment displays on the Offers page in Target; it should be available within ten minutes.
* **Next:** Finish configuring an A/B Test activity after adding the fragment: Create an A/B Test (c-activities/t-test-ab/t-test-create-ab/test-create-ab.md); Finish configuring an Experience Targeting activity after adding the fragment: Create an Experience Targeting Activity (c-activities/t-experience-target/t-xt-create/xt-create.md)

+++

<!-- ai-section-version: 1 | source-hash: 0953433f -->
