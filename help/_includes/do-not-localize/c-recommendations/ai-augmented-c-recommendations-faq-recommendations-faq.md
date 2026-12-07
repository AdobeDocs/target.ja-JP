---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** This FAQ answers common questions about Adobe Target Recommendations activities: data and APIs, update timing, criteria, designs and promotions, troubleshooting, and known issues.

**Intents:**

* Find out whether Recommendations objects and activities created in the Target UI or through the API can be viewed and managed in both places.
* Find out how long updates to catalog items, activity configuration, and user behavior take to be reflected on the site.
* Understand why criteria are missing from the algorithm picker and how the Filter Incompatible Criteria setting works.
* Find out how to exclude entities dynamically, recommend only new articles or videos, and handle special characters that break an array.
* Diagnose cases where Target cannot show recommendations, a NO_CONTENT response, a collection that goes to zero (0), or a failed Download data action.
* Check the known issues of Recommendations activities.

**Glossary:**

* **Recommendations objects** *(product-specific)*: Criteria, Designs, Collections, and Exclusions.
* **Catalog Search** *(product-specific)*: The page reached through Recommendations > Catalog Search. It displays the most recent Catalog Search index update time.
* **Algorithm run** *(product-specific)*: The offline processing that incorporates the aggregate behavior of users. Runs are scheduled every 12 hours for 1-2 day algorithms and every 24 hours for 7+ day algorithms.
* **Filter Incompatible Criteria** *(product-specific)*: A setting that controls the intelligent filtering of the algorithm picker. It is available under Administration > Recommendations.
* **Compatible check box**: A check box in the criteria selection screen. Clearing it shows the algorithms that are not compatible with the selected location.
* **Standard attribute weighting**: A weighting that gives more weight to certain attribute values. It applies to most criteria types, not only Content Similarity.
* **Content similarity attribute weighting**: A more dynamic weighting, based on the current recommendation key (the currently viewed item). It applies to Content Similarity criteria only.
* **excludedIds**: The mbox parameter that points to a list of comma-separated entity IDs to exclude from the recommendations.
* **Legacy Recommendations activity**: A Recommendations activity created before October 2016.
* **NO_CONTENT**: A response sometimes returned in the Recommendations content trace when recommendations are unavailable for the requested algorithm and key combination.

**Guardrails:**

* Target imposes a 50-MB post limit at the application level, but only when the `application/x-www-form-urlencoded` content type header is passed.
* There is no hard limit on the number of rows or on the file size for a feed CSV file upload.
* The maximum number of custom attribute columns is 100 (hard limit). Custom attributes are limited to 4096 characters. Other limits on the length of required columns are on the Target Limitations page.
* No functionality is currently available that allows customers to change the type of an attribute.
* Recommendations activities with visual offers created in the Target UI cannot be managed with the Target APIs. They cannot be read or updated (with GET or PUT).
* An algorithm created in Recommendations Classic is not supported in Recommendations Premium.
* Target does not directly support sharing a session ID across multiple devices. The customer must manage this ID sharing.
* The exclusion by the `excludedIds` parameter is performed for the current Target call only. If too many entities are excluded, recommendations behave as if there are not enough entities to fill the recommendation template.
* Expired entities are expired after 60 days of receiving no updates through a feed or the API.

**Applicability:**

* The Filter Incompatible Criteria setting applies to activities created in the Visual Experience Composer (VEC) only.
* The Filter Incompatible Criteria setting does not apply to activities created in the Form-Based Experience Composer, because Target does not have location context.

**Terminology:**

* Canonical name: Visual Experience Composer — Acronym: VEC
* Identifiers used for linking a session to the customer profile: Marketing Cloud ID (MCID), Experience Cloud ID (ECID), CustomerID, `mbox3rdPartyId`.
* Feed statuses: "Importing Items", "Preparing Search Index Updates", "Updates Completed".
* Do not confuse: "standard attribute weighting" ≠ "content similarity attribute weighting".
* Do not confuse: Recommendations Classic ≠ Recommendations Premium.

