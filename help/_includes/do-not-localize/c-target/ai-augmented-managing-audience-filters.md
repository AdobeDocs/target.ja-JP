---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** Audience filters in Adobe Target specify the audiences used for reporting, so that you can compare the performance of an audience to the overall traffic.

**Intents:**

* Use audience filters to specify the audiences used for reporting.
* Compare the performance of an audience to the overall traffic.
* Discover audiences that should be potentially targeted to different content.
* Divide visitor traffic and compare experience performance for each traffic segment.
* Plan audience filters for an activity by following the guidelines of the page.

**Glossary:**

* **Audience filter** *(product-specific)*: a group of visitors who share a specific characteristic or set of characteristics. Audience filters are also called audiences.

**Guardrails:**

* A visitor who meets the criteria of two audiences is counted and tracked in both audiences, so the sum of the visitors in the audiences does not match the number of visitors in an activity.
* Audience data cannot be retrieved retroactively. If you do not configure audience filters before you start the activity, then decide to use them after the activity has run for a while, you will not collect the data for the time that has already passed.
* Audience filter values are case-sensitive.
* Audiences created as part of an activity cannot be reused.

**Terminology:**

* Canonical name: Audience filters
* Synonyms: "audience filters" = "audiences"

**FAQ:**

* **Can I use audience filters for reporting?** Yes. Use audience filters to specify the audiences used for reporting, and compare the performance of an audience to the overall traffic.
* **Can a visitor be in multiple audiences?** Yes. A visitor who meets the criteria of two audiences is counted and tracked in both audiences.
* **Why does the sum of the visitors in the audiences not match the number of visitors in an activity?** Visitors can be in multiple audiences, and a visitor who meets both criteria is counted and tracked in both audiences.
* **Can I collect audience data after the activity has run for a while?** Audience data cannot be retrieved retroactively, so you will not collect the data for the time that has already passed.
* **Can I rename an audience while the activity is active?** Yes. You can rename an audience without affecting the data, even if the activity is active.
* **Can I reuse an audience created as part of an activity?** No. Audiences created as part of an activity cannot be reused, while audiences created from the Audiences list are reusable.

**Examples:**

* Audiences for reporting: visitors who arrive at your page from a certain search engine might be one audience; other audiences might be based on gender, age, location, registration status, purchase history, or other details you can collect about your visitors.
* Two audiences set up as "new visitors" and "visitors from Google".
* An audience that filters on cities: you should use an "OR" condition to include possible spelling and capitalization variations, such as "Vienna," "vienna," "wien," and "Wien."

**Best practices:**

* Set up audiences before launching the activity.
* Begin with two to four audiences, and focus on basic information, such as the traffic source.
* Rename audiences as needed to make the audience name more meaningful for the results being collected.

**Related pages:**

* Create the appropriate activity or test: Activities and Tests (c-intro/target-key-concepts.md)
* Create audiences, if necessary: Create an Audience (c-target/c-audiences/create-audience.md)
* Combine multiple audiences, if necessary: Combine Multiple Audiences (c-target/combining-multiple-audiences.md)
* Apply audiences on the activity's Goals & Settings page for an A/B Test, Experience Targeting or Multivariate Test: Goals and Settings (c-activities/t-test-ab/t-test-create-ab/ab-goals-and-settings.md)
* Apply audiences on the activity's Goals & Settings page for Automated Personalization: Automated Personalization (c-activities/t-automated-personalization/automated-personalization.md)
* Apply audiences on the activity's Goals & Settings page for Recommendations: Recommendations activity settings (c-recommendations/t-create-recs-activity/recs-activity-settings.md)
* Apply audiences on the activity's Goals & Settings page for Activity Settings: Activity Settings (c-activities/t-test-ab/t-test-create-ab/ab-goals-and-settings.md)
* View reports with information about your audience filters: Report settings (c-reports/c-report-settings/report-settings.md)

**Personas:**

* **marketer:** Can use audience filters to specify the audiences used for reporting, select an audience and compare its performance to the overall traffic, and divide visitor traffic to compare experience performance for each traffic segment. Can begin with two to four audiences, focus on basic information such as the traffic source, and rename an audience without affecting the data, even if the activity is active. The page states that audience data cannot be retrieved retroactively, so audiences need to be configured before the activity starts. Where: "Audience filters for reporting".

**Onboarding:**

* **Level:** Intermediate
* **First minimal step:** Set up audiences before launching the activity, because audience data cannot be retrieved retroactively.
* **Previous:** Create the appropriate activity or test: Activities and Tests (c-intro/target-key-concepts.md); Create audiences, if necessary: Create an Audience (c-target/c-audiences/create-audience.md)
* **Next:** View reports with information about your audience filters: Report settings (c-reports/c-report-settings/report-settings.md)

+++

<!-- ai-section-version: 1 | source-hash: 6492638c -->
