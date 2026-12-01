---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** The Time Frame rule in Adobe Target audiences lets you use start and end dates and times, and optionally Week and Day Parting options, to target users who visit your site during a specific time frame.

**Intents:**

* Add start and end dates and times to an audience to target users who visit your site during a specific time frame.
* Leave the start date or the end date empty so that targeting follows the activity's schedule.
* Use the same audience in multiple activities without making a copy of the audience, while controlling the start and end dates at the activity level.
* Set recurring patterns of days of the week and times with Set frequency.
* Understand which time zone the Start/End dates and the Week and Day Parting options use.

**Glossary:**

* **Time Frame** *(product-specific)*: a rule that you drag and drop into the audience builder pane to specify the Start and End dates and times for the audience.
* **Week and Day Parting** *(product-specific)*: options that create recurring patterns for audience targeting, set with Set frequency and the Frequency options.
* **Frequency** *(product-specific)*: options used to select one or more days of the week and to set the start and end times.

**Guardrails:**

* Target time audiences do not take into account Daylight Saving Time (DST) changes. You must manually re-save audiences to account for DST changes.
* The time zone for Start/End dates is displayed as GMT +/- NN:NN, where NN:NN is the offset from GMT, and reflects the account-level time zone rather than the visitor's time zone. For example, California's time zone would be displayed as GMT -08:00.
* The time zone for Week and Day Parting is displayed as GMT +/- NN:NN, where NN:NN is the offset from GMT, and reflects the account-level time zone rather than the visitor's time zone. For example, California's time zone for Pacific Daylight Time would be displayed as GMT -07:00.

**Terminology:**

* Canonical name: Time Frame
* Related option: Week and Day Parting
* Acronym: DST (Daylight Saving Time)

**FAQ:**

* **How do I target users who visit my site during a specific time frame?** Add start and end dates and times with the Time Frame rule in Adobe Target audiences.
* **What happens when I leave the start date empty?** Targeting starts according to the activity's schedule.
* **What happens when I leave the end date empty?** Targeting continues until the activity's end date and time.
* **Can I use the same audience in multiple activities?** Yes. When you leave the start and end dates empty, you can use the same audience in multiple activities without making a copy of the audience, while controlling the start and end dates at the activity level.
* **How do I create recurring patterns?** Click Set frequency, select one or more days of the week, then set the start and end times. Click Add frequency to specify additional patterns.
* **Do Target time audiences take into account Daylight Saving Time changes?** No. You must manually re-save audiences to account for DST changes.

**Examples:**

* Using the combined, ad hoc audiences feature, you can target low-spenders with specific content during the three days leading up to Black Friday and other content after Black Friday.
* You could use Frequency options to display a "Chat Now" option to visitors only during the days and hours that your call center is staffed.

**Related pages:**

* Combining Time Frame with other audience rules, for example to target low-spenders before and after Black Friday: combined, ad hoc audiences feature (c-target/combining-multiple-audiences.md)

**Personas:**

* **marketer:** Can add start and end dates and times with the Time Frame rule in Adobe Target audiences. Can leave the start date empty so targeting starts according to the activity's schedule, or leave the end date empty so targeting continues until the activity's end date and time. Can select Set frequency, choose one or more days of the week, set the start and end times, and select Add frequency for additional patterns. The page states that Target time audiences do not take into account Daylight Saving Time changes, so you must manually re-save audiences. Where: "FAQ".

**Onboarding:**

* **Level:** Beginner, Intermediate
* **First minimal step:** In the Target interface, select Audiences > Create Audience, name the audience, then drag and drop Time Frame into the audience builder pane.

+++

<!-- ai-section-version: 1 | source-hash: 9f92c4a2 -->