**FAQ:**

* **Do Recommendations objects created through the API display in the Target UI?** Yes. Criteria, Designs, Collections, and Exclusions created through the API are available in the UI, and can be edited through the API or the Target UI.
* **Can visual offers created in the Target UI be managed with the Target APIs?** No. These activities display in the Activities list, but they cannot be read or updated (with GET or PUT).
* **How long does it take for updates to items in the catalog to be reflected on the site?** The time frame depends on how the items are updated. Item attributes updated through an mbox or the API are reflected in Recommendations within 15 minutes, and in Catalog Search after the catalog index (3-8 hours). Item attributes updated through a feed are reflected after the feed ingest (2-8 hours), and in Catalog Search within 5-16 hours in total. An item added through an mbox or the API appears in Recommendations after the next algorithm run.
* **How long does it take for a change to the configuration of a Recommendations activity, offer, promotions, or criteria settings to be reflected on the site?** A change to the promotion settings can take up to five hours. A change to other criteria settings might not be reflected until the next algorithm run. These changes trigger an algorithm run, which can take up to 24 hours to complete.
* **How long does it take for the behavior of a user to be reflected in the recommendations that other users receive?** The behavior of users in aggregate is incorporated into the offline algorithm processing, which occurs with every algorithm run, every 12-24 hours.
* **Do recommendations based on recently viewed items persist across multiple devices for a single visitor?** Subsequent sessions from different devices can access the recently viewed items after the session ends (generally when it expires after 30 minutes of no activity), as long as the new session is linked to the customer profile through the same MCID, ECID, or CustomerID or `mbox3rdPartyId`. If a visitor has two active sessions at the same time, the recently viewed items on one device do not update the other device, unless the devices are forced to share the session ID. When testing this behavior, allow 35 minutes for the session to expire.
* **Must the mbox name be specified when creating Recommendations criteria, promotions, or template testing rules?** No. The mbox name is now optional, and the criteria, promotion, or template testing rule works based on the parameter across all mboxes that pass that parameter.

**Troubleshooting:**

