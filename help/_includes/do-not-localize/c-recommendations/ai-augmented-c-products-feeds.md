---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** Feeds import entities into Adobe Target Recommendations from CSV files, the Google Product Search feed format, or Adobe Analytics product classifications, and the page explains how to create a feed and follow its status.

**Intents:**
* Choose between the CSV, Google Product Feed and Analytics Classifications source types.
* Create a feed with a schedule, a mapping and an optional host group.
* Read the Feeds list, the feed statuses and the status indicators.
* Understand how long uploaded entities last and how feed data interacts with mbox data.
* Understand what the Partial Import Failed status means.

**Glossary:**
* **Feed** *(product-specific)*: a way to get entities imported into Adobe Target Recommendations, or to augment mbox data with information that is unavailable on the page or unsafe to send directly from the page (for example margin or Cost of Goods Sold (COGS)).
* **CSV** *(product-specific)*: the Adobe proprietary CSV upload format, a .csv file with display information about the reserved and custom attributes of products.
* **Google Product Search feed** *(product-specific)*: a feed type that uses the Google format (.xml, .txt or .tsv files that follow the Google feed specification) instead of the Adobe proprietary CSV format.
* **Analytics product classifications** *(product-specific)*: the Adobe Analytics Product classification, the only classification available for recommendations.
* **Host group**: an environment to which a feed can belong; by default a feed belongs to all host groups.
* **Source Type**: the setting that determines where Recommendations retrieves the entity data that builds the catalog.

**Guardrails:**
* Uploaded entities and entity attributes expire after 61 days. If an item is not included in a feed file (or other entity update method) at least once every 60 days, Target infers the item is no longer relevant and removes it from the catalog.
* Removing an item from a feed file does not remove it from the catalog; delete it manually in the Target UI or API, or modify its attributes (such as inventory) so that it is excluded from consideration.
* Data uploaded with a .csv file, a Google Product Feed or an Analytics Product classification feed overwrites the existing entity attribute value. The exception is `categoryId`, where values are appended up to the 250-character limit.
* An existing value cannot be overwritten with a blank value; pass another value instead (for sale price, an actual "NULL" or another message, then use a template rule to exclude items with that value).
* The .csv format supports up to 100 custom attributes; for more, create a second feed file with a different set of custom attributes.
* Double quotes in a .csv file that are not intentional or not escaped (by enclosing them in another set of double quotes) prevent the recommendations feed from loading properly.
* Google feeds do not support multiple values for a custom attribute.
* With a Google feed, a product page mbox is still required to display recommendations on that page or to track product views for view-based algorithms.
* The server hosting a Google feed must allow the POST method.
* Target supports Product Classifications only for Analytics, and updates to entity attributes through Analytics classifications incur an additional delay of up to 24 hours.
* Passphrase-protected SFTP private keys are not supported, and a feed cannot be saved with one.

**Prerequisites and permissions:**
* FTP and FTPS: the server must be set to use Passive FTP; for FTPS, configure the server to accept Explicit FTPS connections.
* SFTP: at least one of a password or an SSH private key is required; the customer generates and owns the key pair, installs the public key in the SFTP user's `authorized_keys` file and pastes the private key into Target as PEM text (accepted types: RSA, Ed25519 and ECDSA, in PEM, PKCS#8 or OpenSSH format).
* SFTP: Adobe does not host an SFTP endpoint, so use a customer-hosted server that is reachable from the internet and allows inbound connections from Adobe Target's download addresses.
* Analytics Classifications: the Analytics product SKU must map to the same level as the Recommendations `entity.id`.

**Applicability:**
* SFTP applies in the Target Interface and the Recommendations API; it does not apply in the legacy Recommendations Classic admin interface.

**Terminology:**
* Canonical name: Feeds (Recommendations > Feeds), created with Create Feed.
* Source Type values (exact labels): CSV, Google Product Feed, Analytics Classifications.
* Variants: "Google Product Search feed" and "Google Product Feed" are both used on the page for the Google type.
* Acronym: COGS (Cost of Goods Sold), FTPS (FTP with SSL).
* Feed status values (exact labels): Syncing, Sync Failed, No Feed Run, Scheduled at *date and time*, Waiting for Download, Downloading Feed File, Importing Items, Feed Imported Successfully at *time*, Partial Import Failed, Failed to Index, Server Not Found.
* Schedule values: Daily, Weekly, Every 2 Weeks, Never.
* Feed status indicators: green, yellow, white and red status dots in the Status column.

**FAQ:**
* **How long do uploaded entities last?** Uploaded entities and entity attributes expire after 61 days, so the feed should run at least monthly and the feed file should be uploaded at least every 60 days.
* **What happens if an entity is sent by both a feed and an mbox?** The most recent data wins; if both hit at the same time, the mbox data is used.
* **Does removing an item from the feed file remove it from the catalog?** No; delete it manually in the Target UI or API, or modify its attributes so that it is excluded from consideration.
* **When is a product available after upload?** In the admin interface approximately two hours after successfully uploading its entity.
* **Do I need to submit my data to Google for a Google Product Search feed?** No; you can import your own data and schedule updates, provided the file uses the predefined Google attribute names.
* **When does a feed run?** After you create or edit a feed it runs immediately, then updates according to your settings; a Google feed runs when you save and activate it, then daily one hour later than the initial run time.

**Troubleshooting:**
* Sync Failed: feed setup details could not be saved to Target; try again.
* Failed to Index: the index operation failed; try again.
* Server Not Found: the FTP, SFTP or URL locations are invalid or otherwise unreachable.
* Partial Import Failed: not all rows of the feed file were uploaded (for example, rows dropped due to incorrect formatting or a field exceeding characters).

**Examples:**
* CSV custom attribute: in the header row, replace `entity.Custom1` with `entity.availability`.

**Related pages:**
* To learn about entities passed through feeds: entities (c-recommendations/c-products/products.md)
* To make a feed belong to an environment (host group): Hosts (administrating-target/hosts.md)

**Personas:**

* **marketer:** Can create a feed from Recommendations > Feeds > Create Feed and choose a Source Type (CSV, Google Product Feed or Analytics Classifications). Can set a schedule (Daily, Weekly, Every 2 Weeks or Never) and a run time, and optionally assign a host group. Can follow the feed in the Feeds list through its status and the green, yellow, white and red status indicators. The page states that uploaded entities and entity attributes expire after 61 days, so the feed should run at least monthly. Where: "Create a feed".
* **developer:** Can import entities with CSV files that support up to 100 custom attributes, with Google Product Search feeds (.xml, .txt or .tsv files), or with Analytics product classifications. For Analytics classifications, the Analytics product SKU must map to the same level as the Recommendations `entity.id`. Can configure FTP, FTPS or SFTP locations, including SFTP authentication with a password, an SSH private key, or both. The page states that data uploaded with a feed overwrites the existing entity attribute value, except for `categoryId`, which is appended up to the 250-character limit. Where: "Source types".

**Onboarding:**

* **Level:** Intermediate, Experienced
* **First minimal step:** Select Recommendations > Feeds > Create Feed in the Target interface and specify a descriptive name for your feed.
* **Success check:** The feed shows a green status indicator in the Status column when it successfully finishes indexing, and the Feed Imported Successfully status confirms that Target imported the feed file.
* **Previous:** To learn about the entities that feeds pass into Recommendations: entities (c-recommendations/c-products/products.md)
* **Next:** To make the feed belong to an environment (host group) rather than to all host groups: Hosts (administrating-target/hosts.md)

+++

<!-- ai-section-version: 1 | source-hash: 3bab3193 -->
