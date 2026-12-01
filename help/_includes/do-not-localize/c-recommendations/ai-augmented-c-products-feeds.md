---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** Feeds import entities into Adobe Target Recommendations from CSV files, the Google Product Search feed format, or Adobe Analytics product classifications, and the page explains how to create a feed and monitor it through its status and status indicators.

**Intents:**

* Choose a source type to send entities: CSV, Google Product Feed, or Analytics Classifications.
* Create a feed from the Recommendations > Feeds > Create Feed path.
* Schedule how often a feed runs: Daily, Weekly, Every 2 Weeks, or Never.
* Monitor a feed through the Feeds list, the feed statuses, and the feed status indicators.
* Update an existing feed.
* Understand how long uploaded entities and entity attributes last before they expire.

**Glossary:**

* **Feed** *(product-specific)*: used to get entities imported into Adobe Target Recommendations, to pass entities, or to augment mbox data with information that is either unavailable on the page or is unsafe to send directly from the page.
* **Source type** *(product-specific)*: determines where Recommendations retrieves the entity data that builds your catalog. The source types are CSV, Google Product Feed, and Analytics Classifications.
* **CSV** *(product-specific)*: a .csv file that uses the Adobe proprietary CSV upload format and contains display information about the reserved and custom attributes for your products.
* **Google Product Search feed type** *(product-specific)*: a feed type that uses the Google format rather than the Adobe proprietary CSV format.
* **Analytics product classifications** *(product-specific)*: the Adobe Analytics Product classification, used as a source type to import entity data into Recommendations.
* **Host group** *(product-specific)*: an environment to which a feed can optionally belong. By default the feed belongs to all host groups, which ensures that items in this feed are available in any environment.
* **Green status indicator**: a green status dot shown when a feed successfully finishes indexing, indicating that the feed is in a successful state.
* **Yellow status indicator**: a yellow status dot shown when a feed or feed index is delayed by 25% of the feed frequency. For example, a yellow dot displays for a feed set to run daily if the index has not completed six hours after the scheduled time.
* **White status indicator**: a white status dot shown when a feed is not scheduled, indicating that the feed has not run yet.
* **Red status indicator**: a red status indicator shown if the feed fails to upload data to the server.

**Guardrails:**

* Uploaded entities and entity attributes expire after 61 days.
* Upload your feed file at least every 60 days to avoid a disruption to your recommendations activities. If an item is not included in a feed file (or other entity update method) at least once every 60 days, Target infers the item is no longer relevant and removes it from the catalog.
* Removing an item from your feed file does not remove that item from your catalog. To remove the item from the catalog, manually delete the item via the Target UI or API, or modify the item attributes (such as inventory) to ensure that the item is excluded from consideration.
* Data uploaded using the .csv file, Google Product Feed, or Analytics Product classification feed overwrites the existing entity attribute value in the database. For example, price values sent in the file overwrite price values set with an mbox request. The exception is the `categoryId` entity attribute, where the category values are appended instead of being overwritten, up to the 250-character limit.
* You cannot overwrite an existing value with a blank value.
* CSV: the .csv format supports up to 100 custom attributes. If you need more than 100 custom attributes, you can create a second feed file with a different set of custom attributes specified.
* CSV: do not enclose values in double quotes in your .csv file unless they are intentional. If you enclose values in double quotes, you must escape them by enclosing them in another set of double quotes. Double quotes that are not escaped prevent the recommendations feed from loading properly.
* Google Product Feed: a product page mbox is still required to display recommendations on that page or track product views for view-based algorithms.
* Google Product Feed: Google feeds do not support multiple values for a custom attribute.
* Analytics Classifications: updates to entity attributes incur an additional delay of up to 24 hours.
* Analytics Classifications: Target supports Product Classifications only, and the Analytics product SKU must map to the same level as the Recommendations `entity.id`.
* SFTP: passphrase-protected private keys are not supported, and a feed cannot be saved with one.
* SFTP: enter a bare host name or IP address, without an `sftp://` prefix, port, or path.
* SFTP: Adobe does not host an SFTP endpoint, so use a customer-hosted server.
* The feed time option is based on the time zone used in your browser. To use a time in a different time zone, you must calculate that time according to your time zone.

**Prerequisites and permissions:**

* Google Product Feed: the file must be .xml, .txt, or .tsv, follow the Google feed specification, and use the attributes defined by Google (the predefined Google attribute names).
* Google Product Feed: the server hosting the Google feed must allow the POST method.
* FTP location: FTP and FTPS must be set to use Passive FTP.
* FTPS: configure the server to accept Explicit FTPS connections.
* SFTP: authentication uses a password, an SSH private key, or both, and at least one is required.
* SFTP: the customer generates and owns the key pair, installs the public key in the SFTP user's `authorized_keys` file, then pastes the private key into Target as PEM text.
* SFTP: accepted key types are RSA, Ed25519, and ECDSA, in PEM, PKCS#8, or OpenSSH format.
* SFTP: the SFTP server must be reachable from the internet and allow inbound connections from Adobe Target's download addresses.

