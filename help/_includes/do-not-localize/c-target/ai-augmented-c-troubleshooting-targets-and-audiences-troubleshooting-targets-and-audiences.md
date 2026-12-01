---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** This page answers frequently asked questions about experience targeting and audiences in Target, including how URLs are evaluated, how traffic is split, which experience displays, and how audience names and numeric values are handled.

**Intents:**

* Understand how Target evaluates URLs for audience URL targeting and for URL targeting.
* Find out how traffic is split between experiences and which experience a user qualifies for.
* Understand why pre-built audiences under the Target Library category are found under other categories.
* Understand why audience names in Target can differ from those in Adobe Audience Manager (AAM) and the Audience Library in core services.
* Troubleshoot profile parameters that do not show, unexpected experiences for an AP activity, and API changes to audiences that are not reflected in the Target UI.

**Glossary:**

* **Audience URL targeting** *(product-specific)*: URL targeting applied while creating an activity, on the Experiences page.
* **URL targeting** *(product-specific)*: URL targeting applied while creating an audience, using Site Pages (Current Page, Previous Page, or Landing Page).
* **Legacy audiences** *(product-specific)*: the pre-built audiences in the Target Library category, which also exist in other categories. For example, the legacy Target Library > New Visitors audience has an updated counterpart: Visitor Profile > New Visitor. They have not been removed from the Target interface because some customers might be using them.

**Guardrails:**

* Target has a limit of 50 unique profile attributes per mbox call.
* Predefined Target audiences, such as "New Visitors" and "Returning Visitors", cannot be renamed by users.
* Audience names in Target are unique.

**Terminology:**

* Canonical name: Target
* Acronym: AAM (Adobe Audience Manager)
* Acronym: XT (Experience Targeting)
* Synonyms: "pre-built audiences in the Target Library category" = "legacy audiences"
* Do not confuse: "Audience URL targeting" (applied while creating an activity) ≠ "URL targeting" (applied while creating an audience); Target evaluates URLs differently for each.

**FAQ:**

* **How does Target evaluate URLs in targeting?** Target evaluates URLs differently depending on whether audience URL targeting is used while creating an activity or URL targeting is used while creating an audience. Audience URL targeting looks for an exact URL match and, if the URL matches, Target does not consider further logic. Audience URL targeting is query agnostic. Audience URL targeting and URL targeting added through Template Rules evaluate as URL targeting.
* **When creating complex URL strings, does Target evaluate the entire URL?** If the same parameter name is used more than once in a URL string, HTTP considers the first parameter name and ignores subsequent parameters with the same name.
* **How do I know how traffic will be split between audiences?** By default, traffic is split evenly between experiences, and percentage targets can be specified for each experience. In that case, a random number is generated and used to choose the experience to display. The resulting percentages might not exactly match the specified targets, but more traffic means that the experiences should be split closer to the target goals.
* **Which experience displays if a user qualifies for an activity that contains multiple experiences with multiple qualifying audiences?** The user qualifies for the first experience/audience that displays on the activity's Target page.
* **Why do names for the same audience in Target, Adobe Audience Manager (AAM), and the Audience Library in core services differ?** In AAM and the Audience Library, multiple audiences can have the same name if they are in different folders. When Target encounters an audience name that corresponds to an AAM or Audience Library audience, Target appends `#<number>` to the name.
* **How are strings that represent numbers compared?** If the left and the right part of an equals expression can be parsed to a number, the two parts are compared as numbers, not as strings. Numbers written in scientific notation are always compared as strings.

**Troubleshooting:**

* **Why are all profile parameters not showing in the Target user interface?** If more profile attributes need to be passed to Target, they can be passed using the Profile Update API method.
* **Why are visitors seeing experiences for an AP activity that they should not see?** Cause: Automated Personalization activities are evaluated once per session. If active sessions have qualified for a particular experience and new offers have since been added to it, users see the new content along with the previously shown offers, and because they previously qualified, they still see those experiences for the duration of the session. Fix: if there is a desire to evaluate this at every single page visit, change to the Experience Targeting (XT) activity type.
* **Why are changes made to audiences created via API not reflected in the Target UI?** Cause: unlike offers and profile scripts, changes made by API to audiences created via Target Standard are not currently synced back to the Target UI.

**Examples:**

* Audience URL targeting, for the URL `http://www.example.com/path1/path2/path3?queryStringParam1=test123&queryStringParam2=test7`: if the activity is set to fire on `www.example.com`, the URL matches `www.example.com?query=something`, `www.example.com?query=anything`, and `www.example.com?query=nothing&qa=true&stuff=random&product=shoes&height=superTall`, because audience URL targeting is query agnostic.
* URL targeting rules for the same URL: URL = `example.com/path1/path2/path3?queryStringParam1=test123&queryStringParam2=test7`, Domain = `example.com`, Path = `path1/path2/path3`, Query = `queryStringParam1=test123&queryStringParam2=test7`.
* Repeated parameter in a URL string: in `https://www.adobe.com/SearchResults.aspx?sc=BM&fi=1&fr=1&ps=0&av=0&Category=C0010438&Category=C000047`, the first instance of the `Category` parameter is evaluated and the second is ignored.
* Which experience displays: the experience/audience list shows Windows as Experience A, iOS as Experience B, and California as Experience C. A user from California using a Windows device qualifies for both Experience A and Experience C, and is shown Experience A because it displays in the list above Experience C on the Targets page.
* Audience names: "PC Users" (in AAM) and "PC Users #1" (in Target).
* Numbers compared as numbers, for comparing a value with a targeting criterion: value 1.0 with criterion equals 1 is true; value 1 with criterion equalsIgnoreCase 1.0 is true; value 1.500 with criterion equals 1.5 is true; value 1.200 with criterion is less than 2 is true; value 2 with criterion is greater than 3.0 is false; value 045 with criterion equals 45 is true. Numbers in scientific notation are compared as strings: "4e-2" will only equal "4e-2" and will not equal "0.04".

**Best practices:**

* In a URL string, it is a best practice to have multiple values associated with a single category, for example `Category=C0010438,C000047`, instead of repeating the parameter name.
* When building audiences, it is a best practice to use the newer audiences instead of the legacy pre-built audiences in the Target Library category, because the newer audiences have improved performance.

**Personas:**

* **marketer:** Can specify percentage targets for each experience, while by default traffic is split evenly between experiences. The page states that the resulting percentages might not exactly match the specified targets, and that a user who qualifies for several experiences gets the first experience/audience displayed on the activity's Target page. Where: "FAQ".
* **developer:** Can make changes to audiences by API, which are not currently synced back to the Target UI when the audiences were created via Target Standard. Where: "Troubleshooting".

**Onboarding:**

* **Level:** Intermediate

+++

<!-- ai-section-version: 1 | source-hash: e3d7dbbf -->
