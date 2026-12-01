---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** This page answers frequently asked questions about Adobe Target Recommendations activities: data and APIs, update timing, criteria, designs and promotions, troubleshooting, and known issues.

**Intents:**

* Find out whether Recommendations objects and visual offers can be managed through the Target APIs.
* Find the size limits and recommendations for API calls that insert or update products and for feed CSV file uploads.
* Find how long item, configuration and user behavior updates take to be reflected on the site.
* Understand why some criteria are not available for selection in the algorithm picker and what the Filter Incompatible Criteria setting does.
* Troubleshoot recommendations that are not shown, the NO_CONTENT response, a collection that goes to zero (0), and a failed Download data action.

**Glossary:**

* **Recommendations objects** *(product-specific)*: Criteria, Designs, Collections, and Exclusions.
* **Standard attribute weighting** *(product-specific)*: applies to most criteria types, not only Content Similarity, and gives more weight to certain attribute values.
* **Content similarity attribute weighting** *(product-specific)*: applies to Content Similarity criteria only; this weighting is more dynamic and is based on the current "recommendation key" (the currently viewed item).
* **Filter Incompatible Criteria** *(product-specific)*: a setting, available under Administration > Recommendations, that controls the intelligent filtering of the algorithm picker.
* **Legacy Recommendations activity** *(product-specific)*: a Recommendations activity created before October 2016.
* **Imported feed file** *(product-specific)*: a feed file is considered imported when its status changes from "Importing Items" to "Preparing Search Index Updates". Catalog Search is up to date when the feed status changes to "Updates Completed".

**Guardrails:**

* Target imposes a 50-MB post limit at the application level, but only when the `application/x-www-form-urlencoded` content type header is passed.
* For a feed CSV file upload, there is no hard limit on the number of rows or on the file size.
* The maximum number of custom attribute columns is 100, and custom attributes are limited to 4096 characters.
* Recommendations activities with visual offers created in the Target UI cannot be managed with the Target APIs. These activities display in the Activities list, but they cannot be read or updated (with GET or PUT).

**Applicability:**

* The Filter Incompatible Criteria setting applies to activities created in the Visual Experience Composer (VEC) only. It does not apply to activities created in the Form-Based Experience Composer, because Target does not have location context.
* An algorithm created in Recommendations Classic is not supported in Recommendations Premium.

**Terminology:**

* Canonical name: Adobe Target Recommendations
* Variants: "Adobe Recommendations Classic" = "Recommendations Classic"
* Acronym: VEC (Visual Experience Composer)
* Acronym: MCID (Marketing Cloud ID)
* Acronym: ECID (Experience Cloud ID)
* Do not confuse: "standard attribute weighting" ≠ "content similarity attribute weighting"

**FAQ:**

* Do Recommendations objects created through the API display in the Target UI? Yes. Recommendations objects (Criteria, Designs, Collections, and Exclusions) created through the API are available in the UI, and can be edited through the API or the Target UI.
* Can 50,000 products be updated in one call to insert or update products instead of a feed? A single call with 50,000 products can be attempted. If the call fails, it can be split into batches.
* How long does it take for updates to items in the catalog to be reflected on the site? The time frame and results vary, depending on how the items are updated. For example, item attributes updated through an mbox or the API are reflected in Recommendations within 15 minutes and in Catalog Search after the catalog index (3-8 hours), while item attributes updated through a feed are reflected in Recommendations after the feed ingest (2-8 hours). Changes to item attributes used in the collection rules of the activity are not reflected until the next algorithm run (within 12-24 hours). A change to the promotion settings can take up to five hours to be reflected on the site, and a change to other criteria settings might not be reflected until the next algorithm run.
* Do recommendations based on recently viewed items persist across multiple devices for a single visitor? When the session ends (generally when it expires after 30 minutes of no activity), the session state, including the recently viewed items, is persisted to a more permanent profile storage in the same geographic edge. Subsequent sessions from different devices can then access these recently viewed items, as long as the new session is linked to the customer profile through the same MCID, ECID, or CustomerID or `mbox3rdPartyId`. If a visitor has two active sessions at the same time, the recently viewed items on one device do not update the recently viewed items on the other device, unless the devices are forced to share the session ID.
* Can an entity be dynamically excluded? Yes. Entity IDs for the entities to exclude from the recommendations can be passed in the query string, and the `excludedIds` mbox parameter enables the exclusion functionality. The exclusion is performed for the current Target call only.
* Must the mbox name be specified when creating Recommendations criteria, promotions, or template testing rules? No. When a criteria, promotion, or template testing rule is created based on an mbox parameter, `mboxParameter` no longer prompts for `mboxName`, so the mbox name is now optional.

