---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** The page explains how to use enterprise customer data from a Customer Relationship Management (CRM) database for content targeting in Adobe Target through the Customer Attributes service, including the upload steps, the limits, the ways to use the attributes in Target, and the issues frequently encountered.

**Intents:**

* Understand how the Customer Attributes service pushes customer data to the Experience Cloud platform so that Target can target returning customers.
* Create a data file from CRM data and upload it to the Customer Attributes service by using HTTPS or FTP.
* Validate the schema, add a subscription and activate the attribute source.
* Use a customer attribute to create a targeting audience or to build a profile script.
* Pass `mbox3rdPartyId` on the website and, when the Experience Cloud ID service is used, set a Customer ID and an Authentication State.
* Identify the cause of an issue such as attributes not listing in the Audience Library or delivery not working based on the attribute.

**Glossary:**

* **Customer Attributes service** *(product-specific)*: Part of the Adobe Experience Cloud. It provides enterprises a tool to push their customer data to the Experience Cloud platform. Data onboarded to the Experience Cloud is available for all Experience Cloud workflows.
* **Customer attributes (visitor profile data)**: Enterprise customer data from CRM databases that Target uses to target returning customers based on attributes. Adobe Analytics consumes these attributes, and they can be used for analysis and segmentation.
* **Attribute source** *(product-specific)*: The source created in the Customer Attributes service by specifying a Name, a Description and an alias ID, and then uploading the data file. Activating the attribute source allows the data to flow to subscribed solutions.
* **Alias ID** *(product-specific)*: A unique ID to be used in the Customer Attribute code in `VisitorAPI.js`.
* **Subscription** *(product-specific)*: The setup, through Add Subscription, of the data flow between the Experience Cloud and a solution.
* **`.fin` file** *(product-specific)*: An empty file with the same name as the transferred data file and a `.fin` extension. It indicates an End Of Transfer, and the Experience Cloud starts to process the data file.
* **Visitor Profile section** *(product-specific)*: The section of Target where a customer attribute is selected when creating an audience.
* **Profile script**: A script in which a customer attribute is referenced with the format `crs.get('<Datasource Name>.<Attribute name>')`. It can be used directly in offers for delivering attributes that belong to the current visitor.
* **`mbox3rdPartyId`**: The parameter passed to the global mbox inside the `targetPageParams()` method. Its value should be set to the customer ID that was present in the CSV data file.

**Guardrails:**

* Maximum file size for each upload using the HTTP method: 100 MB (hard limit). The data file must comply with the file Upload Requirements and must not exceed 100 MB.
* Maximum file size for each upload using the FTP method: 4 GB (hard limit).
* Number of attributes allowed to subscribe: 5 for Target Standard and 200 for Target Premium.
* The data source name and the attribute name cannot contain a period.
* The plus sign (+) and the forward slash (/) cannot be sent in `mbox3rdPartyID`.
* Adobe does not guarantee that 100% of customer attribute (visitor profile) data from CRM databases will be onboarded to the Experience Cloud and available for targeting in Target. In the current design, up to 0.1% of large production batches might not be onboarded.
* The lifetime of Customer Attributes data imported from the Experience Cloud to Target depends on the lifetime of the visitor profile, which is 14 days (default).
* When the `vst.*` parameters are the only thing identifying the visitor, the existing "authenticated" profile is not fetched as long as `authState` is UNAUTHENTICATED (0). The profile comes into play only if `authState` is changed to AUTHENTICATED (1). For example, with `vst.myDataSource.id` identifying the visitor (where `myDataSource` is the data source alias) and no MCID or third-party ID, `vst.myDataSource.authState=0` does not fetch the profile that might have been created through a Customer Attributes import. To fetch the authenticated profile, `vst.myDataSource.authState` must have the value of 1.

**Prerequisites and permissions:**

* Some prerequisite requirements must be met before using the Customer Attributes service. The page points to the Customer Attributes documentation for these requirements.
* If the Experience Cloud ID service is used, a Customer ID and Authentication State must be set to use customer attributes in targeting.

**Terminology:**

* Canonical name: Customer Attributes service. Variants on the page: "Customer Attributes", "customer attributes (visitor profile) data".
* Canonical name: Customer Relationship Management — Acronym: CRM.
* Synonyms: "mbox3rdPartyID" = "mbox3rdPartyId" (both spellings appear on the page for the same parameter).
* Do not confuse: "UNAUTHENTICATED (0)" ≠ "AUTHENTICATED (1)" (the two values of `authState`).
* Do not confuse: "Target Standard" ≠ "Target Premium" (different numbers of attributes allowed to subscribe).

**FAQ:**

