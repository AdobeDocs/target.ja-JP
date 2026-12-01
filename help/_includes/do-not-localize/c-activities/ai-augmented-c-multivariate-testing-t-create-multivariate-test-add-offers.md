---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** This page explains how to use the Visual Experience Composer (VEC) in Adobe Target to create the image offers and HTML offers that make up the combinations of a Multivariate Test (MVT).

**Intents:**

* Create image offers for a location of a Multivariate Test.
* Create HTML offers for a location of a Multivariate Test.
* Select the parent element of a selected object in the VEC with Expand Selection.

**Glossary:**

* **Multivariate Test (MVT):** a test in which every location contains several offers, and each combination of offers across the locations is one experience. *(product-specific)*
* **Visual Experience Composer (VEC):** the tool in Adobe Target used to create the offers to include in a Multivariate Test. *(product-specific)*
* **Image offers:** several image offers tested within a location to determine which image is most successful. Each image becomes a separate experience in that location.
* **HTML offers:** several HTML offers tested within a location to determine which offer is most successful. Each HTML offer becomes a separate experience in that location.
* **Expand Selection:** an option that selects the parent element in addition to the originally selected element when selecting objects on the page.

**Terminology:**

* Canonical name: Multivariate Test
* Acronym: MVT (Multivariate Test)
* Canonical name: Visual Experience Composer
* Acronym: VEC (Visual Experience Composer)

**FAQ:**

* **What does each combination in a Multivariate Test represent?** In a Multivariate Test (MVT), every location contains several offers, and each combination of offers across the locations is one experience.
* **What happens when I select several images in the Image Offer dialog box?** Each image becomes a separate experience in that location.
* **What happens when I create several HTML offers in a location?** Each HTML offer becomes a separate experience in that location.
* **What does Expand Selection do?** When you select objects on the page, you can click Expand Selection to select the parent element in addition to the originally selected element. When you select any parent element, all children of that element are automatically selected. You can expand the selection multiple times.
* **What else can I use to navigate elements?** You can also use the DOM path to navigate elements.

**Related pages:**

* For more information about using the VEC to create and edit offers: Visual Experience Composer options (c-experiences/c-visual-experience-composer/viztarget-options.md)
* To navigate elements when selecting objects on the page: DOM path (c-experiences/c-visual-experience-composer/viztarget-options.md)
* For recommendations on how many combinations to include and how to review them before you launch the test: Multivariate Test best practices (c-activities/c-multivariate-testing/best-practices.md)

**Personas:**

* **marketer:** Can create HTML offers for a location of a Multivariate Test in the Visual Experience Composer: select an HTML offer on the page, select Change HTML Offer, then select Create Offer and HTML Offer. Can name the offer, type or paste its code, select Create, repeat for additional HTML offers, and select Save. The page states that each HTML offer becomes a separate experience in that location. Where: "HTML offers".

**Onboarding:**

* **Level:** Intermediate
* **First minimal step:** Select an image on your page, then select Change Image Offer to start adding image offers to a location.
* **Success check:** After you select the images in the Image Offer dialog box and click Add, each image becomes a separate experience in that location.
* **Next:** Recommendations on how many combinations to include and how to review them before launch: Multivariate Test best practices (c-activities/c-multivariate-testing/best-practices.md)

+++

<!-- ai-section-version: 1 | source-hash: dc036758 -->