**Troubleshooting:**

* Catalog Search does not show the correct results when searching on a custom attribute with a numeric value: the results treat the attribute as a string instead of a numeric value. No functionality is currently available that allows customers to change the type of an attribute. To make a change, open a customer issue that references the attributes whose type must change from string to numeric.
* Not all criteria, including custom criteria, are available for selection when creating a Recommendations activity: the available criteria depend on the current category. If the location where the criteria is applied does not contain the category ID, certain criteria are not available in the algorithm picker. If a location where the category ID is present in the mbox is used, the criteria picker contains all applicable criteria. If the Filter Incompatible Criteria setting is not enabled, Target does not filter the algorithms in the algorithm picker, and all algorithms are displayed. If the setting is enabled, in VEC activities, Target displays algorithms based on `currentItem|currentCategory`, if the respective values are present on that location, and the non-compatible algorithms can still be viewed by clearing the Compatible check box while selecting criteria. Target does not display the Compatible check box when both the entityId and the category ID are present on the location, when mbox.js version 55 or earlier is used, when no mbox call is fired from the page, or when Target parameters are not defined.
* Special characters break an array: use escaped values in JavaScript. Quotation marks ( " ) can break the array.
* A legacy Recommendations activity cannot be saved after a new audience is defined: ensure that the audience has a unique name. If the audience has the same name as an existing audience, the legacy Recommendations activity cannot be saved.
* Target is sometimes unable to show recommendations: this happens because of the low number of available recommendations. Runtime filtering (for example, inventory or mbox attribute matching) is applied after the 3x values are generated, so fewer than 3x values can remain at delivery time. To mitigate this situation, increase the number of entities in the design by hiding other entities. JavaScript can be used at the beginning of the design to increase the number of requested entities (in the page example, the requested entity count is 30 (3x10)).
* The NO_CONTENT response is sometimes returned in the Recommendations content trace: NO_CONTENT is returned when recommendations are unavailable for the requested algorithm and key combination. This situation generally occurs when backups are disabled for the algorithm and one or more of the following conditions is also true.
  * Results are not yet ready. This situation typically occurs when a newly created activity is first saved, or after configuration changes are made to the collection, criteria, or promotions used in the activity.
  * Results are ready, but not yet cached at the nearest edge server for the requested algorithm and key combination. The request initiates a caching operation, so this issue resolves after a few page reloads or after a few minutes.
  * Results are ready, but not available for the provided key value. This situation typically occurs when recommendations are requested for an item that was added to the catalog after the most recent algorithm run. It resolves after the next algorithm run.
  * Partial template rendering is disabled and not enough results are available to fill the template. This situation typically occurs with a dynamic inclusion rule that aggressively filters many items from the possible results. To avoid this situation, enable backups and do not apply the inclusion rule to backups, or use the criteria in sequence with a less aggressively filtered criteria.
* A collection in Recommendations goes to zero (0): consider the following when a collection that previously was not at zero goes to zero. Resave the collection and check whether the number updates (resaving reruns all algorithms that use that collection). Check that the right environment is displayed in the Default Host Group setting in the Product Catalog section under Administration > Recommendations. Check that the index is up to date under Recommendations > Catalog Search; the index can be refreshed as needed. Check whether something changed in the feed or the data layer that resulted in the entities no longer matching the collection rules, and make sure the case matches (the rules are case-sensitive). Check whether the feed ran successfully, or whether someone changed the FTP directory, the password, and so forth. Target does not delay delivery updates to wait for the UI updates to be in sync.
* The Download data action fails in a Recommendations activity, and the Target user interface might display the error `Error while fetching recommendation data file.`: this error typically occurs when the activity has a very large result set. The generated CSV exceeds the response size that can be returned through the user interface in a single download. The recommendation data itself is intact. Only the in-browser download path cannot deliver a file of that size.
* Known issue: when Target returns a JSON offer with `getOffer()`, it returns a type of JSON, while a JSON Recommendations design returns a type of HTML.
* Known issue: expired entities are correctly expired after 60 days of receiving no updates through a feed or the API, but they are not removed from the Catalog Search index after expiration. Entities deleted through a feed or the API are also not currently removed from the Catalog Search index. (IRI-857)
* Known issue: Recommendations offers in A/B and Experience Targeting activities do not show a visual preview of the Recommendations tray. (TGT-33426)
* Known issue: the Custom Criteria feed status displayed in the criteria list (card) view is refreshed every ten minutes, and might be more than ten minutes out of date in rare circumstances. The status displayed in the Custom Criteria edit view is fetched in real time and is always up to date. (TGT-35896, TGT-36173)

**Examples:**

* Standard attribute weighting: in the page example, Nike products get a bump in the output recommendations.
* Content similarity attribute weighting: in the page example (brand x 16), a visitor who views Nike sneakers is more likely to be recommended other Nike products (not necessarily only sneakers) than competitors' sneakers, and a visitor who views Adidas sneakers is more likely to be recommended Adidas products.
* Recommending only new articles or videos (for example, articles that are fewer than 60 days old): pass the article publish date, in YYYYMMDD format, as a custom entity attribute; create a profile script that returns today's date minus 60 days, also in YYYYMMDD format; use a dynamic inclusion rule in the criteria so that `publish date > today's date minus 60 days`. This example could also be accomplished with parameter matching, by passing the `priorDate60` value as an mbox parameter.

**Best practices:**

* For an API call that inserts or updates products, Adobe recommends batches of 5,000 or 10,000 products to decrease the likelihood of a timeout due to system load.
* For a feed CSV file upload, as a best practice, Adobe recommends limiting the CSV file to 1 GB to avoid failures during the upload. A file that exceeds 1 GB can ideally be split into multiple feed files.

**Related pages:**

* For other limits on the length of required columns for a feed CSV file upload: Target Limitations page (r-troubleshooting-target/target-limits.md)
* For more information about the differences between Recommendations Classic and Recommendations Premium: Recommendations Classic versus Recommendations activities in Target Premium (c-recommendations/c-recommendations-faq/recommendations-classic-versus-recommendations-activities-target-premium.md)
* To see what is in the system at the time a request comes in when a collection goes to zero (0): mboxTrace (c-activities/c-troubleshooting-activities/content-trouble.md)

**Personas:**

* **marketer:** Can view the non-compatible algorithms in the algorithm picker by clearing the Compatible check box while selecting criteria. When the Filter Incompatible Criteria setting is enabled in Visual Experience Composer (VEC) activities, Target displays algorithms based on `currentItem|currentCategory`, if the respective values are present on the selected location, so only the compatible algorithms are shown by default. Target does not display the Compatible check box in these cases: both the entityId and the category ID are present on the location; mbox.js version 55 or earlier is used; no mbox call is fired from the page; Target parameters are not defined. Can control the intelligent filtering of the algorithm picker with the Filter Incompatible Criteria setting under Administration > Recommendations. The page states that the Filter Incompatible Criteria setting applies to activities created in the Visual Experience Composer (VEC) only. Where: "Criteria, designs, and promotions".
* **developer:** Can pass the entity IDs to exclude from the recommendations with the `excludedIds` mbox parameter, a list of comma-separated entity IDs. Can append the `&excludes=${mbox.excludedIds}` token to the offer content URL. The page states that the exclusion is performed for the current Target call only. Where: "Criteria, designs, and promotions".

**Onboarding:**

* **Level:** Intermediate
* **First minimal step:** Resave the collection and check whether the number updates when a collection in Recommendations that previously was not at zero goes to zero.

+++

<!-- ai-section-version: 1 | source-hash: 949cb498 -->
