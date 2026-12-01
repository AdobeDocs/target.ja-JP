---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** Use the Collisions tab on the Activity Overview page in Adobe Target to find activities that might deliver content to the same page.

**Intents:**

* Find out whether a test is already running on a page before a new activity is set up.
* Troubleshoot an activity if the expected content does not appear.
* Open the Collisions tab for an activity.
* Read the Collisions list: Activity URL, mbox name and matching activities.
* Use the status and priority of a potential collision to determine the likelihood of a collision occurring.

**Glossary:**

* **Activity collision** *(product-specific)*: multiple activities are set up to deliver content to the same page.
* **Collisions tab** *(product-specific)*: tab on the Activity Overview page in Adobe Target that lists the activity collisions on the site and shows whether an activity contains potential collisions.
* **Collisions list** *(product-specific)*: shows every Target scenario where the mbox is used and that uses the same URL. For each potential collision, it shows the Activity URL, the mbox name where the collision might occur, and any activities that match both of those criteria, along with the status and priority and other information. If there are multiple mboxes, they are each listed.

**Terminology:**

* Canonical names: Activity collision, Collisions tab, Collisions list.

**FAQ:**

* **What is an activity collision?** An activity collision occurs when multiple activities are set up to deliver content to the same page. If an activity collision occurs, the expected content might not appear on the page.
* **How do I access the Collisions tab?** Click Activities, click the desired activity from the list, then access the Collisions menu.
* **Which activities does the Collisions tab list?** All activities on the same URL are listed, regardless of any audience targeting in each activity. The tab lists the activities that might be colliding.
* **Can a collision occur if one activity is not currently active?** No, a collision cannot occur if one activity is not currently active. A collision is only possible if the inactive activity becomes active.
* **Does a collision occur between two live activities?** If the potential collision is between two live activities with the same priority and the same audience, a collision occurs. The priority or the status can be changed to prevent the collision.
* **Is there a potential collision if the audiences are different?** Yes, there is still a potential collision, because a particular visitor could belong to multiple audiences.

**Troubleshooting:**

* The expected content does not appear: an activity collision might be the cause, and the Collisions list helps to troubleshoot the activity. If the collision alters the expected experience, edit the activity.

**Personas:**

* **marketer:** Can read the Collisions list to see, for each potential collision, the Activity URL, the mbox name and any activities that match both criteria, along with status and priority. If two live activities have the same priority and the same audience, a collision occurs, and the priority or the status can be changed to prevent it. The page states that if the audiences are different, there is still a potential collision, because a particular visitor could belong to multiple audiences. Where: "Read the Collisions list".

**Onboarding:**

* **Level:** Intermediate
* **First minimal step:** Select Activities, select the desired activity from the list, then access the Collisions menu.

+++

<!-- ai-section-version: 1 | source-hash: fe17f77a -->
