---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** Answers frequently asked questions about viewing reports when using Analytics for Adobe Target (A4T), including counting methodology, attribution, segments, and why numbers can look higher or persist after an activity is deactivated.

**Intents:**

* View Target activity data in Analysis Workspace.
* Choose between unique visitors, visits, and activity impressions as the normalizing metric (counting methodology).
* Understand why activity impressions and activity conversions are higher in Analysis Workspace than in Reports & Analytics.
* Understand why Target metrics and impressions can still appear after an activity has been deactivated.
* Understand why "unspecified" appears in Analytics reports.
* Track activity impressions in Analysis Workspace.

**Glossary:**

* **Normalizing metric (counting methodology)** *(product-specific)*: the metric that becomes the denominator of the lift calculation in A4T reporting. It also affects how the data is aggregated before the confidence calculation is applied.
* **Unique visitors** *(product-specific)*: increment once when a user first qualifies for an activity.
* **Visits** *(product-specific)*: increment for each session once a user (Unique Visitor) enters an activity, even if the activity is not viewed in subsequent visits.
* **Activity impressions** *(product-specific)*: increment each time activity content is served (measured by Target).

**Guardrails:**

* The Target variable sent to Analytics has a default 90-day expiration period, which can be adjusted by Customer Care if needed. This setting is global for all activities, so it should not be adjusted for one case.
* Column level segments are not currently supported within the A4T panel. A segment layered directly within the freeform table must be overlaid across the entire table to preserve the lift & confidence calculations within the A4T panel.
* Any audience created from a virtual report suites cannot be shared back to Target.
* "Activity conversions" are empty if an Analytics metric was selected as the conversion metric for the activity.
* For Auto-Target activities that use A4T, if a conversion happens outside the report's window, the conversion is not visible in Analytics.
* In the "targeted" portion of traffic for Auto-Target activities that use A4T, visitors might see different experiences from one session to the next, and the visit count increments for each experience seen. This is unlike regular A/B Testing activities, where experiences are sticky to a visitor across visits. If a visitor sees multiple experiences across visits, any conversion is always attributed to the last experience that the visitor saw, which can artificially depress the per-experience conversion rates when viewing experiences under the "Targeted" dimension in Adobe Analytics reports.

**Terminology:**

* Canonical name: Analytics for Adobe Target
  * Acronym: A4T (Analytics for Adobe Target)
  * Variants: Analytics for Target; Adobe Analytics as the reporting source for Adobe Target
* Synonyms: "normalizing metric" = "counting methodology"

**FAQ:**

* **Can I view my Target activity data in Analysis Workspace?** Yes, you can use Analysis Workspace to analyze your Target activities and experiences. The Analytics for Target panel lets you see lift & confidence for as many as three success metrics, and you can also dig deeper using tables and visualizations.
* **Where can segments be applied in Analysis Workspace?** Segments are most commonly used at the top of a panel in the segment drop zone, and the segment is applied to all tables and visualizations in the panel. A segment can also be layered directly within the freeform table.
* **Which Attribution IQ model is used in Analysis Workspace?** When using Target activity impressions and conversions in Analysis Workspace, the "Same Touch" Attribution IQ model is the default model applied to the metrics to ensure accurate counting. This model works well in 99% of cases, and you can override this standard attribution in Attribution IQ.
* **Should I use visitors, visits, or activity impressions as my normalizing metric (counting methodology)?** There are several options for normalizing metrics in A4T reporting: unique visitors, visits, and activity impressions.
* **Does A4T support virtual report suites?** Virtual report suites are not included in the Report Suite list, but any A4T data shared with a report suite that is linked to a virtual report suite in Analytics has access to that data.
* **Can I change the percentage of traffic allocation in an activity that uses A4T after the activity has been activated?** Changing the traffic allocation percentage after activation can cause inconsistent reporting in Analytics because the change impacts only new visitors, and returning visitors are not impacted.

**Troubleshooting:**