* **Catalog Search does not show the correct results when searching on a custom attribute with a numeric value:** The results treat the attribute as a string instead of a numeric value. The page says to open a customer issue that references the attributes whose type must change from string to numeric.
* **Not all criteria, including custom criteria, are available for selection:** The available criteria depend on the current category. If the location where the criteria is applied does not contain the category ID, certain criteria are not available in the algorithm picker. Using a location where the category ID is present in the mbox makes the criteria picker contain all applicable criteria.
* **A legacy Recommendations activity cannot be saved after a new audience is defined:** The audience has the same name as an existing audience. Ensure that the audience has a unique name.
* **Special characters break an array:** Quotation marks ( " ) can break the array. The page says to use escaped values in JavaScript.
* **Target is sometimes unable to show recommendations:** The cause is the low number of available recommendations. The number of values generated for each criteria is three times the number of entities specified in the design, and runtime filtering is applied after the 3x values are generated. To mitigate this situation, increase the number of entities in the design by hiding other entities.
* **NO_CONTENT in the Recommendations content trace:** Recommendations are unavailable for the requested algorithm and key combination, generally when backups are disabled for the algorithm and one or more of these conditions is true: results are not yet ready; results are ready but not yet cached at the nearest edge server (this resolves after a few page reloads or after a few minutes); results are ready but not available for the provided key value (this resolves after the next algorithm run); partial template rendering is disabled and not enough results are available to fill the template. For the last condition, enable backups and do not apply the inclusion rule to backups, or use the criteria in sequence with a less aggressively filtered criteria.
* **A collection in Recommendations goes to zero (0):** Resave the collection, which reruns all algorithms that use that collection. Check the Default Host Group setting in the Product Catalog section, check that the index is up to date in Catalog Search, check whether something changed in the feed or the data layer (the collection rules are case-sensitive), check whether the feed ran successfully, and use mboxTrace to see what is in the system when a request comes in.
* **The Download data action fails with `Error while fetching recommendation data file.`:** This error typically occurs when the activity has a very large result set. The generated CSV exceeds the response size that can be returned through the user interface in a single download. The recommendation data itself is intact.
* **Known issue:** A JSON Recommendations design returns a type of HTML, whereas Target returns a type of JSON for a JSON offer with `getOffer()`.
* **Known issue (IRI-857):** Expired entities, and entities deleted through a feed or the API, are not removed from the Catalog Search index.
* **Known issue (TGT-33426):** Recommendations offers in A/B and Experience Targeting activities do not show a visual preview of the Recommendations tray.
* **Known issue (TGT-35896, TGT-36173):** The Custom Criteria feed status in the criteria list (card) view is refreshed every ten minutes, and might be more than ten minutes out of date in rare circumstances. The status in the Custom Criteria edit view is always up to date.

**Examples:**

* Recommend only articles that are fewer than 60 days old: pass the article publish date, in YYYYMMDD format, as a custom entity attribute; create a profile script that returns today's date minus 60 days, also in YYYYMMDD format; use a dynamic inclusion rule in the criteria so that `publish date > today's date minus 60 days`. The same example could also be accomplished with parameter matching, by passing the `priorDate60` value as an mbox parameter.
* Exclude items already in the shopping cart: pass the entity IDs in the `excludedIds` mbox parameter, for example `mboxCreate(..., "excludedIds=1,2,3,4,5")`.
* Standard attribute weighting: Nike products get a bump in the output recommendations. Content similarity attribute weighting (brand x 16): a visitor who views Nike sneakers is more likely to be recommended other Nike products than competitors' sneakers.

**Best practices:**

* Adobe recommends batches of 5,000 or 10,000 products to decrease the likelihood of a timeout due to system load, if a single call with 50,000 products fails.
* Limiting the CSV file to 1 GB is a best practice (recommended) to avoid failures during the upload. A CSV file that exceeds 1 GB can ideally be split into multiple feed files.

**Related pages:**

* Other limits on the length of required columns: Target Limitations page (r-troubleshooting-target/target-limits.md)
* Differences between the two solutions, Recommendations Classic and Recommendations Premium: Recommendations Classic versus Recommendations activities in Target Premium (c-recommendations/c-recommendations-faq/recommendations-classic-versus-recommendations-activities-target-premium.md)
* See what is in the system at the time a request comes in: mboxTrace (c-activities/c-troubleshooting-activities/content-trouble.md)

**Personas:**

* **marketer:** Can use the Filter Incompatible Criteria setting under Administration > Recommendations to filter the algorithm picker in Visual Experience Composer (VEC) activities. Can clear the Compatible check box to view non-compatible algorithms. Can resave a collection that goes to zero (0), check the Default Host Group setting, and check how old the Catalog Search index is. The page states that the Filter Incompatible Criteria setting does not apply to activities created in the Form-Based Experience Composer. Where: "Criteria, designs, and promotions".
* **developer:** Can create Recommendations objects (Criteria, Designs, Collections, and Exclusions) through the API and edit them through the API or the Target UI. Can exclude entities with the `excludedIds` mbox parameter, for example `mboxCreate(..., "excludedIds=1,2,3,4,5")`. The page states that Target imposes a 50-MB post limit when the `application/x-www-form-urlencoded` content type header is passed. Where: "Data and APIs".

**Onboarding:**

* **Level:** Intermediate
* **First minimal step:** Select Administration > Recommendations to access the Filter Incompatible Criteria setting.
* **Success check:** The most recent Catalog Search index update time is displayed on the Catalog Search page.
* **Next:** Differences between the two solutions, Recommendations Classic and Recommendations Premium: Recommendations Classic versus Recommendations activities in Target Premium (c-recommendations/c-recommendations-faq/recommendations-classic-versus-recommendations-activities-target-premium.md); Other limits on the length of required columns: Target Limitations page (r-troubleshooting-target/target-limits.md)

+++

<!-- ai-section-version: 1 | source-hash: 2d6f2004 -->