* **How do I use CRM data in Target?** Upload a customer data file to the Customer Attributes service and subscribe Target to the attributes.
* **What file formats can I upload?** The page describes a .csv file created by exporting customer data from the CRM to CSV format. Alternately, a zip or gzip file can be created for uploading. The first row of the CSV file must be the header, and all rows must have the same number of entries.
* **What can I do if the file is too large or the data must be uploaded on a recurring basis?** The files can be uploaded through FTP instead of HTTPS.
* **How do I use a customer attribute in an audience?** In Target, select the customer attribute from the Visitor Profile section when creating an audience. All customer attributes have the prefix &lt; data_source_name &gt; in the list. Combine them with other data attributes as required.
* **How long are customer attributes available in Target?** It depends on the lifetime of the visitor profile, which is 14 days by default.
* **How many attributes can I subscribe to?** 5 for Target Standard and 200 for Target Premium.

**Troubleshooting:**

* Customer attributes are removed because the profile is too large: There is no character limit on a particular field in the profile of the user, but if the profile gets larger than 64 K, it is truncated by removing the oldest attributes until the profile is below 64 K again.
* Attributes not listing in the Audience Library in Target, even after several days: This is usually a Pipeline connection problem. Resolution: ask the Customer Attributes team to republish the feed.
* Delivery not working based on the attribute: The profile has not been updated on the edge yet. Resolution: ask the Customer Attributes team to republish the feed.
* Implementation issues: The Visitor ID was not passed correctly (the ID was passed in `mboxMCGVID` instead of `setCustomerId`), or the Visitor ID was passed correctly but the AUTHENTICATION state was not set to Authenticated, or `mbox3rdPartyId` was not passed correctly.
* `mboxUpdate` not performed properly: `mboxUpdate` was not performed properly with `mbox3rdPartyId`.
* Customer attributes are not being imported into Target: If Customer Attributes data cannot be found in Target, ensure that the import occurred within the last x days, where x is the Target Visitor Profile Lifetime value (14 days by default).

**Examples:**

* Passing `mbox3rdPartyId` on the website: the page shows `function targetPageParams() { return 'mbox3rdPartyId=2000578'; }` inside a script tag.
* Referencing a customer attribute in a profile script: `crs.get('<Datasource Name>.<Attribute name>')`.
* Training video "Upload offline data using Customer Attributes": it shows how to import offline CRM, help desk, point-of-sale, and other marketing data into the Customer Attributes service and associate it with visitors using their known IDs.

**Best practices:**

* Upload single large files, within the limits specified. The page states that single large files are preferred over multiple smaller files (recommended).
* If the upload must be split into several files, ensure that each file in a batch is fully processed before submitting the next file in the batch (recommended).

**Related pages:**

* Lifetime of the Customer Attributes data imported into Target, which depends on the lifetime of the visitor profile (14 days by default): Visitor profile lifetime (c-target/c-visitor-profile/visitor-profile-lifetime.md)
* Checking why Customer Attributes data cannot be found in Target: Visitor Profile Lifetime (c-target/c-visitor-profile/visitor-profile-lifetime.md)

**Personas:**

* **marketer:** Can select a customer attribute from the Visitor Profile section when creating an audience and combine it with other data attributes. Can also use a profile script in offers to deliver attributes that belong to the current visitor. Where: "Create targeting audiences".
* **admin:** Can create an attribute source with a Name, a Description and an alias ID, and upload a CSV, zip or gzip data file through HTTPS or FTP. Can subscribe 5 attributes for Target Standard or 200 for Target Premium. The page states that uploads are limited to 100 MB with HTTP and 4 GB with FTP. Where: "Limits".
* **developer:** Can pass `mbox3rdPartyId` to the global mbox inside the `targetPageParams()` method, set to the customer ID from the CSV data file. Can reference attributes in profile scripts with `crs.get('<Datasource Name>.<Attribute name>')`. The page states that the plus sign (+) and the forward slash (/) cannot be sent in `mbox3rdPartyID`. Where: "Use mbox3rdPartyID in the website".

**Onboarding:**

* **Level:** Intermediate, Experienced
* **First minimal step:** In Experience Cloud, select the menu icon, then select Customer Attributes.
* **Success check:** Attributes appear in the Visitor Profile section when creating an audience in Target, with the prefix &lt; data_source_name &gt; in the list.
* **Next:** Customer Attributes data cannot be found in Target and you need to check the visitor profile lifetime value (14 days by default): Visitor Profile Lifetime (c-target/c-visitor-profile/visitor-profile-lifetime.md)

+++

<!-- ai-section-version: 1 | source-hash: 7abb61c9 -->
