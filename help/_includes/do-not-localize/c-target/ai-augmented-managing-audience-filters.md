---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** Audience filters in Adobe Target specify the audiences used for reporting, so that the performance of experiences can be compared for specific groups of visitors, and the page lists the guidelines to follow when setting them up.

**Intents:**

* Understand what audience filters (or audiences) are and why they are used for reporting.
* Compare the performance of an audience with the overall traffic.
* Apply the guidelines when planning to use audience filters for an activity.
* Find the pages that describe how to create, combine, apply and report on audiences.

**Glossary:**

* **Audience filters (or audiences):** Groups of visitors who share a specific characteristic or set of characteristics. They specify the audiences used for reporting. *(product-specific)*
* **Audiences list:** The list from which reusable audiences are created. *(product-specific)*

**Guardrails:**

* A visitor who meets the criteria of two audiences is counted and tracked in both audiences, so the sum of the visitors in the audiences does not match the number of visitors in an activity.
* Audience data cannot be retrieved retroactively. When audience filters are not configured before the activity starts, the data for the time that has already passed is not collected.
* Audience filter values are case-sensitive.
* Audiences created as part of an activity cannot be reused.

**Terminology:**

* Canonical name: Audience filters for reporting — variants: "audience filters", "audiences"
* Synonyms: "Audience filters" = "audiences"

**FAQ:**

* **Can a visitor be in more than one audience?** Yes. A visitor who meets the criteria of two audiences is counted and tracked in both audiences.
* **Why does the sum of the visitors in the audiences not match the number of visitors in an activity?** Visitors can be in multiple audiences.
* **Can audience data be retrieved retroactively?** No. Audience data cannot be retrieved retroactively, so when audience filters are not configured before the activity starts, the data for the time that has already passed is not collected.
* **Which audiences are reusable?** Audiences created from the Audiences list are reusable. Audiences created as part of an activity cannot be reused.
* **Can an audience be renamed while the activity is active?** Yes. An audience can be renamed without affecting the data, even if the activity is active.

**Examples:**

* Visitors who arrive at a page from a certain search engine might be one audience.
* Other audiences might be based on gender, age, location, registration status, purchase history, or just about any other detail that can be collected about visitors.
* With two audiences, "new visitors" and "visitors from Google", a person who meets both criteria is counted and tracked in both audiences.
* For an audience that filters on cities, use an "OR" condition to include possible spelling and capitalization variations, such as "Vienna," "vienna," "wien," and "Wien."

**Best practices:**

* Begin with two to four audiences (guideline, not a limit). Focus on basic information, such as the traffic source.
* Rename audiences as needed to make the audience name more meaningful for the results being collected.
* Enter precise values.

**Related pages:**

* Create the appropriate activity or test: Activities and Tests (c-intro/target-key-concepts.md)
* Create audiences, if necessary: Create an Audience (c-target/c-audiences/create-audience.md)
* Combine multiple audiences, if necessary: Combine Multiple Audiences (c-target/combining-multiple-audiences.md)
* Apply audiences on the Goals & Settings page of an A/B Test, Experience Targeting or Multivariate Test: Goals and Settings (c-activities/t-test-ab/t-test-create-ab/ab-goals-and-settings.md)
* Apply audiences in an Automated Personalization activity: Automated Personalization (c-activities/t-automated-personalization/automated-personalization.md)
* Apply audiences in a Recommendations activity: Recommendations activity settings (c-recommendations/t-create-recs-activity/recs-activity-settings.md)
* View reports with information about the audience filters: Report settings (c-reports/c-report-settings/report-settings.md)

**Personas:**

* **marketer:** Can use audience filters to compare the performance of experiences for specific groups of visitors, such as visitors from a certain search engine, and compare the performance of an audience with the overall traffic. Can begin with two to four audiences and rename an audience without affecting the data, even if the activity is active. The page states that audience data cannot be retrieved retroactively, so the guideline is to set up audiences before launching the activity, and that audience filter values are case-sensitive. Where: "Guidelines".

**Onboarding:**

* **Level:** Intermediate
* **First minimal step:** Create the appropriate activity or test, then create the audiences you need before launching the activity.
* **Success check:** In reports, you can view information about the audience filters and compare the performance of each audience with the overall traffic.
* **Previous:** Create the appropriate activity or test: Activities and Tests (c-intro/target-key-concepts.md); Create audiences, if necessary: Create an Audience (c-target/c-audiences/create-audience.md)
* **Next:** View reports with information about the audience filters: Report settings (c-reports/c-report-settings/report-settings.md)

+++

<!-- ai-section-version: 1 | source-hash: 03a54f21 -->
