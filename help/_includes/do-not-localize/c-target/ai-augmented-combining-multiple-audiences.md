---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** Combine multiple audiences on the fly to create an ad hoc audience, add exclusions, and open the Add Audience page from an activity.

**Intents:**

* Combine multiple audiences (including Adobe Experience Cloud, Adobe Experience Platform and Target audiences) into an ad hoc audience.
* Add an audience to a section as a level 2 building block.
* Add an exclusion to a rule.
* Exclude an audience from a rule.
* Open the Add Audience page while creating an activity, for use in metric targeting, for use in reporting, or while editing an activity.

**Glossary:**

* **Ad hoc audience:** An audience created by combining multiple audiences on the fly. It is not stored in the Audiences library. *(product-specific)*
* **Combine Multiple Audiences:** The option in the top-right corner of the Add Audience page that you click to combine audiences. *(product-specific)*
* **Adobe Experience Platform source:** Available to all Target customers using the Adobe Experience Platform Web SDK. Audiences available from Adobe Experience Platform can be used as is or combined with existing audiences. *(product-specific)*

**Guardrails:**

* Up to 20 audiences can be combined using AND and OR operators.
* The operator (AND or OR) must remain the same as audiences are combined. Operators cannot be mixed.
* Be careful to avoid creating rules that exclude all potential audience members.

**Terminology:**

* Canonical name: ad hoc audience (also written "ad hoc combined audience" and "combined audience" on the page)
* Acronym: AEP (Adobe Experience Platform)
* Do not confuse: "Exclude" (adds an exclusion to a rule) ≠ "Exclusion" > "Exclude this Audience" (excludes an audience from a rule).
* Do not confuse: an ad hoc audience (not stored in the Audiences library) ≠ an audience stored in the Audiences library.

**FAQ:**

* **Can I combine multiple audiences to create a new audience?** Yes. Combine audiences on the Add Audience page to create an ad hoc audience that is not stored in the Audiences library.
* **How many audiences can I combine?** Up to 20 audiences, using AND and OR operators.
* **Do I have to create a third audience in the Audiences library to combine two audiences?** Not necessarily. Instead of creating a third audience and storing it in the Audiences library, the audiences can be combined during activity creation or while editing an existing activity.
* **Can I mix the AND and OR operators?** No. The operator must remain the same as audiences are combined.
* **Can I exclude an audience from a rule?** Yes. Click Exclusion > Exclude this Audience. To add an exclusion to a rule, click Exclude.
* **Can I use Adobe Experience Platform audiences?** The page states that audiences available from Adobe Experience Platform can be used as is or combined with existing audiences.

**Examples:**

* A "New Visitors" audience and a "Chrome Users" audience can be combined for a specific activity to target new visitors using Chrome browsers.
* All loyalty customers can be targeted by including a specific Audience Manager audience for loyalty status and combining it with a Target audience made up of people who signed up for the loyalty program during the current session.
* To include Safari users in a combined audience, search for and drag the "Safari Browser" audience into the "Firefox Browser" box on the right side. The operator between the two browser-type audiences is "AND". Change it to "OR" to create a new combined audience for new visitors using either Firefox or Safari.
* To exclude United States visitors from new visitors, drag the Market: United States audience into the box.
* A combined audience can include all new visitors to the site, excluding those using Firefox. This is easier and quicker than creating a combined audience that explicitly includes multiple browsers (Safari, Chrome and Internet Explorer) but does not include Firefox.

**Related pages:**

* To use Adobe Experience Platform audiences as is or combined with existing audiences: Use audiences from Adobe Experience Platform (c-target/c-audiences/audiences.md)

**Personas:**

* **marketer:** Can combine multiple audiences, including Adobe Experience Cloud, Adobe Experience Platform and Target audiences, on the fly into an ad hoc audience that is not stored in the Audiences library. Can select Combine Multiple Audiences on the Add Audience page, drag and drop audiences, name the combined audience and select Done. Can add an audience to a section as a level 2 building block and change the And drop-down list to OR. Can add an exclusion to a rule with Exclude, or exclude an audience with Exclusion > Exclude this Audience. Can open the Add Audience page while creating an activity, for metric targeting, for reporting, or while editing an activity. The page states that up to 20 audiences can be combined using AND and OR operators, and that the operators cannot be mixed. Where: "Combine audiences".

**Onboarding:**

* **Level:** Intermediate
* **First minimal step:** On the Add Audience page, select Combine Multiple Audiences in the top-right corner.
* **Success check:** The combined audience has the descriptive name you provided when you selected Done, and it is not stored in the Audiences library.
* **Next:** To use Adobe Experience Platform audiences as is or combined with existing audiences: Use audiences from Adobe Experience Platform (c-target/c-audiences/audiences.md)

+++

<!-- ai-section-version: 1 | source-hash: 48863d5c -->
