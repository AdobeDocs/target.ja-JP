---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** The Time Frame category of the audience builder in Adobe Target adds start and end dates and times, and Week and Day Parting options add recurring patterns, so that content is shown only during a specific period, or on specific days of the week and times of the day.

**Intents:**

* Create an audience that targets visitors who access a site during a specific time frame.
* Specify the Start and End dates and times of an audience.
* Leave the start date, the end date, or both empty so that the activity controls the schedule.
* Set recurring patterns with Set frequency, including days of the week and times.
* Add several frequency patterns to the same audience.
* Use the combined, ad hoc audiences feature to target low-spenders with specific content during a period and with other content after it.

**Glossary:**

* **Time Frame** *(product-specific)*: a category of the audience builder that adds start and end dates and times to target users who visit a site during a specific time frame.
* **Start / End** *(product-specific)*: the dates and times that bound the audience. An empty start date starts targeting according to the schedule of the activity. An empty end date continues targeting until the end date and time of the activity.
* **Set frequency** *(product-specific)*: the option that sets recurring patterns, including days of the week and times.
* **Add frequency** *(product-specific)*: the option that specifies additional patterns.
* **Week and Day Parting** *(product-specific)*: the options that create recurring patterns for audience targeting.

**Guardrails:**

* The time zone for the start and end dates is displayed as GMT +/- NN:NN, where NN:NN is the offset from GMT. It reflects the account-level time zone rather than the visitor's time zone. For example, the time zone of California is displayed as GMT -08:00.
* The time zone for Week and Day Parting is displayed in the same format and also reflects the account-level time zone rather than the visitor's time zone. For example, the time zone of California for Pacific Daylight Time is displayed as GMT -07:00.
* Target time audiences do not take into account Daylight Saving Time (DST) changes. Audiences must be re-saved manually to account for DST changes.

**Terminology:**

* Canonical name: Adobe Target — Acronym: AT — variants: Target.
* Canonical name: Time Frame (category of the audience builder) — variants: "time frame".
* Canonical name: Week and Day Parting.
* Acronym: DST — Daylight Saving Time.

**FAQ:**

* **Can I target visitors who visit my site at specific times?** Yes. Use the Time Frame category of the audience builder to specify the Start and End dates and times for the audience.
* **Can I leave the start date or the end date empty?** Yes. Leave the start date empty to start targeting according to the schedule of the activity. Leave the end date empty to continue targeting until the end date and time of the activity.
* **Can I leave both dates empty?** Yes. This makes it possible to use the same audience in multiple activities, without making a copy of the audience, while controlling the start and end dates at the activity level.
* **How do I set recurring patterns?** Select Set frequency, select one or more days of the week, then set the start and end times. Select Add frequency to specify additional patterns.
* **Whose time zone is used for the dates and the Week and Day Parting?** The account-level time zone, not the visitor's time zone.
* **Do time audiences take Daylight Saving Time changes into account?** No. Audiences must be re-saved manually to account for DST changes.

**Examples:**

* Display a "Chat Now" option to visitors only during the days and hours that a call center is staffed, using the Frequency options.
* Using the combined, ad hoc audiences feature, target low-spenders with specific content during the three days leading up to Black Friday, and with other content after Black Friday.

**Related pages:**

* Combining audiences, as in the Black Friday example: combined, ad hoc audiences feature (c-target/combining-multiple-audiences.md)

**Personas:**

* **marketer:** Can use the Time Frame category of the audience builder to specify the Start and End dates and times of an audience. Can leave the start date, the end date, or both empty so that the activity controls the schedule. Can select Set frequency to set recurring patterns with days of the week and times. Can select Add frequency to specify additional patterns. The page states that the time zone reflects the account-level time zone rather than the visitor's time zone. The page also states that time audiences do not take into account Daylight Saving Time changes, so audiences must be re-saved manually. Where: "Create an audience for a time frame".

**Onboarding:**

* **Level:** Beginner, Intermediate
* **First minimal step:** In the Target interface, select Audiences > Create Audience, name the audience, and drag and drop Time Frame into the audience builder pane.

+++

<!-- ai-section-version: 1 | source-hash: 6b0eaea0 -->
