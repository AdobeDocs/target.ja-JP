---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** Explains how to create an Adobe Target audience that includes or excludes visitors based on their geographical location, how accurate geo targeting is, and how to use geo information in profile scripts and tokens.

**Intents:**

* Create an audience that includes or excludes visitors based on where they access an activity from.
* Understand how the geo information of a visitor is determined.
* Assess the accuracy of geo targeting for wired or WiFi connections and for cell tower-based connections.
* Use `profile.geolocation` values in profile scripts and as tokens in offers, plugins and other places.
* Specify latitude and longitude values.
* Test an activity as if the visitor comes from a different location.

**Glossary:**

* **Geo** *(product-specific)*: The audience builder element you drag and drop into the audience builder pane. Its options are Country/Region, State, City, Zip Code, Longitude, Latitude, DMA and Mobile Carrier.
* **Geo location parameters**: Parameters that target activities and experiences based on the geography of visitors. The data is sent with each Target request and is based on the IP address of the visitor.
* **Mbox request**: The Target location request whose originating IP address determines the geo information of a visitor.
* **Mobile Carrier**: A geo option for which Target uses the IP address registration data (who owns the block of IP addresses) to determine the mobile carrier, using Mobile Country Codes (MCC) and Mobile Network Codes (MNC).
* **`profile.geolocation`**: The profile object whose values can be used in profile scripts and, as `${profile.geolocation.<value>}`, as tokens.
* **`mboxOverride.browserIp`**: A URL parameter that overrides the IP address in order to test an activity from a different location (at.js 1.*x* only).

**Guardrails:**

* The IP-to-geo resolution is done for the first call of a new session. If the IP address of a visitor changes during a session, the geo information is still based on the IP address of the first call.
* The IP address of a visitor might be mapped to the location of the visitor's ISP, which might not be the same as the actual location of the visitor.
* Cell tower-based network connections might be less accurate than wired or WiFi connections.
* The accuracy figures from DigitalEnvoy apply to wired or WiFi Internet connections. Accuracy information does not apply to cell tower-based networks.
* Latitude and longitude values should be numeric values in degrees, with a maximum precision of five decimal places. Latitude should be between -90 and 90. Longitude should be between -180 and 180.
* Target can only target AOL visitors at a country level, due to the way AOL proxies its traffic.
* Location granularity: Zip/postal code is available for the US, Germany and Canada. DMA/ITV (UK) is available for the US and the UK. Country, State/province/region, City and Mobile carrier are global.
* Puerto Rico, Hong Kong and other territories are treated as separate "Country" values.
* Target uses geo data during the session only, then the data is discarded.

**Applicability:**

* at.js 1.*x*: the `mboxOverride.browserIp` URL parameter applies.
* at.js 2.*x*: the `mboxOverride.browserIp` URL parameter does not apply.

**Terminology:**

* Canonical name: Geo (audience builder element) — variants: geo targeting, geo-targeting.
* Canonical name: Adobe Target — Acronym: AT.

**FAQ:**

* **How do I specify latitude and longitude?** Use a numeric value in degrees with a maximum precision of five decimal places. Latitude should be between -90 and 90, and longitude between -180 and 180.
* **How does geo-targeting work for mobile devices?** Most mobile device users access content via WiFi, so the IP-based geo targeting of Target is as accurate as on a desktop. Cell tower-based connections might be less accurate. Some mobile geo-location issues can be solved using the Geolocation API.
* **How does the geo feature handle visitors from AOL?** Target can only target them at a country level. To target AOL users specifically, set the region field to "aol." For example, US AOL users can be targeted with two conditions: country exactly matches "united states" and region exactly matches "aol."
* **What location granularity does geo-targeting provide?** Country, State/province/region, City and Mobile carrier are global. Zip/postal code covers the US, Germany and Canada. DMA/ITV (UK) covers the US and the UK.
* **How can activities be tested as if the visitor comes from a different location?** With at.js 1.*x*, override the IP address with the `mboxOverride.browserIp` URL parameter and clear the cookies before testing. With at.js 2.*x*, install a browser extension or plugin (such as X-Forwarded-For Header for Chrome or Firefox) that passes the x-forwarded-for header in page requests.
* **Does Target capture (and store) information such as Zip Code when an activity is targeted with geo-location targeting capabilities?** No, Target uses geo data during the session only, then the data is discarded.

**Examples:**

* Latitude and longitude audience: an audience that targets users accessing the activity from a latitude greater than 44° and a longitude less than 22°.
* Profile script: a target expression called "From North America" written as `return profile.geolocation.country == 'united states' || profile.geolocation.country == 'canada' || profile.geolocation.country == 'mexico';`
* IP override URL (at.js 1.*x*): `https://www.mycompany.com?mboxOverride.browserIp=60.234.0.39`, where `60.234.0.39` is an IP address in Auckland, used to test a global campaign that targets visitors in Auckland, New Zealand.

**Personas:**

* **marketer:** Can create an audience in the Target interface by dragging Geo into the audience builder pane. Can select Country/Region, State, City, Zip Code, Longitude, Latitude, DMA or Mobile Carrier, then specify an operator and a value. The page states that the geo information is determined from the first call of a new session. Where: "Create an audience with geo targeting".
* **developer:** Can use profile.geolocation values such as `profile.geolocation.country` and `profile.geolocation.zip` in profile scripts. Can use them as tokens such as `${profile.geolocation.city}` in offers and plugins. The page states that latitude and longitude have a maximum precision of five decimal places. Where: "Use geo information in profile scripts and tokens".

**Onboarding:**

* **Level:** Intermediate
* **First minimal step:** Select Audiences > Create Audience in the Target interface, name the audience, and drag Geo into the audience builder pane.

+++

<!-- ai-section-version: 1 | source-hash: f7ec442f -->
