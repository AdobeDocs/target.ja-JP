---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** Use profile attributes in Adobe Target to set up tests that compare two or more activities but do not let the same visitors participate in each activity.

**Intents:**

* Understand why testing mutually exclusive activities prevents a visitor in one activity from affecting the test results for the other activities.
* Set up a profile attribute that sorts visitors into two groups, and target one activity at each group.
* Set up a profile attribute for three or more mutually exclusive activities.
* Choose how the random number is generated depending on the number of groups.

**Glossary:**

* **Mutually exclusive activities** *(product-specific)*: activities compared in a test that do not let the same visitors participate in each activity.
* **Profile attribute** *(product-specific)*: an attribute that can sort a visitor into one of two or more groups.

**Guardrails:**

* The profile script must run before the activity launches, and the script must remain unchanged for the duration of the activity.
* Testing mutually exclusive activities with this technique reduces the amount of traffic in the activity, which might require the activity to run longer. You must account for this fact when you estimate the duration of the activity.

**Terminology:**

* Canonical name: Adobe Target

**FAQ:**

* **Why test mutually exclusive activities?** When a visitor participates in multiple activities, it can be difficult to determine whether positive or negative lift resulted from the visitor's experience with one activity, or whether interactions between multiple activities affected the results of one or more of the activities.
* **How do I sort visitors into groups that each see a different activity?** You must create a profile attribute, which can sort a visitor into one of two or more groups.
* **How do I target an activity at a group when I set up two activities?** Set up the first activity to target the desired population by requiring that the user profile parameter `user.twogroups` matches the value specified for GroupA. Set up the second campaign so that the user profile parameter `user.twogroups` matches the value specified for GroupB.
* **Which mbox do I use to set the profile attribute value?** Choose an mbox early on the page. This code determines whether a visitor experiences the activity. As long as an mbox is encountered first by the browser, it can be used to set this value.
* **What changes when I set up three or more activities?** You must change the profile attribute JavaScript to create a separate group for each activity and determine who sees each one. The random number generation is different, depending on whether you create an odd or even number of groups.
* **When should I not round the decimal down to an integer?** If you create an odd number of groups, or any number that 100 does not divide evenly into, you should not round the decimal down to an integer. Not rounding the decimal enables you to specify non-integer ranges.

**Examples:**

* Ecommerce system with two areas to test: making the "Add to Cart" button red instead of blue, and a new checkout process that reduces the number of steps from five to two. If both activities have the same success event (a completed purchase), it can be difficult to determine whether the red button improves conversions, or whether those same conversions were also increased because of the improved checkout process. Separating the tests into mutually exclusive activities enables you to test each change independently.
* Profile attribute called "twogroups": a script that returns `GroupA` or `GroupB` to sort visitors into two groups, one for each activity.
* Profile attribute called "fourgroups": a script that returns `GroupA`, `GroupB`, `GroupC` or `GroupD`, given on the page as the JavaScript to use to create four groups.

**Personas:**

* **marketer:** Can create a profile attribute called twogroups that sorts visitors into two groups. Can set up the first activity so that `user.twogroups` matches the value specified for GroupA, and the second activity so that it matches GroupB. Where: "Setting up two activities".
* **developer:** Can change the profile attribute JavaScript to create a separate group for each activity, for example `fourgroups` returning GroupA, GroupB, GroupC or GroupD from `Math.floor(Math.random() * 100)`. For an odd number of groups, or any number that 100 does not divide evenly into, should use `Math.random() * 100` without rounding. Where: "Setting up three or more activities".

**Onboarding:**

* **Level:** Intermediate, Experienced
* **First minimal step:** Create a profile attribute script, for example one called twogroups, that sorts visitors into GroupA or GroupB.

+++

<!-- ai-section-version: 1 | source-hash: 5ace34c6 -->
