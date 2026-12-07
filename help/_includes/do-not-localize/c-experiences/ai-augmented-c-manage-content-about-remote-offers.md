---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** This page explains how to create remote offers that deliver content hosted outside of Target, how to choose between cached and dynamic remote offers, and how to use them in activities.

**Intents:**

* Create a remote offer from the Code Offers page.
* Create a remote offer in the Form-Based Experience Composer.
* Choose between the Onsite Cached and Onsite Dynamic URL types.
* Understand how dynamic remote offers work.
* Use a remote offer in an activity with the Form-Based Experience Composer.

**Glossary:**

* **Remote offer** *(product-specific)*: An offer that holds content hosted outside of Adobe Target, for example in a content management system (CMS) or in another system. Target references this content and delivers it to websites.
* **Onsite Cached** *(product-specific)*: URL type for which the content of the remote offer is served from Target. Every two hours, Target fetches the content at the remote URL and stores it inside Target. A user logged in to Target cannot change the content: changing it requires logging in to the CMS or other system. The offer URL is absolute or relative.
* **Onsite Dynamic** *(product-specific)*: URL type for which the remote offer is served from the CMS or other system rather than from Target. The offer calls the system that hosts the content, and specific information can be passed in that call, so the returned offer can be different for each user. The offer URL is relative. Select Add Parameter to add one or more Target requests or request parameters.
* **Remote offer selection matrix** *(product-specific)*: Table on the page that compares Onsite Cached and Onsite Dynamic remote offers to help choose a type. It compares updates on each visitor request, content updates, load time, whether JavaScript is visible on the page, whether offers can include JavaScript, offer URL, and requesting computer.
* **Form-Based Experience Composer** *(product-specific)*: A non-visual interface for creating experiences and offers, used to apply remote offers.

**Guardrails:**

* Remote offers cannot be created or applied in the Visual Experience Composer (VEC). The page explains that content is injected in the Target request locations, which are most likely not appropriate for a global Target request.

**Applicability:**

* Remote offers are supported in A/B activities, Experience Targeting (XT) activities, and form-based workflows.

**Terminology:**

* Canonical name: Remote offer.
* Canonical name: Adobe Target — Acronym: AT — variants: Target.
* Acronyms used on the page: CMS (content management system), VEC (Visual Experience Composer), XT (Experience Targeting), AP (Automated Personalization), MVT (Multivariate Testing).

**FAQ:**

* **Where can a remote offer be created?** On the Offers > Code Offers page or in the Form-Based Experience Composer.
* **Can a remote offer be created or applied in the Visual Experience Composer?** No. Remote offers cannot be created or applied in the VEC.
* **How often does Target fetch the content of an Onsite Cached remote offer?** Every two hours, Target fetches the content at the remote URL and stores it inside Target.
* **What URL types can a remote offer have?** Onsite Cached or Onsite Dynamic.
* **Which type of URL does an Onsite Dynamic remote offer accept?** A relative URL, according to the remote offer selection matrix.

**Examples:**

* Examples of remote offers: different versions of cross-sells, dynamic shopping cart messages, forms, calculators, interest rate updates, emails, kiosks, and voice assistants.
* Onsite Dynamic: when a user logs in to a credit card website with an experience that includes a dynamic remote offer, parameters with the account information of the user can be passed into the URL. The website can then provide user-specific information, such as the account balance.

**Best practices:**

* Recommendation: for a test that involves data generated dynamically by the server, the Onsite Dynamic option might be the right choice.
* Recommendation: to test only the appearance of existing remote offer content, use the Visual Experience Composer to change the look and feel of the content returned from the content management system.

**Related pages:**

* Creating or editing an activity, and creating a remote offer while building an activity: Form-Based Experience Composer (c-experiences/form-experience-composer.md)
* Selecting the workspace for a Target Premium account when creating a remote offer: workspace (administrating-target/c-user-management/property-channel/properties-overview.md)

**Personas:**

* **marketer:** Can create a remote offer from the Offers > Code Offers page or in the Form-Based Experience Composer, choosing Onsite Cached or Onsite Dynamic and entering the remote URL. Can apply it with Change Remote Offer in A/B Tests and Experience Targeting activities. The page states that remote offers cannot currently be applied in the Visual Experience Composer (VEC). Where: "Create remote offers".
* **developer:** Can choose between Onsite Cached and Onsite Dynamic using the remote offer selection matrix. Onsite Cached accepts an absolute or relative URL, and Target fetches its content every two hours. Onsite Dynamic uses a relative URL and can pass Target requests or request parameters through Add Parameter. The mboxCreate call includes the parameters needed to render the dynamic content. Where: "How dynamic remote offers work".

**Onboarding:**

* **Level:** Intermediate
* **First minimal step:** Select Offers, then the Code Offers tab, then select Create Offer > Remote Offer.
* **Next:** To apply a remote offer in an activity, create or edit the activity in the Form-Based Experience Composer: Form-Based Experience Composer (c-experiences/form-experience-composer.md)

+++

<!-- ai-section-version: 1 | source-hash: 0e8b491b -->
