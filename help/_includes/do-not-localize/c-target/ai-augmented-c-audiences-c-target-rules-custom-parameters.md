---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** Explains how to create an Adobe Target audience based on custom parameters (mbox parameters) and what to consider when targeting them.

**Intents:**

* Understand that custom parameters are mbox parameters in Adobe Target and where they appear for use in audiences.
* Create an audience based on the value of an mbox parameter, regardless of which mbox passes it.
* Select a parameter by name, or filter the parameter list on a known mbox.
* Choose an evaluator to compare values or to check whether a parameter or its value exists.
* Find the parameter name in the Rules section of the audience definition details pop-up card.
* Know which mbox parameters are not evaluated for targeting.

**Glossary:**

* **Custom parameters** *(product-specific)*: mbox parameters in Adobe Target. Any mbox parameters passed to mboxes, or passed with the `targetPageParams` function, appear in the Custom category for use in audiences.
* **Custom category** *(product-specific)*: the category in which mbox parameters appear for use in audiences. You drag and drop Custom into the audience builder pane to select a parameter.
* **`targetPageParams`** *(product-specific)*: a function with which mbox parameters can be passed.
* **`mboxParameter`** *(product-specific)*: when you create a custom audience based on an mbox parameter, `mboxParameter` no longer prompts for `mboxName`.
* **`mboxName`** *(product-specific)*: the mbox name. It is now optional, which makes it possible to use parameters from multiple mboxes or to reference a parameter that has not yet been recorded on the edge.
* **Filter by** *(product-specific)*: a drop-down list used to filter parameters on a known mbox passing the desired parameter.

**Guardrails:**

* With either selection method (selecting or typing a parameter name, or using Filter by), there is no link between the mbox and the parameter. The audience works based on the parameter across all mboxes that pass that parameter.
* The mbox selected from the Filter By drop-down list is not saved on activity creation. This option only filters the parameters based on the selected mbox.
* If an existing audience is edited, the filtering criteria displays with the mbox name that was supplied during creation.
* The audience definition details pop-up card shows the parameter name in the Rules section. There is no reference to the mbox used for filtering.
* For custom audiences created before the Target 18.5.1 release (May 22, 2018), mbox names do not display in the definition pop-up card of the audience. Saving the custom audience again shows the mbox name in the card.
* Audiences and activities are evaluated for a specific mbox. For example, if the global mbox passes a certain parameter, but the regional mbox does not, the activity or audience targeting that parameter is not qualified for on the regional mbox.
* Targeting is not evaluated on internal mbox parameters, such as mboxPC, mboxSession, mbox3rdPartyId, mboxMCSDID, mboxMCAVID, mboxMCGVID, mboxCount, mboxId and mboxVersion.

**Terminology:**

* Canonical name: Adobe Target — Acronym: AT — variants: Target.
* Canonical name: custom parameters — variants: mbox parameters.
* Evaluators for comparing values: Contains (case insensitive), Does not contain (case insensitive), Equals, Does not equal, Is greater than, Is greater than or equal to, Is less than, Is less than or equal to, Start with, Ends with.
* Evaluators for checking whether a parameter or its value exists: Parameter is present, Parameter is not present, Parameter value is present, Parameter value is not present, Parameter or value is not present.

**FAQ:**

* **Where do custom parameters appear for use in audiences?** Any mbox parameters passed to mboxes, or passed with the `targetPageParams` function, appear in the Custom category.
* **Is the mbox name required when I create an audience based on an mbox parameter?** No. `mboxParameter` no longer prompts for `mboxName`. The mbox name is now optional.
* **Is the mbox selected in the Filter by drop-down list saved?** No. The mbox selected from the Filter By drop-down list is not saved on activity creation. It only filters the parameters. The audience works based on the parameter across all mboxes that pass that parameter.
* **How do I enter values for the parameter?** Enter each value on a new line.
* **Can I target internal mbox parameters such as mboxSession?** No. Targeting is not evaluated on internal mbox parameters.
* **Why does the definition pop-up card of an older custom audience not show the mbox name?** For custom audiences created before the Target 18.5.1 release (May 22, 2018), mbox names do not display. Save the custom audience again to show the mbox name in the card.

**Related pages:**

* To see the parameter name in the Rules section of the audience: definition details pop-up card (c-target/c-audiences/audiences.md)

**Personas:**

* **marketer:** Can create an audience from the Audiences > Create Audience screen by dragging Custom into the audience builder pane and selecting a parameter by name or with the Filter by drop-down list. Can choose an evaluator such as Equals, Contains (case insensitive) or Parameter is present, and enter each value on a new line. The page states that the audience works across all mboxes that pass that parameter. Where: "Create an audience based on a custom parameter".
* **developer:** Can pass mbox parameters to mboxes or with the `targetPageParams` function so that they appear in the Custom category for use in audiences. Can rely on the fact that mboxName is optional for mboxParameter. The page states that targeting is not evaluated on internal mbox parameters such as mboxPC, mboxSession, mbox3rdPartyId, mboxMCSDID, mboxMCAVID, mboxMCGVID, mboxCount, mboxId and mboxVersion. Where: "Considerations".

**Onboarding:**

* **Level:** Intermediate
* **First minimal step:** In the Target interface, select Audiences > Create Audience, name the audience and drag Custom into the audience builder pane.
* **Success check:** The audience definition details pop-up card shows the parameter name in the Rules section, with no reference to the mbox used for filtering.

+++

<!-- ai-section-version: 1 | source-hash: 068e025a -->
