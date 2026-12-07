---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** This page answers frequently asked questions about how Adobe Target evaluates URLs and values used in targeting, how audiences and profiles behave, and how traffic and experiences are chosen.

**Intents:**

* Understand how Target evaluates URLs in audience URL targeting and in URL targeting.
* Understand how Target handles a parameter name that is used more than once in a URL string.
* Understand how Target compares strings that represent numbers.
* Understand why pre-built audiences, audience names and profile parameters appear the way they do in the Target interface.
* Understand how traffic is split between experiences and which experience a user qualifies for.
* Understand why visitors can see experiences for an Automated Personalization activity that they should not see.

**Glossary:**

* **Audience URL targeting** *(product-specific)*: URL targeting applied while creating an activity, on the Experiences page, through Configure and Page Delivery. It looks for an exact URL match and is query agnostic.
* **URL targeting** *(product-specific)*: URL targeting applied while creating an audience, with Site Pages dropped into the Create Audiences pane. It transforms the URL into a set of rules to evaluate: URL, Domain, Path and Query.
* **Template Rules** *(product-specific)*: A place where URL targeting can be added. Audience URL targeting and URL targeting added via Template Rules evaluate as URL targeting.
* **Site Pages** *(product-specific)*: An item dragged into the Create Audiences pane to build URL targeting. Its first drop-down list offers Current Page, Previous Page or Landing Page, and URL is selected from the second drop-down list.
* **Predefined audiences** *(product-specific)*: Target audiences such as "New Visitors" and "Returning Visitors".
* **Legacy pre-built audiences** *(product-specific)*: The pre-built audiences in the Target Library category, which exist in other categories as updated counterparts. For example, Target Library > New Visitors has the counterpart Visitor Profile > New Visitor.
* **Automated Personalization activity** *(product-specific)*: The page also calls it an AP activity (see Troubleshooting for its evaluation behavior).
* **Experience Targeting (XT)** *(product-specific)*: An activity type.

**Guardrails:**

* Target has a limit of 50 unique profile attributes per mbox call.
* Predefined audiences such as "New Visitors" and "Returning Visitors" cannot be renamed by users.

**Terminology:**

* Canonical name: Adobe Target (short form: Target).
* Canonical name: Adobe Audience Manager — Acronym: AAM.
* Canonical name: Experience Targeting — Acronym: XT.
* Canonical name: Automated Personalization — variant on the page: AP activity.
* **Do not confuse:** "Audience URL targeting" (applied while creating an activity) ≠ "URL targeting" (applied while creating an audience); the page states that Target evaluates URLs differently depending on which one is used.
* **Do not confuse:** the legacy "Target Library" pre-built audiences ≠ their updated counterparts in other categories (for example Visitor Profile > New Visitor).

**FAQ:**

* **How does Target evaluate URLs in targeting?** It depends on whether audience URL targeting is used while creating an activity or URL targeting is used while creating an audience. Audience URL targeting looks for an exact URL match and is query agnostic. URL targeting transforms the URL into a set of rules to evaluate.
* **When creating complex URL strings, does Target evaluate the entire URL?** If the same parameter name is used more than once, the first instance is evaluated and the later ones are ignored, because HTTP considers the first parameter name and ignores subsequent parameters with the same name.
* **How does Target compare strings that represent numbers?** If the left and the right part of the equals expression can be parsed to a number (floating point numbers are supported as well), the two parts are compared as numbers, not as strings. Numbers written in scientific notation are always compared as strings: "4e-2" only equals "4e-2" and does not equal "0.04".
* **Which experience displays if a user qualifies for an activity that contains multiple experiences with multiple qualifying audiences?** The user qualifies for the first experience/audience that displays on the Target page of the activity.
* **How do I know how traffic will be split between audiences?** By default, traffic is split evenly between experiences, and percentage targets can be specified for each experience. The resulting percentages might not exactly match the specified targets.
* **Why can I not rename an audience?** Some Target audiences are predefined and cannot be renamed by users.

**Troubleshooting:**

* **Not all profile parameters show in the Target user interface:** The cause is the profile attribute limit listed under Guardrails. If more than 50 profile attributes must be passed to Target, pass them using the Profile Update API method.
* **Changes made to audiences created via API are not reflected in the Target UI:** Unlike offers and profile scripts, changes made by API to audiences created via Target Standard are not currently synced back to the Target UI.
* **Visitors see experiences for an AP activity that they should not see:** Automated Personalization activities are evaluated once per session. If there were active sessions that have qualified for a particular experience and new offers have since been added to it, users see the new content along with the previously shown offers, and users who previously qualified for those experiences still see them for the duration of the session. To evaluate at every single page visit, change to the Experience Targeting (XT) activity type.
* **The same audience has different names in Target, AAM and the Audience Library:** Audience names in Target are unique, while in AAM and the Audience Library the same name can be used for multiple audiences if they are in different folders. When Target encounters an audience name that corresponds to an AAM or Audience Library audience, it appends `#<number>` to the name.

**Examples:**

* Audience URL targeting: with the URL `http://www.example.com/path1/path2/path3?queryStringParam1=test123&queryStringParam2=test7` and an activity set to fire on `www.example.com`, the URL matches `www.example.com?query=something`, `www.example.com?query=anything` and `www.example.com?query=nothing&qa=true&stuff=random&product=shoes&height=superTall`.
* URL targeting rules for the same URL: URL = `example.com/path1/path2/path3?queryStringParam1=test123&queryStringParam2=test7`, Domain = `example.com`, Path = `path1/path2/path3`, Query = `queryStringParam1=test123&queryStringParam2=test7`.
* Number comparison results: value 1.0 equals 1 is true; value 1 equalsIgnoreCase 1.0 is true; value 1.230 equals 1 is true; value 1.500 equals 1.5 is true; value 1.200 is less than 2 is true; value 2 is greater than 3.0 is false; value 045 equals 45 is true.
* Experience order: with Windows as Experience A, iOS as Experience B and California as Experience C, a user from California using a Windows device qualifies for both Experience A and Experience C, and is shown Experience A because it displays above Experience C on the Target page.

**Best practices:**

* Best practice is to have multiple values associated with a single category in a URL string, for example `Category=C0010438,C000047`.
* Best practice is to use the newer audiences instead of the legacy pre-built audiences, because they have improved performance.

**Personas:**

* **marketer:** Can apply audience URL targeting on the Experiences page of an activity through Configure and Page Delivery. Can build URL targeting by dragging Site Pages into the Create Audiences pane and selecting Current Page, Previous Page or Landing Page. Can specify percentage targets for each experience, while traffic is split evenly by default. The page states that predefined audiences such as New Visitors and Returning Visitors cannot be renamed by users. Where: "Evaluate URLs and values".
* **developer:** Can pass more than 50 profile attributes to Target using the Profile Update API method. The page states that Target has a limit of 50 unique profile attributes per mbox call. The page also states that changes made by API to audiences created via Target Standard are not currently synced back to the Target UI. Where: "Audiences and profiles".

**Onboarding:**

* **Level:** Intermediate
* **First minimal step:** While creating an activity, on the Experiences page, select the Configure icon, select Page Delivery, then specify the desired URL.
* **Success check:** With an activity set to fire on www.example.com, audience URL targeting matches that URL with any query string, such as www.example.com?query=something.

+++

<!-- ai-section-version: 1 | source-hash: 521d8562 -->
