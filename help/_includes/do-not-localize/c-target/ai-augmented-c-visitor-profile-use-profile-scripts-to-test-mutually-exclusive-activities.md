---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** The page explains how to use profile attributes in Adobe Target to set up tests that compare two or more activities without letting the same visitors participate in each activity.

**Intents:**

* Understand why testing mutually exclusive activities prevents a visitor in one activity from affecting the test results for the other activities.
* Set up two activities that each see a different group of visitors, using a profile attribute and a profile script.
* Set up three or more mutually exclusive activities by changing the profile attribute JavaScript to create a separate group for each activity.
* Set up an odd number of groups, or any number that 100 does not divide evenly into, by not rounding the random decimal down to an integer.
* Target each activity by requiring that the user profile parameter matches the value of one group.

**Glossary:**

* **Mutually exclusive activities** *(product-specific)*: activities that are tested so that the same visitor does not participate in more than one of them.
* **Profile attribute:** an attribute used to sort a visitor into one of two or more groups, each group seeing a different activity.
* **Profile script:** the script that you create to define the profile attribute. The page gives the JavaScript for "twogroups", "fourgroups" and "threegroups".
* **GroupA, GroupB, GroupC, GroupD:** the values returned by the script to assign a visitor to a group. The group determines which activity the visitor sees.
* **`user.twogroups`:** the user profile parameter that each activity requires to match the value specified for its group.

**Guardrails:**

* The profile script must run before the activity launches, and it must remain unchanged for the duration of the activity.
* This technique reduces the amount of traffic in the activity, which might require the activity to run longer. Account for this fact when estimating the duration of the activity.

**Terminology:**

* Canonical name: Adobe Target — Acronym: AT — variants: Target.
* Do not confuse: `Math.floor(Math.random() * 100)` (rounds down to an integer) ≠ `Math.random() * 100` (does not round; makes non-integer ranges possible).

**FAQ:**

* **Why test mutually exclusive activities?** It prevents a visitor in one activity from affecting the test results for the other activities. When a visitor participates in multiple activities, it can be difficult to determine whether positive or negative lift resulted from the experience of the visitor with one activity, or whether interactions between multiple activities affected the results of one or more of the activities.
* **Does this technique have an effect on traffic?** Yes. It reduces the amount of traffic in the activity, which might require the activity to run longer.
* **When must the profile script run?** It must run before the activity launches and must remain unchanged for the duration of the activity.
* **What changes when there are three or more activities?** The profile attribute JavaScript must be changed to create a separate group for each activity and determine who sees each one.
* **What changes for an odd number of groups?** Replace `var ran_number=Math.floor(Math.random()*100);` with `var ran_number=Math.random()*100;`, so the decimal is not rounded down to an integer.
* **How is each activity targeted?** The first activity requires that the user profile parameter `user.twogroups` matches the value specified for GroupA, and the second requires the value specified for GroupB.

**Examples:**

* Two areas of an ecommerce system can be tested: making the "Add to Cart" button red instead of blue, and a new checkout process that reduces the number of steps from five to two. If both activities have the same success event (a completed purchase), separating them into mutually exclusive activities lets each change be tested independently.
* Four groups: the "fourgroups" script returns GroupA for `ran_number <= 24`, GroupB for `<= 49`, GroupC for `<= 74` and GroupD otherwise.
* Three groups: the "threegroups" script uses `Math.random() * 100` and returns GroupA for `ran_number <= 32.33`, GroupB for `<= 65.66` and GroupC otherwise.

**Personas:**

* **marketer:** Can create a profile attribute that sorts visitors into groups, such as "twogroups" with GroupA and GroupB, and set up each activity to target one group by requiring that the user profile parameter `user.twogroups` matches the value specified for that group. The page states that this technique reduces the amount of traffic in the activity, which might require the activity to run longer. Where: "Set up two activities".
* **developer:** Can write the profile script that returns GroupA or GroupB from `Math.floor(Math.random() * 100)`, with GroupA for `ran_number <= 49`. Can extend it to four groups, with GroupA to GroupD at 24, 49 and 74, or to three groups using `Math.random() * 100` with 32.33 and 65.66. The page states that the profile script must run before the activity launches and must remain unchanged for the duration of the activity. Where: "Set up three or more activities".

**Onboarding:**

* **Level:** Intermediate, Experienced
* **First minimal step:** Create a profile attribute called "twogroups" with the profile script that returns GroupA or GroupB from a random number.
* **Success check:** The first activity targets visitors whose user profile parameter `user.twogroups` matches the value specified for GroupA, and the second targets visitors whose value matches GroupB, so no visitor participates in both activities.

+++

<!-- ai-section-version: 1 | source-hash: 3a8940d6 -->
