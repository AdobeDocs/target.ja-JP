---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** This page answers frequently asked questions about Adobe Target reporting: how New Visitors and Returning Visitors are counted, and why report data can be missing, lower than in other Adobe Experience Cloud solutions, or uneven between experiences.

**Intents:**

* Understand how Adobe Target counts New Visitors and Returning Visitors.
* Understand why the New Visitors and Returning Visitors segments do not always add up to the total number of visitors.
* Understand why the number of visits is lower in Target than in other Adobe Experience Cloud solutions.
* Find out why the report of an activity contains no data, and what to check in the report settings.
* Find out why the traffic split between experiences is uneven in an A/B or MVT activity, and what to check.
* Understand why Experience Targeting (XT) reports contain metrics for control experiences.

**Glossary:**

* **New Visitors segment** *(product-specific)*: includes a visitor who visits the site for the first time, for the first time since clearing cookies, or for the first time since the Visitor profile lifetime has expired. The first visit of a New Visitor lasts as long as the visitor is active on the site.
* **Returning Visitors segment** *(product-specific)*: includes a visitor who previously visited the site, left for at least 30 minutes, and returned to the site with the same cookies. As long as a visitor returns within the profile lifetime, the visitor is a Returning Visitor.
* **Session reset** *(product-specific)*: happens when a visitor is inactive for 30 minutes or longer. A visitor who moves around the site every 29 minutes never goes over the 30-minute threshold, so the session is never reset.
* **Control experience** *(product-specific)*: the experience selected from the Control drop-down list in the report settings. Ensure that you use an experience with traffic as the control experience. Experience Targeting (XT) activities should always have a control experience.
* **Environment (host group)** *(product-specific)*: a setting in the report settings. Report data might not be available if a development environment is selected.

**Terminology:**

* Canonical name: Adobe Target — Acronym: AT — variants: Target.
* Do not confuse: "New Visitors" ≠ "Returning Visitors" (two segments that do not always add up to the total number of visitors); "Visitors" ≠ "Visits" (Visitors is the standard normalizing metric when you evaluate the performance of an activity, while the Visits metric might make the traffic distribution appear uneven because certain visitors might have multiple visits).

**FAQ:**

* **When is a visitor counted as a New Visitor and when as a Returning Visitor?** A visitor is a New Visitor on the first visit, the first visit since clearing cookies, or the first visit since the Visitor profile lifetime has expired. A visitor is a Returning Visitor after previously visiting the site, leaving for at least 30 minutes, and returning with the same cookies, within the profile lifetime.
* **Why do the New Visitors and Returning Visitors segments not always add up to the total number of visitors?** A visitor who is counted as a New Visitor and later as a Returning Visitor is counted as a single visitor in the overall visitor count of the activity, even though the visitor is counted in both segments.
* **Why is the number of visits lower in Target than in other Experience Cloud solutions?** The page gives two reasons. Target counts visits only for visitors that qualified for the activity, while other solutions count visits for visitors that display the page, regardless of which activity brought them to the page. Different activities might also compete for the same location (mutually exclusive), so visitors see different content on a web page, which affects the metric numbers reported by Target.
* **Why does the report of an activity contain no data?** You might see the error message "There is no data available for the selected report settings." The page lists two causes: the correct environment is not selected, or no traffic is allocated to the control experience.
* **Why is the traffic split uneven in an A/B or MVT activity?** The page gives three reasons: the edge node architecture when an activity is first launched, the use of the Visits metric in Target or Analytics, and a change of the traffic distribution during a test.
* **Why do XT reports contain metrics for control experiences?** XT activities should always have a control experience. You can ignore the control experience data if it is not useful in your reports.

**Troubleshooting:**

* `There is no data available for the selected report settings.` The content of an activity was successfully delivered to visitors but its report contains no data. The page gives two causes: the correct environment is not selected in the report settings, or no traffic is allocated to the control experience. Ensure that the correct environment (host group) is selected, and that you use an experience with traffic as the control experience.

**Examples:**

* A visitor moves around the site every 29 minutes for an entire day: the visitor is counted as a New Visitor for that entire day, because the session is never reset.
* The profile lifetime is set to 14 days (the default). A visitor visits for the first time (New Visitor), leaves, and returns six days later: the visitor is included in the Returning Visitors segment. If the visitor has deleted cookies within that six-day period, the visitor is included in the New Visitors segment.

**Best practices:**

* Keep traffic splits even in A/B and MVT tests. Changing the traffic distribution between experiences during a test (for example, from 90/10 to 50/50) can lead to uneven visitors across experiences, and the experience with lower traffic might never "catch up."

**Related pages:**

* To understand when a visitor is a New Visitor because the profile lifetime has expired: Visitor profile lifetime (c-target/c-visitor-profile/visitor-profile-lifetime.md)
* To see how the configuration of success metrics affects the counts of New Visitors and Returning Visitors: success metrics (c-activities/r-success-metrics/success-metrics.md)
* To check the environment selected in the report settings: Hosts (administrating-target/hosts.md)
* To change the control experience of an Automated Personalization activity to an experience that receives traffic: Select the control experience (c-activities/t-automated-personalization/experience-as-control.md)
* To learn about the Adobe Target architecture and edge nodes when the traffic distribution is uneven at launch: How Adobe Target works (c-intro/how-target-works.md)
* To remedy uneven traffic distribution on a redirect activity with Analytics for Target (A4T): Redirect offers - A4T FAQ (c-integrating-target-with-mac/a4t/r-a4t-faq/a4t-faq-redirect-offers.md)

**Personas:**

* **marketer:** Can find out how Target counts New Visitors and Returning Visitors (30-minute inactivity reset, 14-day default profile lifetime). Can also find out why visits are lower than in other Experience Cloud solutions, and what to check when report data is missing or traffic is uneven. Where: "How New Visitors and Returning Visitors are counted".

**Onboarding:**

* **Level:** Intermediate
* **First minimal step:** Select Activities, select the activity, then select the Reports tab and the gear icon to open the report settings.

+++

<!-- ai-section-version: 1 | source-hash: ec19ec28 -->