* **When I apply a hit segment for a specific Target activity, why are unrelated experiences returned?** As visitors navigate the site throughout the expiration window of the Target variable sent to Analytics, they are part of many Target activities, all of which collect in the dimension. When you segment for an activity to be present in a hit, you get all the experiences that are part of that activity plus any other experiences that are persisting on that hit.
* **While configuring my Goal Metrics, why cannot I access Advanced Settings?** For activities using Analytics as the reporting source (A4T), the goal metric uses the "Increment Count & Keep User in Activity" and "On Every Impression" settings. These settings are not configurable.
* **Why are "activity impressions" and "activity conversions" higher in Analysis Workspace than Reports & Analytics?** Reports & Analytics applies a same-touch attribution model to "activity impressions" and "activity conversions", whereas Analysis Workspace displays the raw metrics, which can appear inflated due to persistence of the Target dimension. To evaluate accurate Activity Impressions and Activity Conversions metrics in Analysis Workspace, ensure that both metrics have Same Touch attribution models applied.
* **Why do I see "unspecified" in the Analytics reports?** In other reports, "unspecified" means data did not meet a classification rule, but in A4T this should never happen. If you see "unspecified", the classification service has not run yet. It generally takes between 24 to 72 hours for activity data to appear in the reports, and all visitor data tied to those activities is captured and appears when the classification is complete. If classification was done for that activity and you still see an "Unspecified" row, make sure that the report is not using a non-Target metric to display the data. Unless the report is using a Target-specific metric, that "Unspecified" row contains events for calls that are not associated with Target.
* **Why are Target metrics sent to Analytics even after the activity has been deactivated?** The A4T variable functions like any other eVar: the value is associated with the user until it hits the expiration time period. If a user comes back to the site and sees another A4T-enabled Target activity, the entire A4T eVar value has its counter reset. If you look at the Activity Impressions metric, you should not see any impressions after the activity ended. This is normal and expected behavior.
* **Why do I continue to see more impressions after my activity has been deactivated?** A source of impressions to an A4T activity's report after deactivation can be QA-mode traffic. Target normally does not log events for a deactivated activity, but Analytics does not have a way to know that impressions are coming from QA mode. This is working as designed because customers need a way to check A4T reports even if the activity is not active using QA mode.
* **Why do Analytics and Analytics for Adobe Target (A4T) calculate numbers for the Unique Visitors metric differently?** The Unique Visitors metric is different in Analytics and Target only when you are looking at a period that is shorter than the actual test. If you want to see only the number of people who were exposed during a single week, you can create a segment of visitors who had an activity impression and apply it to the report. You can shorten the amount of time the Target variable persists down to a session; however, that is problematic for tests where the conversion event is not as likely to happen within the same session.
* **Why is the same visitor sometimes counted in multiple experiences in Analytics?** Reasons: the Target profile expired but the Analytics cookie is still there, so Target reevaluates the user but Analytics considers the visitor to be the same person; if the visitor is using the `mbox3rdPartyId`, when the anonymous visitor is merged with the 3rd-party ID profile, Target could put the visitor into a different experience to match up with the 3rd-party ID; or Analytics might be tracking different devices as the same visitor in a different way than Target tracks those devices, because the 3rd-party ID setup in Target is different than in Analytics.

**Examples:**

* Persistence of the A4T variable, assuming it expires after 90 days and the test is active from January 1 through January 15: a user sees activity XYZ once on January 1 and has five page views after that. The user returns on February 1, views five more pages, and does not encounter any more Target activities. Even though the activity is no longer active, it is still following the user via eVar persistence, so page views increase to 10 and visits to 2 for XYZ.
* Order credit in the same scenario: when the user sees a new activity ABC on March 1 and makes a purchase on April 1, both activities get credit for the order, but only one order took place in the system and the total reflects that, because the total number of conversions is deduplicated.

**Best practices:**

* Best practice is to view reports for an activity only for the time period the activity was live. The dates should be set correctly by default when you view the activity in Analytics.
* As a best practice, stop the existing activity and then create a new activity instead of changing the traffic allocation percentage after activation. Reporting for the new activity starts with new visitors, and data from returning visitors do not cause inconsistent reporting.
* In general as a best practice, when viewing Analytics reports for an Auto-Target activity that uses A4T, your reporting window should begin from the start date of the activity.

**Related pages:**

* For more information on accessing Advanced Settings while configuring goal metrics: Metric definitions - A4T FAQ (c-integrating-target-with-mac/a4t/r-a4t-faq/a4t-faq-metric-definition.md)
* For more information on Target putting a visitor into a different experience when the anonymous visitor is merged with the 3rd-party ID profile: Real-Time Profile Syncing for mbox3rdPartyID (c-target/c-visitor-profile/3rd-party-id.md)

**Personas:**

* **marketer:** Can use Analysis Workspace to analyze Target activities and experiences, see lift & confidence for as many as three success metrics with the Analytics for Target panel, and dig deeper using tables and visualizations. Where: "FAQ".

**Onboarding:**

* **Level:** Intermediate, Experienced
* **First minimal step:** In the Target UI, select View in Analytics, then add the Activity Impressions column to the Analytics Workspace report.
* **Next:** Cannot access Advanced Settings while configuring goal metrics: Metric definitions - A4T FAQ (c-integrating-target-with-mac/a4t/r-a4t-faq/a4t-faq-metric-definition.md); Visitor counted in multiple experiences when using mbox3rdPartyId: Real-Time Profile Syncing for mbox3rdPartyID (c-target/c-visitor-profile/3rd-party-id.md)

+++

<!-- ai-section-version: 1 | source-hash: f20d2cae -->