**Applicability:**

* SFTP applies in the Target Interface and the Recommendations API.
* SFTP does not apply in the legacy Recommendations Classic admin interface.

**Terminology:**

* Canonical name: Feeds
* Variants: entity feed; Google Product Search feed; Google Product Feed; Analytics Classifications; Analytics product classifications
* Acronym: COGS (Cost of Goods Sold)
* Acronym: FTPS (FTP with SSL)

**FAQ:**

* **What can be used to send entities to Recommendations with feeds?** Entities can be sent using CSV files, the Google Product Search feed format, and Adobe Analytics product classifications.
* **What happens when Target collects data using both an entity feed and an mbox?** The most recent data wins. Usually, the most recent data comes from an mbox, because it is viewed more often. If entity feed data and mbox data hit at the same time, the mbox data is used.
* **When do uploaded entities and entity attributes expire?** They expire after 61 days.
* **Does removing an item from a feed file remove it from the catalog?** No. To remove the item from the catalog, manually delete the item via the Target UI or API, or modify the item attributes (such as inventory) to ensure that the item is excluded from consideration.
* **Which update options are available on the Schedule step of a feed?** Daily, Weekly, Every 2 Weeks, and Never. Never means do not schedule an update, and you choose it if you do not want the feed to run.
* **How soon is a product available in the admin interface after a CSV upload?** A product is available in the admin interface approximately two hours after successfully uploading its entity.

**Troubleshooting:**

* `Partial Import Failed`: not all rows of the feed file were uploaded. Some rows were dropped due to incorrect formatting, field exceeded characters, and so forth. To update a feed, open the feed, make any desired changes, and click Save.
* `Sync Failed`: feed setup details could not be saved to Target. Try again.
* `Failed to Index`: the index operation failed. Try again.
* `Server Not Found`: FTP, SFTP or URL locations are invalid or otherwise unreachable.
* `Feed Imported Successfully at time`, when you do not see the expected changes: try again and refresh the page containing recommendations.

**Examples:**

* Entity data that feeds can pass in order to augment mbox data: margin and Cost of Goods Sold (COGS), which are unavailable on the page or unsafe to send directly from the page.
* CSV custom attribute: to upload attributes specific to your implementation, replace `CustomN` in the header row with the name of the attribute you want to use. In the page's example, `entity.Custom1` is replaced by `entity.availability`.
* CSV double quotes: the syntax `"Apples "Bananas" Grapes"",` is incorrect, and the syntax `"Apples ""Bananas"" Grapes""",` is correct.
* CSV sale price: because you cannot overwrite an existing value with a blank value, a common solution is to pass in an actual "NULL" or some other message, and then write a template rule to exclude items with that value.
* FTP port: you can manually specify a port on which to initiate the connection, for example `ftp://ftp.yoursite.com:2121`. If you do not specify a port, the default FTP or FTPS port is used.

**Best practices:**

* Your feed should run at least monthly to ensure that your catalog contents do not expire.
* Use the bulk upload method (CSV) to send display information if you do not have mboxes on your page, or if you want to supplement your display information with items that are not available on your site, for example inventory information that might not be published on your site.
* Analytics Classifications: importing entity data into Recommendations using Analytics product classifications is not the preferred method.

**Related pages:**

* For the entities that feeds let you pass: entities (c-recommendations/c-products/products.md)
* To make a feed belong to an environment (host group): Hosts (administrating-target/hosts.md)

**Personas:**

* **marketer:** Can create a feed from Recommendations > Feeds > Create Feed by naming it, selecting a Source Type (CSV, Google Product Feed or Analytics Classifications), choosing an update option (Daily, Weekly, Every 2 Weeks or Never) and a time to run, and optionally selecting a host group. The page states that the time option is based on the time zone used in the browser. Where: "Create a feed".
* **developer:** Can build a CSV feed file by replacing CustomN in the header row with the name of a custom attribute, for example entity.availability instead of entity.Custom1, and can use multi-value attributes and up to 100 custom attributes. The page states that if more than 100 custom attributes are needed, a second feed file with a different set of custom attributes can be created, and that categoryId values are appended up to the 250-character limit. Where: "CSV".

**Onboarding:**

* **Level:** Intermediate, Experienced
* **First minimal step:** In the Target interface, select Recommendations > Feeds > Create Feed.
* **Success check:** The Success status means that the file was found and parsed correctly, and its data is available only after indexing.
* **Previous:** To learn about the entities that feeds pass: entities (c-recommendations/c-products/products.md)
* **Next:** To make a feed belong to an environment (host group): Hosts (administrating-target/hosts.md)

+++

<!-- ai-section-version: 1 | source-hash: eb5d0994 -->
