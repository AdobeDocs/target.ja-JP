---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** Use the Visual Experience Composer (VEC) to add and design an experience in an A/B activity, and to rename, redirect, duplicate, or delete it.

**Intents:**

* Add an experience to an A/B activity and change the page for that experience.
* Rename an experience.
* Redirect an experience to a URL, with the option to include the current query parameters.
* Duplicate an experience in an A/B test to make minor changes without recreating it.
* Delete an experience.

**Glossary:**

* **Visual Experience Composer (VEC)** *(product-specific)*: Adobe Target visual interface for adding and editing the experiences on your page.
* **Experience A** *(product-specific)*: The control experience. After you create a new activity, the VEC displays two tabs on the left side: Experience A and Experience B.

**Guardrails:**

* When you name or rename an experience, the following characters are not allowed: `/` (forward slash), `?` (question mark), `#` (number sign), `:` (colon), `=` (equals to), `+` (plus), `-` (minus), `@` (at sign).
* If you deliver an image from a source other than your main page (such as an image hosted on `akamai.net` and delivered on `example.com`), that image does not display in the thumbnail of the page shown in the flow diagram.

**Terminology:**

* Canonical name: Visual Experience Composer
* Acronym: VEC (Visual Experience Composer)

**FAQ:**

* **How many experiences can I add to an A/B test?** You can add multiple experiences to the test.
* **Which experience is the control experience?** Experience A is the control experience.
* **Which characters are not allowed when I name or rename an experience?** The forward slash, question mark, number sign, colon, equals to, plus, minus, and at sign characters are not allowed.
* **How do I copy an experience in an A/B test?** In the Experiences pane, click the More icon next to the experience, then click Duplicate, so you can make minor changes to it without having to recreate the experience.
* **Can I modify a Target request created with Target Classic in the VEC?** Yes. If you created a Target request on the page using Target Classic (formerly Test&Target), that request appears as an element that shows the request name, and it can be modified like any other element.

**Related pages:**

* For additional detail about experiences: Experiences (c-experiences/experiences.md)
* For a list of actions that can be performed on an element on the displayed page to change the experience: Visual Experience Composer Options (c-experiences/c-visual-experience-composer/viztarget-options.md)
* To send visitors of an experience to another URL: Redirect to URL (c-experiences/c-visual-experience-composer/redirect-offer.md)

**Personas:**

* **marketer:** Can add multiple experiences to an A/B test, where Experience A is the control experience. Can duplicate an experience with the More icon and Duplicate in the Experiences pane, so minor changes do not require recreating it. Can modify a Target request created with Target Classic like any other element. The page states that the forward slash, question mark, number sign, colon, equals to, plus, minus, and at sign characters are not allowed when naming or renaming an experience. Where: "FAQ".

**Onboarding:**

* **Level:** Beginner, Intermediate
* **First minimal step:** From the Experiences page in the VEC, select the Add icon at the top of the Experiences pane.
* **Next:** To see the actions available on an element to change the experience: Visual Experience Composer Options (c-experiences/c-visual-experience-composer/viztarget-options.md); To send visitors of an experience to another URL: Redirect to URL (c-experiences/c-visual-experience-composer/redirect-offer.md)

+++

<!-- ai-section-version: 1 | source-hash: 793f0d07 -->
