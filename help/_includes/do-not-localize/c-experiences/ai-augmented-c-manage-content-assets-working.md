---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** The page lists the tasks available on code offers, image offers and folders in the Offers library of Adobe Target, the Coworker menu of the Code Offers page, and the considerations when deleting items.

**Intents:**

* Open the Offers library for code offers or image offers.
* Switch image offers between the Card View and the List View.
* Find the actions available on a code offer or a folder, and on an image offer or a folder.
* Use the Ask Coworker menu on a code offer.
* Understand what happens when a folder is deleted, including a folder with a large number of images or with images referenced in an activity.

**Glossary:**

* **Offers library** *(product-specific)*: The place in Adobe Target where code offers, image offers and their folders are managed. It gives access to every code offer and image offer, so that they can be organized and maintained.
* **Code Offers / Image Offers**: The two pages of the Offers library, reached with Offers > Code Offers or Image Offers.
* **Quick Info** *(product-specific)*: An icon on the Code Offers page that displays the information of the offer. Its View Full Details link displays the offer attributes and the activity usage.
* **More Actions** *(product-specific)*: An icon next to an item on the Code Offers page that gives access to Edit, Copy, Delete and Move.
* **View Properties**: An action on image offers that displays the properties of the item. The Basic tab and the Advanced tab together show all the available information, and the properties can be edited and completed with metadata, publication status, and license data.
* **Annotate**: An action on image offers that adds a note to the asset.

**Guardrails:**

* When a folder with a large number of images is deleted, the background process can take several minutes before the UI refreshes and shows the final state. The time depends on the number of images, not on their size: a good estimate is ten minutes for 2,000 images.
* When no image in a deleted Image Offers folder is referenced in an activity, the entire folder and its contents are deleted.
* When some images in a deleted Image Offers folder are referenced in an activity, all the unreferenced images are deleted, and the referenced images and the folders that contain them are retained.

**Prerequisites and permissions:**

* The Ask Coworker menu is provided on the Code Offers page if you have access to Coworker with your organization.

**Applicability:**

* The Ask Coworker menu applies to the Code Offers page, next to each offer.
* The Ask Coworker menu does not apply to the offer picker of an activity, to the Image Offers page, or to Visual and Offer Decisions offers.
* Check this offer for errors: applies to HTML and JSON offers, including AEM offers.
* Write A/B test variants and Personalize for my audiences: apply to HTML and JSON offers, except AEM offers.
* Copy to another workspace: available only if you can edit the offer and another workspace, and not for AEM offers.
* Deleting an entire folder, with any number of assets and subfolders inside, is available in the Target UI and in the Adobe Experience Cloud Assets UI.

**Terminology:**

* Canonical name: Offers library — variant: library.
* Canonical names: Code Offers, Image Offers.
* Acronym: AEM (Adobe Experience Manager), used on the page in "AEM offers".

**FAQ:**

* **Which tasks are available in the Offers library?** The available tasks include annotating, copying, deleting, downloading, editing, sharing, and viewing properties.
* **How do I switch between the Card View and the List View?** For image offers, click the Card View icon or the List View icon in the upper right corner of the library.
* **How do I select an image offer or a folder on the Image Offers page?** Click its thumbnail on the left side of the Title column, then select the action for that item.
* **What happens to a copied offer that is then edited?** A copy that is then edited becomes a similar new offer.
* **Can a non-empty folder in the Image Offers library be deleted?** Yes. When some images are referenced in an activity, the unreferenced images are deleted, and the referenced images and the folders that contain them are retained.
* **How long can a folder deletion take?** When a folder with a large number of images is deleted, it can take several minutes, and a good estimate is ten minutes for 2,000 images.

**Examples:**

* Moving one or more folders into another folder creates subfolders.

**Related pages:**

* Searching the Offers library: Search and filter content (c-experiences/c-manage-content/filter-and-search-content.md)
* Information displayed by the Quick Info icon: Quick Info (c-experiences/c-manage-content/manage-content.md)
* More information about the available Coworker skills: Coworker skills for Adobe Target (c-intro/coworker-skills.md)
* Steps for deleting items: Delete image offers or folders (c-experiences/c-manage-content/assets-upload.md)

**Personas:**

* **marketer:** Can open the Offers library with Offers > Code Offers or Image Offers, and switch image offers between the Card View and the List View. Can download, copy, move and delete selected folders, and share, download, view properties, edit, annotate, copy, move and delete selected image offers. Can edit, copy, delete and move code offers through the More Actions icon. Can use the Ask Coworker menu on the Code Offers page if the organization has access to Coworker. The page states that deleting a folder with a large number of images can take several minutes, with ten minutes as a good estimate for 2,000 images. Where: "Considerations when deleting items".

**Onboarding:**

* **Level:** Intermediate
* **First minimal step:** Select Offers > Code Offers or Image Offers to open the Offers library.
* **Success check:** After a folder with a large number of images is deleted, the UI refreshes and shows the final state, which can be checked later to verify the deletion.
* **Next:** To search the Offers library: Search and filter content (c-experiences/c-manage-content/filter-and-search-content.md); For the steps to delete image offers or folders: Delete image offers or folders (c-experiences/c-manage-content/assets-upload.md)

+++

<!-- ai-section-version: 1 | source-hash: 998b0a68 -->
