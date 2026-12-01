---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** This page answers how to match the post-tnt-action value with an activity name by downloading classifications with the Classifications Importer when Analytics is the reporting source for Target (A4T).

**Intents:**
* Match a post-tnt-action value with an activity name after downloading classifications with the Classifications Importer.
* Read the format of the TNT string for A/B Test and Experience Targeting (XT) activities.
* Read the format of the TNT string for Auto-Allocate and Auto-Target activities.
* Interpret the event value at the end of a TNT string.
* Find how to import the classification file or obtain it as a lookup table.

**Glossary:**
* **Classifications Importer** *(product-specific)*: Admin Tools feature from which you download the classifications for the A4T/TNT string.
* **TNT** *(product-specific)*: the name of the variable in the export list of the Classifications Importer. The downloaded data includes the friendly names for activities, experiences, and so forth.
* **post_tnt and post_tnt_action columns** *(product-specific)*: columns of the clickstream data feed for which the lookup file provides friendly names.

**Terminology:**
* Canonical name: Classifications Importer; variant: Classification Importer
* Acronym: A4T (Analytics as the reporting source for Target)
* Acronym: XT (Experience Targeting)
* Synonyms: "post-tnt-action" = "post_tnt_action"

**FAQ:**
* **After using the Classifications Importer to download classifications, how do I match the post-tnt-action value with an activity name?** Download the classifications for the A4T/TNT string from the Admin Tools Classification Importer. The variable is called "TNT" in the export list, and the downloaded data includes the friendly names for activities, experiences, and so forth.
* **For which customers is the lookup file useful?** For customers that receive Adobe's clickstream data feed. The file provides friendly names for the `post_tnt` and `post_tnt_action` columns.
* **What is the format of the TNT string?** For standard A/B Test and Experience Targeting (XT) activities: `activityID:experienceID:targettype|event`. For Auto-Allocate and Auto-Target activities: `activityId:experienceId:targettype:algorithmId|event`.
* **What do the event values mean?** Event = 0 represents an experience entrance. Event = 1 represents an experience visit. Event = 2 represents an activity impression. Event = 3-32766 represents analytics success metric id. Event = 32767 represents an activity conversion. Event -1 or 65535 represents that the user is removed from the activity or experience. This situation often happens when the visitor converts. The visitor is released from the experience and is now available to qualify for any other experience.
* **How can I import the classification file?** You can import it on a frequent basis from the UI using a browser import or an FTP import. You can also engage with Engineering Services to obtain the file as a lookup table along with a clickstream data feed.

**Personas:**

* **marketer:** Can download the classifications for the A4T/TNT string from the Admin Tools Classification Importer, where the variable is called "TNT" in the export list. Can use the downloaded friendly names for activities and experiences to match the post-tnt-action value with an activity name. Can read the TNT string format `activityID:experienceID:targettype|event` for A/B Test and Experience Targeting (XT) activities. Can read `activityId:experienceId:targettype:algorithmId|event` for Auto-Allocate and Auto-Target activities. Can interpret the event values: 0 is an experience entrance, 1 an experience visit, 2 an activity impression, 3-32766 an analytics success metric id, and 32767 an activity conversion. Can import the classification file using a browser import or an FTP import, or engage with Engineering Services to obtain it as a lookup table along with a clickstream data feed. Where: "FAQ".

**Onboarding:**

* **Level:** Intermediate, Experienced
* **First minimal step:** Download the classifications for the A4T/TNT string from the Admin Tools Classification Importer.
* **Success check:** The downloaded data includes the friendly names for activities, experiences, and so forth.

+++

<!-- ai-section-version: 1 | source-hash: 3ce06918 -->
