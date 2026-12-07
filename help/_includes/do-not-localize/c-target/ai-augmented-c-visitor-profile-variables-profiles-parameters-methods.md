---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** This page lists the built-in profiles, variables and parameters that are useful in profile scripts in Adobe Target, including user profiles, request header profiles, methods, URL variables, geo profiles, mbox variables and customer attributes.

**Intents:**

* Find the built-in user profiles, such as `user.browserType` or `user.isFirstSession`, that can be used in profile scripts.
* Find the request header profiles available through `user.header`, such as `user.header('user-agent')`.
* Find the methods used to get, set and persist profile values in a profile script, such as `user.setLocal`, `profile.get` and `profile.parameter`.
* Find the URL variables available for `landing`, `referrer` and `page`.
* Find the geo and mobile carrier profiles, such as `profile.geolocation.country`.
* Find the mbox variables and parameters, including those automatically passed with every request and those passed with order mboxes, and find how to reference customer attributes in profile scripts, as tokens, and directly in offers.

**Glossary:**

* **Built-in profiles:** The profiles listed under the Built-in profiles section: user profiles, request header profiles, methods and other profiles.
* **`user.header` profiles:** Profiles that are built-in from mbox request header data.
* **`user.parameter`:** Persistent profile attributes created from profile scripts. It also references "system" profiles like geolocation, visit count, and so on.
* **`user.getLocal` and `user.setLocal`:** `user.setLocal('param_name','value')` creates persisted profile values within a profile script, and `user.getLocal('param_name')` retrieves the value that was set using `user.setLocal`.
* **`parameter=`:** Generic term for additional values passed with an mbox, usually as name/value pairs.
* **`mbox3rdPartyId`:** An mbox parameter to sync a customer ID to Target's mboxPCID. A customer ID is an ID that a company uses to track visitors, such as a CRM ID, membership ID, or something similar.
* **`mboxPageValue`:** In each mbox call the page is assigned a value.
* **`mboxDebug`:** Only used for debug info. Added to the page url where the at.js looks for it.
* **`mboxOverride.browserIp`:** Sets a different geo than the actual location to test how something would look in another location.
* **Customer attributes:** Attributes that can be referenced in profile scripts, formatted as `crs.get('<Datasource Name>.<Attribute name>')`.

**Guardrails:**

* Values set with `user.setLocal` can be accessed only within the script in which they were set.
* A `parameter=` value is not persistent unless made so with `profile.parameter` or `user.parameter`.
* `user.header('x-cluster-client-ip')` has been deprecated.
* `user.header('referrer')` does not work for Internet Explorer.
* The `profile.mobile.isTablet` and `profile.mobile.isMobilePhone` profiles replace the deprecated legacy Browser is iPad and Browser is iPhone audience categories.
* Using `mboxOverride` parameters should be done only while testing the activity and not in production. The use of any `mboxOverride` parameters can cause reporting discrepancies when using Analytics for Target (A4T).
* Spaces in the `datasourceName` should be stripped from any API call.

**Terminology:**

* Canonical name: Adobe Target — Acronym: AT — variants: Target.
* Acronym: A4T — Analytics for Target.
* Do not confuse: `user.header('x-forwarded-for')` (the public-facing IP address of the network connection that the visitor is on) with the NAT address (internal address), starting with 10., 192.168., or 172.

**FAQ:**

* **What is the correct way to obtain a profile parameter to use in a profile script?** The page states that the correct way is the `profile.get('param_name')` method.
* **Does a `parameter=` value persist?** It is not persistent unless made so with `profile.parameter` or `user.parameter`.
* **How are customer attributes referenced in profile scripts?** They are formatted as `crs.get('<Datasource Name>.<Attribute name>')`.
* **Can customer attributes be used without a profile script?** Yes. They are also available as tokens in profile scripts and directly in offers without first requiring a profile script, in the form `${crs.datasourceName.attributeName}`.
* **Should `mboxOverride` parameters be used in production?** The page states that using them should be done only while testing the activity and not in production.
* **Which URL variables are listed?** `landing`, `referrer` and `page`, each with `url`, `domain`, `protocol`, `param` and `query`.

**Related pages:**

* For more information on the `profile.mobile.isTablet` and `profile.mobile.isMobilePhone` profiles that replace legacy audience categories: Browser (c-target/c-audiences/c-target-rules/browser.md)
* For more information on the geo and mobile carrier profiles: Geo (c-target/c-audiences/c-target-rules/geo.md)
* For reporting discrepancies caused by `mboxOverride` parameters: Analytics for Target (c-integrating-target-with-mac/a4t/a4t.md)
* For testing that an activity works as expected before pushing it into the live environment: Activity QA mode (c-activities/c-activity-qa/activity-qa.md)

**Personas:**

* **marketer:** Can use the built-in user profiles, such as user.browserType, user.isFirstSession and user.daysSinceLastVisit, and the profile.mobile.isTablet and profile.mobile.isMobilePhone profiles in profile scripts. Can reference customer attributes as tokens directly in offers, in the form `${crs.datasourceName.attributeName}`, without first requiring a profile script. The page states that using mboxOverride parameters should be done only while testing the activity and not in production. Where: "Customer attributes".
* **developer:** Can use user.setLocal, user.getLocal, profile.get and profile.parameter to set and read profile values in a profile script, and reference customer attributes as `crs.get('<Datasource Name>.<Attribute name>')`. Can use the user.header profiles, the landing, referrer and page URL variables, the profile.geolocation profiles, and mbox variables such as mbox.param('orderId'), mbox3rdPartyId and mboxOverride.browserIp. The page states that values set with user.setLocal can be accessed only within the script in which they were set. Where: "Methods".

**Onboarding:**

* **Level:** Experienced
* **First minimal step:** Use the profile.get('param_name') method to obtain a profile parameter in a profile script.
* **Next:** To find more information on the geo and mobile carrier profiles: Geo (c-target/c-audiences/c-target-rules/geo.md); To test that an activity works as expected before pushing it into the live environment: Activity QA mode (c-activities/c-activity-qa/activity-qa.md)

+++

<!-- ai-section-version: 1 | source-hash: e555a97a -->
