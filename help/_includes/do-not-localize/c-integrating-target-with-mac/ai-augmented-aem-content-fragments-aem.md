---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** This page explains how to set up Adobe Experience Manager (AEM) Content Fragments and how to use them in Adobe Target activities to aid headless personalization and experimentation.

**Intents:**

* Understand what is required to use AEM Content Fragments in Target activities.
* Find where to read about exporting, designing, creating, curating, and publishing Content Fragments in AEM.
* Understand how Content Fragments are imported into Target.
* Find and filter Content Fragments on the Offers page and view their details.
* Insert a Content Fragment into an experience in the Form-Based Experience Composer.
* Use Target AI and ML functionality and recommendations with Content Fragments.

**Glossary:**

* **Content Fragments (CFs):** Content created in AEM that can be used in Target activities to aid headless personalization and experimentation. *(product-specific)*
* **JSON offer:** The form in which a Content Fragment is imported into Target. The "primary" version of the Content Fragment remains in AEM.
* **Offers page:** The page in Target where a Content Fragment displays after the preliminary tasks in AEM are performed.
* **HTML XFs, JSON XFs, Content Fragments:** The filters that distinguish the different offer types exported to Target in the list of offers.
* **View icon:** The icon you select, after you hover over a Content Fragment in the list of offers, to see additional information about it. The information includes the Name, Type, Offer ID, Offer path, and the last modifications.
* **View Full Details:** The option that shows the activities that reference the offer.
* **Change Content Fragment:** The option in the Form-Based Experience Composer that displays the Change a Content Fragment list.

**Guardrails:**

* A Content Fragment cannot be edited in Target.
* Content Fragments cannot be created using Adobe I/O. Create them using AEM.
* If a Content Fragment is updated in AEM, it must be published and exported to Target again so that Target can use the latest changes.
* Target currently looks for Content Fragments to import every ten minutes. The imported Content Fragment should be available in Target within ten minutes, but this time frame should shorten going forward.

**Prerequisites and permissions:**

* An Adobe Experience Manager as a Cloud Service customer account, so AEM as a Cloud Service must be used. The account representative can help ensure that the requirements to use this feature are met.
* Adobe Target Customer Care must be contacted to enable the integration and to obtain the authentication details.
* Preliminary steps must be performed in AEM to export Content Fragments to use in Target activities.

**Applicability:**

* Applies: Target activities created using the Form-Based Experience Composer.
* Does not apply: Target activities created using the Visual Experience Composer (VEC), because Content Fragments are exported as JSON in Target.
* Does not apply: Recommendations activities, in which Content Fragments are not supported.
* Applies: A/B Test activities, including Auto-Allocate and Auto-Target, and Experience Targeting (XT) activities, to use Content Fragments for recommendations.

**Terminology:**

* Canonical name: Content Fragments — Acronym: CF (plural CFs) — Content Fragment in the singular.
* Canonical name: Adobe Experience Manager — Acronym: AEM.
* Canonical name: Visual Experience Composer — Acronym: VEC.
* Canonical name: Experience Targeting — Acronym: XT.
* Do not confuse: "Form-Based Experience Composer" ≠ "Visual Experience Composer" (Content Fragments can be consumed only in the first).

**FAQ:**

* **Which composer can consume Content Fragments in Target activities?** The Form-Based Experience Composer only. They cannot be consumed in activities using the Visual Experience Composer (VEC).
* **Can a Content Fragment be edited in Target?** No. It is imported as a JSON offer and the "primary" version remains in AEM.
* **How long does an imported Content Fragment take to be available in Target?** Target currently looks for Content Fragments to import every ten minutes, so the fragment should be available within ten minutes.
* **What must be done when a Content Fragment is updated in AEM?** It must be published and exported to Target again so that Target can use the latest changes.
* **Can Content Fragments be used in Recommendations activities?** No. To use Content Fragments for recommendations, create an A/B Test activity or an Experience Targeting (XT) activity and include recommendations as an offer.
* **How do I tell Content Fragments from other exported offers?** Filter or search the list of offers by HTML XFs, JSON XFs, and Content Fragments.

**Related pages:**

* For the activity types and composers that support Experience Fragments and Content Fragments, and the two fragment types: AEM Experience Fragments and Content Fragments overview (c-integrating-target-with-mac/aem/aem-experience-and-content-fragments.md)
* For consuming Content Fragments in activities: Form-Based Experience Composer (c-experiences/form-experience-composer.md)
* For activities in which Content Fragments cannot be consumed: VEC (c-experiences/c-visual-experience-composer/visual-experience-composer.md)
* For using Target AI and ML functionality with an A/B Test activity: Auto-Allocate (c-activities/automated-traffic-allocation/automated-traffic-allocation.md)
* For using Target AI and ML functionality with an A/B Test activity: Auto-Target (c-activities/auto-target/auto-target-to-optimize.md)
* For using Content Fragments for recommendations: include recommendations as an offer (c-recommendations/recommendations-as-an-offer.md)

**Personas:**

* **marketer:** Can filter and search the list of offers by HTML XFs, JSON XFs and Content Fragments. Can hover over a Content Fragment and select the View icon to see its Name, Type, Offer ID and Offer path. Can select Change Content Fragment in the Form-Based Experience Composer, select a Content Fragment and select Save. The page states that Content Fragments cannot be consumed in activities created using the Visual Experience Composer. Where: "Consume Content Fragments in activities".
* **admin:** Can contact Adobe Target Customer Care to enable the integration and to obtain the authentication details, using an Adobe Experience Manager as a Cloud Service customer account. Can perform the preliminary export steps in AEM. The page states that Target currently looks for Content Fragments to import every ten minutes. Where: "Requirements".

**Onboarding:**

* **Level:** Intermediate
* **First minimal step:** Contact Adobe Target Customer Care to enable the integration and to obtain the authentication details.
* **Success check:** The Content Fragment displays on the Offers page in Target.
* **Previous:** To learn about the activity types and composers that support Experience Fragments and Content Fragments, and the two fragment types: AEM Experience Fragments and Content Fragments overview (c-integrating-target-with-mac/aem/aem-experience-and-content-fragments.md)
* **Next:** To insert a Content Fragment into an experience: Form-Based Experience Composer (c-experiences/form-experience-composer.md); To use Content Fragments for recommendations in an A/B Test or Experience Targeting activity: include recommendations as an offer (c-recommendations/recommendations-as-an-offer.md)

+++

<!-- ai-section-version: 1 | source-hash: 12d4cfe7 -->
