---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** This page explains how to match the `post_tnt_action` value to an activity name by using the classifications of Analytics for Target (A4T), and describes the format of the TNT string.

**Intents:**
* Match a `post_tnt_action` value to an activity name after downloading the classifications.
* Download the classifications of the A4T/TNT string from the Admin Tools Classification Importer.
* Read the TNT string format for each activity type.
* Interpret the `event` value of a TNT string.
* Import the classification file on a frequent basis.

**Glossary:**
* **Classifications Importer** *(product-specific)*: the Admin Tools tool used to download the classifications for the A4T/TNT string. In the export list, the variable is called "TNT".
* **TNT string** *(product-specific)*: the string whose format depends on the activity type. The downloaded classifications include friendly names for activities, experiences and so forth.
* **`post_tnt_action`** *(product-specific)*: a column of the clickstream data feed of Adobe. Its value can be matched with an activity name.
* **`post_tnt`** *(product-specific)*: a column of the clickstream data feed of Adobe. The lookup file provides friendly names for it.
* **`targettype` and `algorithmId`**: internal identifiers used by Auto-Allocate and Auto-Target activities.
* **`event`**: the part of the TNT string after the `|` character. Its values are 0 (an experience entrance), 1 (an experience visit), 2 (an activity impression), 3-32766 (an Analytics success metric ID), 32767 (an activity conversion), and -1 or 65535 (the user is removed from the activity or experience).

**Terminology:**
* Canonical name: Analytics for Target — Acronym: A4T
* Canonical name: Experience Targeting — Acronym: XT
* Variants: "A4T/TNT string", "TNT string"
* Variants: "Classification Importer", "Classifications Importer"

**FAQ:**
* **How can the `post_tnt_action` value be matched with an activity name?** After the Classifications Importer is used to download classifications, the `post_tnt_action` value can be matched with an activity name.
* **Where can the classifications for the A4T/TNT string be downloaded?** From the Admin Tools Classification Importer. The variable is called "TNT" in the export list.
* **Who benefits from the lookup file?** The lookup file is useful for customers who receive the clickstream data feed of Adobe. It provides friendly names for the `post_tnt` and `post_tnt_action` columns.
* **Does the TNT string have the same format for every activity type?** No. The format depends on the activity type: standard A/B Test and Experience Targeting (XT) use `activityID:experienceID:targettype|event`, while Auto-Allocate and Auto-Target use `activityId:experienceId:targettype:algorithmId|event`.
* **What does an `event` value of -1 or 65535 mean?** The user is removed from the activity or experience. This situation often happens when the visitor converts. The visitor is released from the experience and is now available to qualify for any other experience.
* **How can the classification file be imported?** On a frequent basis from the UI by using a browser import or an FTP import. Engineering Services can also be engaged to obtain the file as a lookup table along with a clickstream data feed.

**Personas:**

* **marketer:** Can match the `post_tnt_action` value to an activity name by downloading the TNT classifications from the Admin Tools Classification Importer. Can read the TNT string format for each activity type. Can interpret `event` values such as 0, 1, 2, 3-32766, 32767, and -1 or 65535. Where: "TNT string format".

**Onboarding:**

* **Level:** Intermediate, Experienced
* **First minimal step:** Download the classifications for the A4T/TNT string from the Admin Tools Classification Importer, where the variable is called "TNT" in the export list.
* **Success check:** The `post_tnt_action` value can be matched with an activity name, and the downloaded data includes the friendly names for activities, experiences and so forth.

+++

<!-- ai-section-version: 1 | source-hash: 0a900bd5 -->
