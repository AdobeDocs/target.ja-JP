---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** In Adobe Target A/B activities, you can target versions of the same experience to different audiences by setting up multiple audiences for an experience in the Visual Experience Composer (VEC) or in the Form-Based Experience Composer.

**Intents:**

* Target versions of the same experience to different audiences in an A/B activity.
* Set up multiple audiences for an experience in the Visual Experience Composer (VEC) or in the Form-Based Experience Composer.
* Test geo-targeted content against a non-geo-targeted control by using geo-specific versions of an experience.
* Choose and combine experience audiences and activity-entry audiences.

**Terminology:**

* Canonical name: Visual Experience Composer — Acronym: VEC

**FAQ:**

* Can I target versions of the same experience to different audiences in an A/B activity? Yes. In Adobe Target A/B activities, you can target versions of the same experience to different audiences.
* Does the report show the performance of each version of an experience? No. Data is collected for the experience regardless of version, so the report shows the performance of the experience, not of each version.
* Can visitors switch between experience audiences? Yes. Visitors can switch between experience audiences as their profile changes, so they are not stuck in the same experience for the lifetime of the activity.
* What happens when a visitor qualifies for more than one audience? In activities created in the VEC, the content for all of these audiences is returned, and the content of the audience listed last is displayed on the page.
* How are activity-entry audiences combined with experience audiences? They are combined by using an AND condition, so to enter the activity, a visitor must qualify for the activity audience and for one of the experience audiences.

**Examples:**

* Geo-targeting use case in an A/B activity: you test two experiences, a geo-targeted banner and a generic banner. The banner for each geography needs to be different, but the goal of the test is to determine whether geo-targeting performs better than generic content. If you set up a separate experience for each location, you measure how each geography performs against the others, not whether geo-targeting helps meet your success goals when compared with the generic banner. In this case, you need geo-specific versions of the experience, so that you can test the geo-targeted experience against a non-geo-targeted control.

**Best practices:**

* Choose mutually exclusive audiences. If a visitor qualifies for more than one audience, the content for all of these audiences is returned, and the content of the audience listed last is displayed on the page. This applies to activities created in the VEC.
* Activity-entry audiences that are defined in the diagram are combined with the experience audiences by using an AND condition.
* Add the same audiences as segments for reports. This helps you look at the test results at the high level of experience A versus B, and at the lower level of experience A versus B for only "browser lang ja_JP". This works only for Target-based reports, not for Analytics-based reports.

**Related pages:**

* First step of setting up geo-specific versions, when you create the A/B activity as you normally would: Create an A/B activity (c-activities/t-test-ab/t-test-create-ab/test-create-ab.md)
* When the audience for a version does not exist yet: create the audience (c-target/c-audiences/create-audience.md)

**Personas:**

* **marketer:** Can select an experience in an A/B activity, then select Configure > Multiple Audiences, and in the Experience Audiences pane select the Add Audience icon to choose the first audience to target, repeating for each audience. Can create the audience and set it up if it does not exist yet. Where: "Use case".

**Onboarding:**

* **Level:** Intermediate, Experienced
* **First minimal step:** Create an A/B activity as you normally would, then select the audience for each version when you configure the experience that has multiple versions.
* **Previous:** Start the A/B activity before setting experience audiences: Create an A/B activity (c-activities/t-test-ab/t-test-create-ab/test-create-ab.md); The audience for a version does not exist yet: create the audience (c-target/c-audiences/create-audience.md)

+++

<!-- ai-section-version: 1 | source-hash: 57e7c3e3 -->
