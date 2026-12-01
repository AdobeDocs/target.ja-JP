---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** This page answers frequently asked questions about reporting in Adobe Target, including how New Visitors and Returning Visitors are counted, why report metrics can differ or be missing, and why traffic can look uneven between experiences.

**Intents:**

* Understand how the New Visitors and Returning Visitors metrics are counted.
* Understand why the New Visitors and Returning Visitors segments do not always add up to the total number of visitors.
* Find out why Experience Targeting (XT) reports contain metrics for control experiences.
* Find out why the number of visits is lower in Target than in other Adobe Experience Cloud solutions.
* Resolve a report that contains no data.
* Understand why traffic can be uneven between experiences in an A/B or MVT activity.

**Glossary:**

* **New Visitors** *(product-specific)*: a segment. A visitor is included in it if it is the visitor's first time visiting the site, the first time since clearing cookies, or the first time since the Visitor profile lifetime has expired. A New Visitor's first visit lasts as long as the visitor is active on the site; if the user is inactive for 30 minutes or longer, the session is reset.
* **Returning Visitors** *(product-specific)*: a segment. A visitor is included in it if the user previously visited the site, left for at least 30 minutes, and returned to the site again with the same cookies. As long as a visitor returns within their profile lifetime, this visitor is a returning visitor.
* **Profile lifetime** *(product-specific)*: the period within which a returning visitor stays in the Returning Visitors segment; 14 days is the default.

**Terminology:**

* Canonical name: Visitor profile lifetime. Variant: profile lifetime.
* Canonical name: environment. Variant: host group.
* Acronym: XT (Experience Targeting)
* Acronym: AP (Automated Personalization)
* Acronym: A4T (Analytics for Target)

**FAQ:**

* **How are the New Visitors and Returning Visitors metrics counted?** A visitor is included in the New Visitors segment on the first visit to the site, the first visit since clearing cookies, or the first visit since the Visitor profile lifetime has expired. A visitor is included in the Returning Visitors segment if the user previously visited the site, left for at least 30 minutes, and returned with the same cookies. If the user is inactive for 30 minutes or longer, the session is reset, and this visitor becomes a Return Visitor upon the next visit or upon becoming active again after 30 minutes of inactivity.
* **Why do my Experience Targeting (XT) reports contain metrics for control experiences?** XT activities should always have a control experience. If you are using an XT activity in a manner similar to an A/B Test activity, the control experience data is useful. You can ignore the control experience data if you find it not useful in your reports.
* **Why are the number of visits lower in Target than in other Adobe Experience Cloud solutions?** Metric numbers, for example visits, reported by Target are always lower than the reported numbers in other Experience Cloud solutions, because Target counts visits only for visitors that qualified for the activity, and because different activities may compete for the same location.
* **Why is there no data available for my activity's report?** The report may show the error message "There is no data available for the selected report settings." Either the correct environment is not selected in the report's settings, or no traffic is allocated to the control experience.
* **Why is the traffic split between my experiences uneven in my A/B or MVT activity?** There are several explainable reasons: the edge node architecture when an activity is first launched, the use of the Visits metric, and a change of the traffic distribution during a test.

**Troubleshooting:**

