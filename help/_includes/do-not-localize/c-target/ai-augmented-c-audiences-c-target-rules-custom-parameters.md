---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** Custom parameters are the mbox parameters that Adobe Target lists for use in audiences, and this page explains how to create a custom audience based on an mbox parameter.

**Intents:**

* Create a custom audience based on an mbox parameter.
* Select the parameter name for a custom audience, either from the list or by typing it.
* Use the Filter by drop-down list to find a parameter when only the mbox name is known.
* Choose an evaluator for a custom audience.
* Find the parameter name in the audience's definition details pop-up card.

**Glossary:**

* **Custom parameters** *(product-specific)*: mbox parameters in Adobe Target. If you pass any mbox parameters to mboxes, or use the `targetPageParams` function, those parameters appear for use in audiences.
* **`targetPageParams`** *(product-specific)*: a function whose parameters appear as custom parameters for use in audiences.
* **Filter by** *(product-specific)*: a drop-down list used to filter the parameters on a known mbox passing the desired parameter.

**Guardrails:**

* Audiences and activities are evaluated for a specific mbox.
* Targeting is not evaluated on internal mbox parameters, such as mboxPC, mboxSession, mbox3rdPartyId, mboxMCSDID, mboxMCAVID, mboxMCGVID, mboxCount, mboxId, and mboxVersion.
* There is no link between the mbox and the parameter. The audience works based on the parameter across all mboxes that pass that parameter.
* The mbox you select from the Filter By drop-down list is not saved on activity creation.

**Terminology:**

* Canonical name: Custom parameters
* Variants: mbox parameters

**FAQ:**

* **Is the mbox name required when I create a custom audience based on an mbox parameter?** No. `mboxParameter` no longer prompts you for `mboxName`, so the mbox name is now optional.
* **Can I use parameters from multiple mboxes in one custom audience?** Yes. The mbox name is now optional, so you can use parameters from multiple mboxes or reference a parameter that has not yet been recorded on the edge.
* **Which evaluators can I choose for a custom parameter?** Contains (case insensitive), Does not contain (case insensitive), Equals, Does not equal, Is greater than, Is greater than or equal to, Is less than, Is less than or equal to, Parameter is present, Parameter is not present, Parameter value is present, Parameter value is not present, Parameter or value is not present, Start with, and Ends with.
* **How do I enter several values for a custom parameter?** Enter each value in a new line.
* **Where does the audience's definition details pop-up card show the parameter name?** In the Rules section. There is no reference to the mbox used for filtering.

**Troubleshooting:**

* **Mbox names do not display in the audience's definition pop-up card** (custom audiences created before the Target 18.5.1 release, May 22, 2018): save the custom audience again to get the mbox name to be shown in the card.

**Examples:**

* Evaluation for a specific mbox: if the global mbox passes a certain parameter, but the regional mbox does not, the activity or audience targeting that parameter is not qualified for on the regional mbox.

**Related pages:**

* Where the audience's parameter name is shown in the Rules section: definition details pop-up card (c-target/c-audiences/audiences.md)

**Personas:**

* **marketer:** Can create a custom audience based on an mbox parameter by selecting Audiences > Create Audience, dragging Custom into the Audience Builder, choosing an evaluator and entering each value in a new line. The page states that the mbox name is now optional, so parameters from multiple mboxes can be used. Where: "Custom parameters".
* **developer:** Can pass mbox parameters to mboxes, or use the `targetPageParams` function, so that those parameters appear as custom parameters for use in audiences. The page states that the mbox name is now optional when creating a custom audience based on an mbox parameter. Where: "Custom parameters".

**Onboarding:**

* **Level:** Intermediate
* **First minimal step:** In the Target interface, select Audiences > Create Audience, name the audience and drag Custom into the Audience Builder.
* **Success check:** The audience's definition details pop-up card shows the parameter name in the Rules section, with no reference to the mbox used for filtering.
* **Next:** Check where the parameter name appears in the audience's definition details: definition details pop-up card (c-target/c-audiences/audiences.md)

+++

<!-- ai-section-version: 1 | source-hash: c53dc5b1 -->
