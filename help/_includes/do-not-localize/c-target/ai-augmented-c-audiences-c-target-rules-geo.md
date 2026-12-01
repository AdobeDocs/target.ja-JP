---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** Adobe Target audiences can target users based on their geographical location (country, state/province, city, zip/postal code, latitude, longitude, DMA, or mobile carrier), and the same geo information can be used in profile scripts and as tokens.

**Intents:**

* Create an audience that includes or excludes visitors based on their geography.
* Understand how a visitor's geo information is determined and how accurate it is.
* Use geo information in profile scripts.
* Use `profile.geolocation` values directly as tokens in offers, plugins, and so forth.
* Specify latitude and longitude values.
* Test an activity as if you are a user coming from a different location.

**Glossary:**

* **Geo location parameters** *(product-specific)*: parameters that let you target activities and experiences based on your visitors' geography. The data is sent with each Target request and is based on the visitor's IP address.
* **Mobile Carrier** *(product-specific)*: a geo option for which Target uses the IP address registration data (who owns the block of IP addresses) to determine the appropriate mobile carrier, using Mobile Country Codes (MCC) and Mobile Network Codes MNC.
* **`mboxOverride.browserIp`** *(product-specific)*: a url parameter that lets you override your IP address with an IP address from a different location when testing an activity.

**Guardrails:**

* A visitor's geo information is determined from the originating IP address of a Target location request (mbox request). The IP-to-geo resolution is done for the first call of a new session, so if the IP address of a visitor changes mid session of a visit, the geo information is still based on the IP address of the first call.
* Latitude and longitude values should be numeric values in degrees, with a maximum precision of five decimal places (hard limit). The latitude value should be between -90 and 90, and the longitude value should be between -180 and 180.
* Location granularity: country, state/province/region, city, and mobile carrier are global; zip/postal code is available for US, Germany, and Canada; DMA/ITV (UK) is available for US and UK.
* The accuracy of geo targeting depends on several factors. WiFi connections are more accurate than cellular networks. Cell tower-based network connections might be less accurate than wired or WiFi connections, and a visitor's IP address might be mapped to the visitor's ISP location, which might not be the same as the visitor's actual location.
* For DigitalEnvoy IP-based geographical information on wired or WiFi Internet connections, global accuracy is more than 99.9 percent at the country level and up to 97 percent at the city level.
* Because of the way AOL proxies its traffic, Target can only target AOL visitors at a country level.
* Target uses geo data during the session only, then the data is discarded.

**Applicability:**

* `mboxOverride.browserIp` is supported in at.js 1.*x* only; it is not supported in at.js 2.*x*.
* The accuracy information from DigitalEnvoy does not apply to cell tower-based networks.

**Terminology:**

* Canonical name: Geo (geo targeting); variants: "geo-targeting", "Geo location parameters".
* "Target location request" = "mbox request".
* Puerto Rico, Hong Kong, and other territories are treated as separate "Country" values.

**FAQ:**

* **How do I specify latitude and longitude?** The values should be numeric values in degrees, with a maximum precision of five decimal places. Latitude should be between -90 and 90, and longitude should be between -180 and 180.
* **How does geo-targeting work for mobile devices?** Most mobile device users access content via WiFi, which means Target's IP-based geo targeting is as accurate as on a desktop. Cell tower-based connections might be less accurate because the visitor's IP address is based on the tower where the signal is being picked up. Some mobile geo-location issues can be solved using the Geolocation API.
* **How does geo feature handle visitors from AOL?** Target can only target AOL visitors at a country level. To specifically target AOL users, you can set the region field to "aol".
* **What location granularity does geo-targeting provide?** Country, state/province/region, city, and mobile carrier are global; zip/postal code is available for US, Germany, and Canada; DMA/ITV (UK) is available for US and UK.
* **How can I test my activities as if I am a user coming from a different location?** With at.js 1.*x*, you can override your IP address using the `mboxOverride.browserIp` url parameter, and you clear your cookies before testing the activity. With at.js 2.*x*, install a browser extension/plugin (such as X-Forwarded-For Header for Chrome or Firefox) that lets you pass the x-forwarded-for header in your page requests.
* **Does Target capture (and store) information such as Zip Code when activity is targeted with geo-location targeting capabilities?** No, Target uses geo data during the session only, then the data is discarded.

**Examples:**

* Audience illustration: an audience that targets users accessing the activity from a latitude greater than 44° and a longitude less than 22°.
* Profile script: the following target expression called "From North America" uses geo information in a profile script: `return profile.geolocation.country == 'united states' || profile.geolocation.country == 'canada' || profile.geolocation.country == 'mexico';`
* Profile script attributes: `profile.geolocation.country`, `profile.geolocation.state`, `profile.geolocation.city`, `profile.geolocation.zip`, `profile.geolocation.dma`, `profile.geolocation.domainName`, `profile.geolocation.ispName`, `profile.geolocation.connectionSpeed`, `profile.geolocation.mobileCarrier`.
* Tokens: `${profile.geolocation.country}`, `${profile.geolocation.state}`, `${profile.geolocation.city}`, `${profile.geolocation.zip}`, `${profile.geolocation.dma}`, `${profile.geolocation.domainName}`, `${profile.geolocation.ispName}`, `${profile.geolocation.connectionSpeed}`, `${profile.geolocation.mobileCarrier}`, `${profile.geolocation.latitude}`, `${profile.geolocation.longitude}`.
* Targeting US AOL users: specify two targeting conditions, country exactly matches "united states" and region exactly matches "aol".
* Testing a global campaign that targets visitors in Auckland, New Zealand, from a company in the UK (at.js 1.*x*): `https://www.mycompany.com?mboxOverride.browserIp=60.234.0.39`, assuming that `60.234.0.39` is an IP address in Auckland.

**Personas:**

* **marketer:** Can create an audience with geo targeting by selecting Audiences > Create Audience, dragging Geo into the audience builder pane, and selecting Country/Region, State, City, Zip Code, Longitude, Latitude, DMA, or Mobile Carrier. Can then specify an operator and the appropriate value, and optionally set up additional rules. The page states that geo information is based on the IP address of the first call of a new session, even if the IP address changes mid session. Where: "Create an audience with geo targeting".
* **developer:** Can use geo information in profile scripts with `profile.geolocation.country`, `profile.geolocation.state`, `profile.geolocation.city`, `profile.geolocation.zip`, `profile.geolocation.dma`, `profile.geolocation.domainName`, `profile.geolocation.ispName`, `profile.geolocation.connectionSpeed`, and `profile.geolocation.mobileCarrier`. Can write a target expression called "From North America" that compares `profile.geolocation.country` to 'united states', 'canada', or 'mexico'. Where: "Use geo-targeting in profile scripts".

**Onboarding:**

* **Level:** Intermediate
* **First minimal step:** In the Target interface, select Audiences > Create Audience, name the audience, and drag Geo into the audience builder pane.

+++

<!-- ai-section-version: 1 | source-hash: 65cf047b -->
