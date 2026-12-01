---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** Customer Attributes in the Adobe Experience Cloud People service let enterprises use customer data from Customer Relationship Management (CRM) databases for content targeting in Adobe Target.

**Intents:**

* Understand how Customer Attributes bring CRM data to Target through the Experience Cloud.
* Follow the Customer Attributes workflow for Target: create a data file, create the attribute source and upload the data file, validate the schema, then configure subscriptions and activate the attribute source.
* Use customer attributes in Target to create targeting audiences or profile scripts.
* Pass `mbox3rdPartyId` on a website, or use the Experience Cloud ID service, so that customer attributes can be used for targeting.
* Identify and resolve frequently encountered issues with customer attributes in Target.

**Glossary:**

* **Customer Attributes** *(product-specific)*: a feature of the People service, part of the Adobe Experience Cloud, that provides enterprises a tool to push their customer data to the Experience Cloud platform.
* **Alias Id** *(product-specific)*: a unique ID, specified when creating the attribute source, to be used in your Customer Attribute code in `VisitorAPI.js`.

**Guardrails:**

* Adobe does not guarantee that 100% of customer attribute (visitor profile) data from CRM databases will be onboarded to the Experience Cloud and be available for targeting in Target. In the current design, up to 0.1% of large production batches might not be onboarded.
* The lifetime of Customer Attributes data imported from the Experience Cloud to Target depends on the lifetime of the visitor profile, which is 14 days by default.
* The data source name and the attribute name cannot contain a period.
* The data file must comply with the file Upload Requirements.
* The maximum file size for each upload using the HTTP method is 100 MB.
* The maximum file size for each upload using the FTP method is 4 GB.
* The number of attributes allowed to subscribe is 5 for Target Standard and 200 for Target Premium.
* When the `vst.*` parameters are the only thing identifying the visitor, the existing "authenticated" profile is not fetched as long as `authState` is UNAUTHENTICATED (0). The profile comes into play only if `authState` is changed to AUTHENTICATED (1). For example, with `vst.myDataSource.id` identifying the visitor (where `myDataSource` is the data source alias) and no MCID or third-party ID, `vst.myDataSource.authState=0` does not fetch the profile that might have been created through a Customer Attributes import; to fetch the authenticated profile, `vst.myDataSource.authState` must have the value 1 (AUTHENTICATED).
* You cannot send the following characters in `mbox3rdPartyID`: plus sign (+) and forward slash (/).

**Prerequisites and permissions:**

* Prerequisite requirements must be met before the Customer Attributes feature in the People service can be used.
* When using the Experience Cloud ID service, you must set a Customer ID and Authentication State to use customer attributes in targeting.

**Terminology:**

* Canonical name: Customer Attributes (in the People service)
* The People service was formerly called Profiles and Audiences.
* Acronym: CRM (Customer Relationship Management)

**FAQ:**

* **Is all CRM data guaranteed to be onboarded to the Experience Cloud?** No. Adobe does not guarantee that 100% of customer attribute (visitor profile) data from CRM databases will be onboarded; up to 0.1% of large production batches might not be onboarded.
* **How long does Customer Attributes data stay available in Target?** The lifetime of Customer Attributes data imported from the Experience Cloud to Target depends on the lifetime of the visitor profile, which is 14 days by default.
* **What is the maximum file size for an upload of a data file?** The maximum file size for each upload is 100 MB using the HTTP method and 4 GB using the FTP method.
* **How many attributes can be subscribed?** The number of attributes allowed to subscribe is 5 for Target Standard and 200 for Target Premium.

**Troubleshooting:**

* Issue 1: Customer attributes are removed because the profile is too large. There is no character limit on a particular field in the user's profile, but if the profile gets larger than 64 K, it is truncated by removing the oldest attributes until the profile is below 64 K again.
* Issue 2: Attributes not listing in the Audience Library in Target, even after several days. This is usually a Pipeline connection problem. As a resolution, ask your Customer Attributes team to republish the feed.
* Issue 3: Delivery not working based on the attribute. The profile has not been updated on the edge yet. As a resolution, ask your Customer Attributes team to republish the feed.
* Issue 4: Implementation issues. Documented implementation issues: the Visitor Id was not passed correctly (the ID was passed in `mboxMCGVID` instead of `setCustomerId`); the Visitor Id was passed correctly, but the AUTHENTICATION state was not set to Authenticated; `mbox3rdPartyId` was not passed correctly.
* Issue 5: `mboxUpdate` not performed properly. `mboxUpdate` was not performed properly with `mbox3rdPartyId`.
* Issue 6: Customer attributes are not being imported into Target. If you cannot find Customer Attributes data in Target, ensure that the import occurred within the last *x* days, where *x* is the Target Visitor Profile Lifetime value.

**Examples:**

* To pass `mbox3rdPartyId` as a parameter to the global mbox inside the `targetPageParams()` method on a website, with the value set to the customer ID that was present in the CSV data file:

  ```javascript
              function targetPageParams() {
                 return 'mbox3rdPartyId=2000578';
              }
  ```

* To reference customer attributes in profile scripts, which can be used directly in offers for delivering attributes that belong to the current visitor, use the format `crs.get('<Datasource Name>.<Attribute name>')`.

**Best practices:**

* For file uploads of Customer Attributes data, upload single large files (within the limits specified); single large files are preferred over multiple smaller files.
* If you must split the upload into several files, ensure that files are fully processed before submitting new files, and that each file in a batch is fully processed prior to submitting the next file in the batch.

**Related pages:**

* For the lifetime of Customer Attributes data imported from the Experience Cloud to Target, and for finding Customer Attributes data in Target: Visitor Profile Lifetime (c-target/c-visitor-profile/visitor-profile-lifetime.md)

**Personas:**

* **marketer:** Can select a customer attribute from the Visitor Profile section when creating an audience, and combine these attributes as required with other data attributes to build audiences. Where: "Create targeting audiences".
* **admin:** Can work within these limits for Customer Attributes uploads: a maximum file size of 100 MB for each upload using the HTTP method and 4 GB using the FTP method, and 5 attributes allowed to subscribe for Target Standard and 200 for Target Premium. The page states that the data source name and the attribute name cannot contain a period. Where: "Guardrails".
* **developer:** Can pass `mbox3rdPartyId` as a parameter to the global mbox inside the `targetPageParams()` method, with the value set to the customer ID that was present in the CSV data file. Where: "Use mbox3rdPartyID in your website for a successful implementation and usage".

**Onboarding:**

* **Level:** Intermediate, Experienced
* **First minimal step:** Create a data file by exporting customer data from your CRM to CSV format, and ensure that the first row of the CSV file is the header and all rows have the same number of entries.

+++

<!-- ai-section-version: 1 | source-hash: e29f515f -->