* "There is no data available for the selected report settings." (an activity's content was successfully delivered to visitors but its report contains no data). Possible reasons: the correct environment (host group) is not selected in the report's settings, or no traffic is allocated to the control experience. For the environment, ensure that the correct environment is selected; report data might not be available if a development environment is selected, and Production is the value selected in the **Environment** drop-down list of the report settings. For the control experience, ensure that you use an experience with traffic as the control experience, selected in the **Control** drop-down list of the report settings.
* Visits are lower in Target than in other Adobe Experience Cloud solutions. Target counts visits only for visitors that qualified for the activity, while other solutions count visits for visitors that display the page, regardless of which activity brought them to the page. There might also be situations where different activities compete for the same location (mutually exclusive), so visitors see different content on a web page, which affects the metric numbers reported by Target.
* "I set the traffic split to be 50/50 or 25/25/25/25 but I am seeing a vastly different distribution between experiences in the reporting." Explainable reasons:
  * When a Target activity is first launched, the traffic distribution can be uneven because of the edge node architecture that Target uses to optimize experience delivery. The best practice is to give an activity some time to collect more data, and the distribution will normalize.
  * Target is a visitor-based system and the traffic distribution for an A/B or MVT test is assigned at the visitor level. If you examine activity results in Target or Analytics using the **Visits** metric, the traffic distribution might appear uneven because certain visitors might have multiple visits. Visitors is the standard normalizing metric when evaluating activity performance.
  * The best practice for A/B and MVT tests is to keep traffic splits even. Changing the traffic distribution between experiences (say from 90/10 to 50/50) during a test can lead to uneven visitors across experiences, and the lower traffic experience might never "catch up."
  * If you follow these best practices and the traffic split does not normalize over time, check whether you are using the latest at.js library and whether it is a redirect test. Incorrect timing of tags firing on the page can lead to uneven traffic splits, especially when using Analytics as the data source for a Target activity.

**Examples:**

* New Visitors and Returning Visitors segments with a profile lifetime of 14 days (the default): a visitor visits the site for the first time and is recorded as a New Visitor, then leaves the site but returns six days later. This visitor is included in the Returning Visitors segment. If the visitor has deleted cookies within that six-day period, that visitor is included in the New Visitors segment.
* Example 1, explaining why the New Visitors and Returning Visitors segments do not always add up to the total number of visitors when both segments are applied to an activity: a visitor visits the site for the first time and is counted as a New Visitor, then returns after the conditions are met for Returning Visitors and is counted as a Returning Visitor. This visitor is counted as a single visitor in the activity's overall visitor count even though being counted in both segments.
* Example 2, explaining that discrepancies between the counts for New Visitors and Returning Visitors also depend on how you configure the activity's success metrics: several new visitors visit the site and are qualified for an activity, are counted towards the New Visitors segment, and all recorded a visit into that activity. Some visitors hit the conversion metric, which was configured as "Increment Count & Keep User in Activity". If some of these users hit the conversion metric multiple times, the conversion metric does not increase. Some users might hit the conversion metric and then navigate back to the home page, qualifying into the activity again to record a new visit.

**Related pages:**

* Visitor profile lifetime, which determines when a visitor is counted as a New Visitor again: Visitor profile lifetime (c-target/c-visitor-profile/visitor-profile-lifetime.md)
* Configuring the activity's success metrics, which affects discrepancies between New Visitors and Returning Visitors counts: success metrics (c-activities/r-success-metrics/success-metrics.md)
* Environments (host groups) selected in the report's settings: host group (administrating-target/hosts.md)
* Updating an Automated Personalization (AP) activity and changing the control experience to an experience that receives traffic: Select the control experience (c-activities/t-automated-personalization/experience-as-control.md)
* Adobe Target architecture and edge nodes, for uneven traffic distribution when an activity is first launched: How Adobe Target works (c-intro/how-target-works.md)
* Uneven traffic distribution on a redirect activity with Analytics for Target (A4T): Redirect offers - A4T FAQ (c-integrating-target-with-mac/a4t/r-a4t-faq/a4t-faq-redirect-offers.md)

**Personas:**

* **marketer:** Can check two possible causes when an activity's content was successfully delivered to visitors but its report contains no data. Ensure that the correct environment is selected, by selecting Production in the Environment drop-down list of the report settings. Ensure that you use an experience with traffic as the control experience, by selecting it in the Control drop-down list, then select Save. The page states that report data might not be available if you have a development environment selected. Where: "Why is there no data available for my activity's report?".

**Onboarding:**

* **Level:** Intermediate
* **First minimal step:** If an activity's content was successfully delivered to visitors but its report contains no data, select Activities, select the activity, select the Reports tab, then select the gear icon to configure report settings.
* **Next:** Change the control experience of an Automated Personalization activity to one that receives traffic: Select the control experience (c-activities/t-automated-personalization/experience-as-control.md); Learn more about environments (host groups) used in report settings: Hosts (administrating-target/hosts.md)

+++

<!-- ai-section-version: 1 | source-hash: 3555e6cf -->
