---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** This FAQ answers questions about viewing reports when Analytics is the reporting source for Target (A4T), including Analysis Workspace, counting and attribution, "Unspecified" data, persistence after deactivation, activity settings and Auto-Target activities.

**Intents:**

* Analyze Target activities and experiences in Analysis Workspace, and apply segments to them.
* Track Activity Impressions and Activity Conversions with the Same Touch attribution model.
* Choose and interpret the normalizing metric (counting methodology): unique visitors, visits or activity impressions.
* Understand why "Unspecified" rows, extra impressions after deactivation, or the same visitor in multiple experiences appear in Analytics reports.
* Interpret visit counts and conversion credit in an Auto-Target activity that uses A4T.

**Glossary:**

* **Normalizing metric (counting methodology):** the metric that becomes the denominator of the lift calculation. It also affects how the data is aggregated before the confidence calculation is applied.
* **Unique visitors:** increment once when a user first qualifies for an activity.
* **Visits:** increment for each session once a user (Unique Visitor) enters an activity, even if the activity is not viewed in subsequent visits.
* **Activity impressions:** increment each time activity content is served. Measured by Target.
* **Instances:** the Analytics measure that equals Activity Impressions, unless there are multiple mbox calls on the same page in the same activity.
* **Same Touch attribution model:** the default Attribution IQ model applied in Analysis Workspace to Target activity impressions and conversions, to ensure accurate counting. *(product-specific)*
* **Analytics for Target panel:** the Analysis Workspace panel that shows lift and confidence. *(product-specific)*
* **Auto-Target:** the activity type whose "targeted" portion of traffic can show different experiences to a visitor from one session to the next. *(product-specific)*

**Guardrails:**

* The Target variable sent to Analytics has a default 90-day expiration period. Customer Care can adjust it if needed, but the setting is global for all activities, so it should not be adjusted for one case.
* The Analytics for Target panel shows lift and confidence for as many as three success metrics.
* To preserve the lift and confidence calculations within the A4T panel, a segment layered in the freeform table must be overlaid across the entire table. Column-level segments are not currently supported within the panel.
* For activities that use Analytics as the reporting source (A4T), the goal metric uses the Increment Count & Keep User in Activity and On Every Impression settings. These settings are not configurable.
* Any audience created from a virtual report suite cannot be shared back to Target.
* If a conversion happens outside the window of the report, the conversion is not visible in Analytics.

**Terminology:**

* Canonical name: Analytics for Target (A4T) — Acronym: A4T
* Synonyms: "normalizing metric" = "counting methodology"
* Variants: Same Touch, Same Touch Model, "Same Touch" Attribution IQ model

**FAQ:**

* **Which attribution model gives accurate Activity Impressions in Analysis Workspace?** The Same Touch attribution model. The page says it is the default Attribution IQ model applied to Target activity impressions and conversions in Analysis Workspace, and that you can also apply it through the column settings (non-default attribution models). The standard attribution can be overridden in Attribution IQ.
* **Why are Activity Impressions and Activity Conversions higher in Analysis Workspace than in Reports & Analytics?** Reports & Analytics applies a same-touch attribution model, whereas Analysis Workspace displays the raw metrics, which can appear inflated due to persistence of the Target dimension. Ensure that both metrics have the Same Touch attribution model applied.
* **Why are Activity Conversions empty?** Activity conversions are empty if an Analytics metric was selected as the conversion metric for the activity.
* **When is the Unique Visitors metric different in Analytics and Target?** Only when a period that is shorter than the actual test is viewed.
* **Do Activity Impressions and Instances always match?** They are equal, unless there are multiple mbox calls on the same page in the same activity. That case counts multiple activity impressions but only a single instance.
* **Do the counting metrics mean the user saw the offer?** Not necessarily. The metrics trigger when a user qualifies for an activity and content is returned from Target, so an experience below the fold that the user does not scroll to is served but not seen.
* **Why do activities keep getting page views and visits after they end?** The A4T variable functions like any other eVar, so the value stays associated with the user until it reaches the expiration time period (90 days).

**Troubleshooting:**

* **"Unspecified" in the Analytics reports:** the classification service has not run yet. It generally takes between 24 and 72 hours for activity data to appear in the reports, and all visitor data tied to those activities is captured and appears when the classification is complete. If classification was done and an "Unspecified" row is still displayed, make sure that the report is not using a non-Target metric to display the data. Unless the report uses a Target-specific metric, that row contains events for calls that are not associated with Target.
* **Unrelated experiences returned when a hit segment is applied for a Target activity:** all the experiences that are part of that activity are returned, plus any other experiences that are persisting on that hit.
* **More impressions after the activity has been deactivated:** a source can be QA-mode traffic. Analytics does not have a way to know that impressions come from QA mode, so it shows them when the Target activity report is retrieved. The page states this is working as designed.
* **The same visitor counted in multiple experiences in Analytics:** the page gives three reasons. The Target profile expired but the Analytics cookie is still there. With `mbox3rdPartyId`, merging the anonymous visitor with the 3rd-party ID profile could put the visitor into a different experience. Analytics might track different devices as the same visitor differently than Target does, because the 3rd-party ID setup in Target is different than in Analytics.
* **Conversion rates per experience seem depressed for an Auto-Target activity:** the visit count increments for each experience seen, and any conversion is always attributed to the last experience that the visitor saw. This can artificially depress the per-experience conversion rates under the Targeted dimension in Adobe Analytics reports.

**Examples:**

* Applying a segment at the top of a panel, in the segment drop zone, applies it to all tables and visualizations in the panel, for example to see how the test performed for people in the UK.
* Persistence after the activity ends, with a 90-day expiration and the test active from January 1 through January 15: a user sees activity XYZ once on January 1 and has five page views. After returning on February 1 and viewing five more pages, the report shows XYZ with 1 instance, 10 page views, 2 visits and 1 unique visitor.

**Best practices:**

* View reports for an activity only for the time period in which the activity was live. The dates are set correctly by default when the activity is viewed in Analytics.
* For an Auto-Target activity, begin the reporting window from the start date of the activity.
* Stop the existing activity and create a new activity instead of changing the traffic allocation percentage after activation. Changing it impacts only new visitors and can cause inconsistent reporting in Analytics.

**Related pages:**

* Visitors merged with a 3rd-party ID (`mbox3rdPartyId`) counted in a different experience: Real-Time Profile Syncing for mbox3rdPartyID (c-target/c-visitor-profile/3rd-party-id.md)
* Advanced Settings not accessible for goal metrics: Metric definitions - A4T FAQ (c-integrating-target-with-mac/a4t/r-a4t-faq/a4t-faq-metric-definition.md)

**Personas:**

* **marketer:** Can analyze Target activities and experiences in Analysis Workspace, where the Analytics for Target panel shows lift and confidence for as many as three success metrics. Can apply a segment in the segment drop zone at the top of a panel. Can apply the Same Touch attribution model to the Activity Impressions and Activity Conversions columns. The page states that column-level segments are not currently supported within the Analytics for Target panel. Where: "FAQ".

**Onboarding:**

* **Level:** Intermediate, Experienced
* **First minimal step:** In the Target UI, select View in Analytics, then add the Activity Impressions column to the Analysis Workspace report.
* **Success check:** Activity impressions are counted accurately in Analysis Workspace when the Same Touch attribution model is applied to the Activity Impressions column.

+++

<!-- ai-section-version: 1 | source-hash: c4739845 -->
