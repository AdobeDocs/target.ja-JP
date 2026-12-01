---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** Content Fragments (CFs) created in Adobe Experience Manager (AEM) can be used in Target activities, through the Form-Based Experience Composer only, to aid headless personalization and experimentation.

**Intents:**

* Understand which activity types support Experience Fragments and Content Fragments in Target.
* Know which requirements apply before using AEM Content Fragments in Target.
* Consume a Content Fragment in a Target activity with the Form-Based Experience Composer.
* Know which actions are not possible with Content Fragments in Target.

**Glossary:**

* **Content Fragment** *(product-specific)*: Content created in AEM and imported into Target as a JSON offer. Its "primary" version remains in AEM.
* **Choose a Content Fragment**: The list displayed after you select Change Content Fragment in the Form-Based Experience Composer. It shows the content created in AEM that is now natively available from within Target.

**Guardrails:**

* You cannot edit a Content Fragment in Target.
* You cannot create Content Fragments using Adobe I/O. Create them using AEM.
* If you update your Content Fragment in AEM, it must be published and exported to Target again so Target can use the latest changes.
* Target currently looks for Content Fragments to import every ten minutes. The imported Content Fragment should be available in Target within ten minutes, but this time frame should shorten going forward.

**Prerequisites and permissions:**

* You must be using AEM as a Cloud Service (Adobe Experience Manager as a Cloud Service customer).
* Contact Adobe Target Customer Care to enable the integration and to provide you with authentication details.
* To export Content Fragments to use in Target activities, you must perform some preliminary steps in AEM.

**Applicability:**

* Experience Fragments and Content Fragments are available for these activity types: A/B Test, Auto-Allocate, Auto-Target, Automated Personalization (AP), Experience Targeting (XT).
* Experience Fragments and Content Fragments are not available for these activity types: Multivariate Test (MVT), Recommendations.
* Content Fragments can be consumed in Target activities using the Form-Based Experience Composer only. They cannot be consumed in activities created using the Visual Experience Composer (VEC). Content Fragments are exported as JSON in Target.

**Terminology:**

* Canonical name: Content Fragment
* Acronym: CF (Content Fragments)
* Acronym: AEM (Adobe Experience Manager)
* Acronym: AP (Automated Personalization)
* Acronym: XT (Experience Targeting)
* Acronym: MVT (Multivariate Test)
* Acronym: VEC (Visual Experience Composer)

**FAQ:**

* **Which activity types support Content Fragments?** Experience Fragments and Content Fragments are available for A/B Test, Auto-Allocate, Auto-Target, Automated Personalization (AP) and Experience Targeting (XT) activities. They are not available for Multivariate Test (MVT) and Recommendations activities.
* **Can I consume Content Fragments with the Visual Experience Composer (VEC)?** No. You can consume Content Fragments in Target activities using the Form-Based Experience Composer only.
* **Can I edit a Content Fragment in Target?** No. The Content Fragment is imported into Target as a JSON offer, and its "primary" version remains in AEM.
* **How can I use Content Fragments for recommendations?** Content Fragments are not supported in Recommendations activities. To use Content Fragments for recommendations, you can create an A/B Test activity (including Auto-Allocate and Auto-Target) or an Experience Targeting (XT) activity and include recommendations as an offer.
* **How can I distinguish the offer types exported to Target?** You can filter and search by HTML XFs, JSON XFs, and Content Fragments.

**Related pages:**

* For an overview of AEM Experience Fragments and Content Fragments: AEM Experience Fragments and Content Fragments overview (c-integrating-target-with-mac/aem/aem-experience-and-content-fragments.md)
* To consume Content Fragments in Target activities: Form-Based Experience Composer (c-experiences/form-experience-composer.md)
* Activities where Content Fragments cannot be consumed: Visual Experience Composer (c-experiences/c-visual-experience-composer/visual-experience-composer.md)
* Activity type for which Experience Fragments and Content Fragments are available: A/B Test (c-activities/t-test-ab/test-ab.md)
* Activity type for which Experience Fragments and Content Fragments are available: Auto-Allocate (c-activities/automated-traffic-allocation/automated-traffic-allocation.md)
* Activity type for which Experience Fragments and Content Fragments are available: Auto-Target (c-activities/auto-target/auto-target-to-optimize.md)
* Activity type for which Experience Fragments and Content Fragments are available: Automated Personalization (AP) (c-activities/t-automated-personalization/automated-personalization.md)
* Activity type for which Experience Fragments and Content Fragments are available: Experience Targeting (XT) (c-activities/t-experience-target/experience-target.md)
* Activity type for which Experience Fragments and Content Fragments are not available: Multivariate Test (MVT) (c-activities/c-multivariate-testing/multivariate-testing.md)
* Activity type for which Experience Fragments and Content Fragments are not available: Recommendations (c-recommendations/recommendations.md)
* To use Content Fragments for recommendations in an A/B Test or XT activity: include recommendations as an offer (c-recommendations/recommendations-as-an-offer.md)

**Personas:**

* **marketer:** Can consume Content Fragments in Target activities using the Form-Based Experience Composer only, and can filter and search by HTML XFs, JSON XFs, and Content Fragments to distinguish the offer types exported to Target. To use Content Fragments for recommendations, can create an A/B Test activity (including Auto-Allocate and Auto-Target) or an Experience Targeting (XT) activity and include recommendations as an offer. Where: "FAQ".
* **admin:** Can contact Adobe Target Customer Care to enable the integration and to provide you with authentication details, and can perform the preliminary steps in AEM needed to export Content Fragments to use in Target activities. The page states that you must be using AEM as a Cloud Service. Where: "Prerequisites and permissions".

**Onboarding:**

* **Level:** Intermediate
* **First minimal step:** In Target, while creating or editing an experience in the Form-Based Experience Composer, select the location on the page where you want to insert AEM content, then select Change Content Fragment.
* **Success check:** The Choose a Content Fragment list displays the content created in AEM that is now natively available from within Target.
* **Previous:** Learn more about AEM Content Fragments and Experience Fragments: AEM Experience Fragments and Content Fragments overview (c-integrating-target-with-mac/aem/aem-experience-and-content-fragments.md)

+++

<!-- ai-section-version: 1 | source-hash: feb6c31e -->
