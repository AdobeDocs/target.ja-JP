---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** Explains how to check the algorithm status, preview the recommendations with a QA link or the CSV download, activate a Recommendations activity, and change settings in a live activity without disrupting it.

**Intents:**

* Check the status of the algorithm in the activity diagram on the Overview page of a Recommendations activity.
* Estimate how long the algorithm takes to run, depending on the behavioral data source (mboxes or Adobe Analytics).
* Preview recommendations with a QA link.
* Preview recommendations with the CSV download and read the file.
* Activate a Recommendations activity so that its status changes to Live.
* Change collections, criteria, promotions, or design settings in a live activity while avoiding disruption.

**Glossary:**

* **Results Ready** *(product-specific)*: algorithm status meaning the algorithm has returned results.
* **Results Not Ready** *(product-specific)*: algorithm status meaning the algorithm has not finished running.
* **Feed Failure** *(product-specific)*: algorithm status meaning the custom criteria feed file could not be retrieved.
* **QA link**: link, available in the Activity Location section of the Activity overview page, that displays the recommendations on the page using the QA link functionality of Adobe Target.
* **Download data**: option in the menu of the Activity overview page that downloads the results as a CSV file so that the specific recommended items can be audited.
* **Backup items**: items listed in a row that starts with an asterisk (*) in the CSV file. They display when the recommended items of the algorithm (criteria) cannot fill all the slots of a design.
* **Key-based algorithms**: algorithms based on a key value, such as People Who Viewed This, Viewed That. In the CSV file, the key values (the "This" items) are in the left-most column and the recommended items (the "That" items) are in the Recommendation_X columns.
* **Popularity-based algorithms (non-key-based)**: algorithms whose CSV file has a row of backup recommendations prefixed with an asterisk (*) and a separate row listing the recommendations based on the algorithm settings.
* **Live**: activity status reached after the activity is activated.

**Guardrails:**

* When mboxes is the behavioral data source, the algorithm can take up to 12 hours to run.
* When mboxes is the behavioral data source, an algorithm that is not modified is re-run automatically by Target every 12-48 hours, depending on the selected data range.
* When mboxes is the behavioral data source, changes to the criteria configuration generally cause the algorithm to re-run. Depending on the change, the previously computed recommendations might not be available until the re-run is complete. For larger changes, only backup or default content is available until the re-run is complete.
* When Adobe Analytics is the behavioral data source, the first time a report suite is used with a given lookback window, Target Recommendations can take from two to seven days to download the behavioral data from Analytics.
* Changing Recommendations collections, criteria, promotions, or design settings in a live activity might invalidate the algorithm results and change the status of an algorithm to Results Not Ready.
* QA mode is saved in a cookie and persists across pages. If QA mode is not exited, the QA results continue to display throughout the site. To exit QA mode, use the bookmarklet.
* While in QA mode, browsing the site does not affect the profile's Recently Viewed Items or Recently Purchased Items. This behavior is by design, to avoid unintentional pollution of production behavioral data.
* Results downloads are not available for activities that contain a User-Based Recommendations algorithm, or for criteria that use the Recently-Viewed Items recommendation logic.

**Prerequisites and permissions:**

* For the CSV download: a Results Ready status must display for at least one algorithm in the activity. Results are not available for download before then.
* To preview results from a Recently Viewed Items or User-Based Recommendations criteria in QA mode: first browse the site outside of QA mode, then use the same session to open a QA mode link.

**Applicability:**

* Applies: Recommendations activities, A/B Test activities, and Experience Targeting (XT) activities that contain Recommendations offers (preview before launch).

**Terminology:**

* Canonical name: Experience Targeting — Acronym: XT
* Canonical name: Adobe Target (also Target) — Acronym: AT
* Synonym: "algorithm" = "criteria" (the page writes "algorithm (criteria)").
* Variant: "Recently Viewed Items" (algorithm) and "Recently-Viewed Items" (recommendation logic) both appear on the page.
* Do not confuse: "Results Not Ready" (the algorithm has not finished running) ≠ "Feed Failure" (the custom criteria feed file could not be retrieved).

**FAQ:**

* **How long does the algorithm take to run?** With mboxes as the behavioral data source, it can take up to 12 hours. With Adobe Analytics, the first use of a report suite with a given lookback window can take from two to seven days.
* **What are the possible algorithm statuses?** Results Ready, Results Not Ready, and Feed Failure.
* **Which algorithms give results quickly for a preview?** Recently Viewed Items requires no offline algorithm run and returns results instantly. Top Viewed and Top Sellers based on mbox data generally produce results very quickly.
* **Why does the Recently Viewed Items of a profile not change in QA mode?** While in QA mode, browsing the site does not affect the profile's Recently Viewed Items or Recently Purchased Items. This behavior is by design.
* **Can I download results for any algorithm?** No. Results downloads are not available for activities that contain a User-Based Recommendations algorithm, or for criteria that use the Recently-Viewed Items recommendation logic.
* **How do I change a live activity without disruption?** The recommended approach is to modify a copy of the activity and then replace the original.

**Troubleshooting:**

* `Error while fetching recommendation data file.`: the Download data option might fail with this error for activities with very large result sets. It happens when the generated CSV exceeds the response size that the user interface can return in a single download.

**Examples:**

* In the CSV file example, the recommended items are listed from left to right, in this example the most frequently viewed, and only the Production environment has recommendations.
* People Who Viewed This, Viewed That: the recommended items depend on the item that the visitor is currently viewing, and the catalog can contain thousands or millions of different items, so downloading the results allows the specific recommended items to be audited.

**Best practices:**

* Recommended: to avoid disrupting a live activity, modify a copy of the activity and then replace the original.
* Alternative approach when the historical reporting results must be retained in the same activity: duplicate the activity, modify the duplicate, then swap the settings and criteria to the original activity. This approach might cause a temporary disruption to the availability of the recommendations.
* Top Viewed and Top Sellers algorithms based on mbox data are good options to preview a design change or to confirm that behavioral data is being collected correctly.

**Related pages:**

* For the Recommendations offers that the activities contain: Recommendations offers (c-recommendations/recommendations-as-an-offer.md)
* To preview the recommendations once the algorithm has results ready: QA link (c-activities/c-activity-qa/activity-qa.md)
* To exit QA mode: bookmarklet (c-activities/c-activity-qa/activity-qa-bookmark.md)
* For the timing of new or edited criteria and of ongoing algorithm runs when Analytics is the data source: Data Source (c-recommendations/c-algorithms/create-new-algorithm.md)
* For the items that display when the recommended items cannot fill all the slots of a design: backup items (c-recommendations/c-algorithms/backup-recs.md)

**Personas:**

* **marketer:** Can check the algorithm status (Results Ready, Results Not Ready, Feed Failure) on the Overview page of a Recommendations activity. Can preview the recommendations with a QA link from the Activity Location section, or with the Download data option, which gives a CSV file of the recommended items. Can activate the activity so that its status changes to Live. Can modify a copy of a live activity and then replace the original. The page states that the algorithm can take up to 12 hours to run with mboxes. With Adobe Analytics, the first use of a report suite with a given lookback window can take from two to seven days. Results downloads are not available for activities that contain a User-Based Recommendations algorithm. Where: "Preview and launch your Recommendations activity".

**Onboarding:**

* **Level:** Intermediate
* **First minimal step:** Check the algorithm status in the activity diagram on the Overview page of the Recommendations activity.
* **Success check:** The status Results Ready is displayed, which means the algorithm has returned results, and after you activate the activity its status changes to Live.

+++

<!-- ai-section-version: 1 | source-hash: 08cb7a82 -->
