---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** This page explains how to check the algorithm status, preview the recommendations with a QA link or the CSV download, and activate a Recommendations activity, and how to avoid disruptions when changing the settings of a live activity.

**Intents:**

* Check the status of the algorithm of a Recommendations activity.
* Estimate how long the algorithm takes to run, depending on the behavioral data source.
* Preview recommendations with a QA link.
* Preview recommendations by downloading the results as a CSV file.
* Activate, deactivate or archive a Recommendations activity.
* Change the settings of a live Recommendations activity while avoiding disruptions.

**Glossary:**

* Results Ready *(product-specific)*: algorithm status meaning that the algorithm has returned results.
* Results Not Ready *(product-specific)*: algorithm status meaning that the algorithm has not finished running.
* Feed Failure *(product-specific)*: algorithm status meaning that the custom criteria feed file could not be retrieved.
* QA link *(product-specific)*: link that uses the QA functionality of Adobe Target to display the recommendations on the page. QA links are available in the Activity Location section of the Activity overview page.
* QA mode *(product-specific)*: Target mode that is saved in a cookie and persists across pages.
* Backup items *(product-specific)*: items displayed when the recommended items of the algorithm (criteria) cannot fill all the slots of a design. In the CSV file, a row that starts with an asterisk (*) lists them.
* Key-based algorithm: an algorithm based on a key value, such as People Who Viewed This, Viewed That. The key values (the "This" items) are in the left-most column of the CSV file and the recommended items (the "That" items) are in the Recommendation_X columns.

**Guardrails:**

* Results are not available for download before a Results Ready status displays for at least one algorithm in the activity.
* Results downloads are not available for activities that contain a User-Based Recommendations algorithm, or for criteria that use the Recently-Viewed Items recommendation logic.

**Applicability:**

* Applies to Recommendations, A/B Test, and Experience Targeting (XT) activities that contain Recommendations offers.

**Terminology:**

* Canonical name: Recommendations activity
* Acronym: XT (Experience Targeting)
* Variants: criteria (algorithm), as in "the recommended items of the algorithm (criteria)"

**FAQ:**

* How long can the algorithm take to run after an activity is created? The algorithm might take a few hours to run. When mboxes is the behavioral data source, the algorithm can take up to 12 hours to run. When Adobe Analytics is the behavioral data source, Target Recommendations can take from two to seven days to download the behavioral data the first time a report suite is used with a given lookback window.
* Which factor has the largest impact on the time the algorithm takes to run? The behavioral data source has the largest impact on processing time.
* Does the algorithm re-run when the criteria configuration changes? Changes to the criteria configuration generally cause the algorithm to re-run. For larger changes, only backup or default content is available until the re-run is complete. An algorithm that is not modified is re-run automatically by Target every 12-48 hours, depending on the selected data range.
* Does browsing the site in QA mode affect the Recently Viewed Items or Recently Purchased Items of the profile? No. This behavior is by design, to avoid unintentional pollution of production behavioral data. To preview results from a Recently Viewed Items or User-Based Recommendations criteria, first browse the site outside of QA mode, then use the same session to open a QA mode link.
* How is QA mode exited? If QA mode is not exited, the QA results continue to display throughout the site. To exit QA mode, use the bookmarklet.
* What happens when an activity is activated? Activating the activity launches it, and its status changes to Live after a few seconds to a couple of minutes.

**Troubleshooting:**

* `Error while fetching recommendation data file.`: the Download data option might fail with this error for activities with very large result sets. This happens when the generated CSV exceeds the response size that the user interface can return in a single download.

**Best practices:**

* To avoid disrupting a live activity when changing collections, criteria, promotions, or design settings, the recommended approach is to modify a copy of the activity and then replace the original.

**Related pages:**

* To understand Recommendations offers contained in the activities that can be previewed: Recommendations offers (c-recommendations/recommendations-as-an-offer.md)
* For the timing of new or edited criteria and of ongoing algorithm runs when Analytics is the data source: Data Source (c-recommendations/c-algorithms/create-new-algorithm.md)
* To preview the results once the algorithm has results ready: QA link (c-activities/c-activity-qa/activity-qa.md)
* To exit QA mode: bookmarklet (c-activities/c-activity-qa/activity-qa-bookmark.md)
* To understand the backup items listed in the CSV file: backup items (c-recommendations/c-algorithms/backup-recs.md)

**Personas:**

* **marketer:** Can preview recommendations by downloading the results as a CSV file. On the Activity overview page, select the menu icon in the upper-right corner, then select Download data, once a Results Ready status displays for at least one algorithm. A row that starts with an asterisk (*) lists backup items. The page states that results downloads are not available for activities that contain a User-Based Recommendations algorithm, or for criteria that use the Recently-Viewed Items recommendation logic. Where: "Preview with the CSV download".

**Onboarding:**

* **Level:** Intermediate
* **First minimal step:** Check the algorithm status, listed with the criteria in the activity diagram on the Overview page of the Recommendations activity.
* **Success check:** The Results Ready status means that the algorithm has returned results.
* **Next:** Preview the results once the algorithm has results ready: QA link (c-activities/c-activity-qa/activity-qa.md)

+++

<!-- ai-section-version: 1 | source-hash: ee709d56 -->
