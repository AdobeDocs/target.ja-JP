---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** The page explains how to create audiences in Adobe Target based on network details, such as ISP, domain name, and connection speed.

**Intents:**

* Create an audience in Adobe Target based on network details.
* Choose between the ISP, Domain Name, and Connection Speed options of Network.
* Target visitors by ISP using the ISP name rather than the popular name.
* Test the ISP and domain name values with the `mboxOverride.browserIp= URL` parameter.

**Glossary:**

* **ISP:** An organization that provides internet access to its subscribers, usually at a monthly or yearly fee. Many ISPs provide additional services, such as web hosting or email. The ISP field is either a commercial ISP (such as Comcast or TimeWarner) or another entity such as a business or educational institution.
* **Domain Name (Network):** The domain name for the visitor's IP address. It is related to the visitor's IP address, is sometimes called a hostname, and is similar to the ISP name.
* **Connection Speed (Network):** The speed of the visitor's connection to the internet. Options include: broadband, cable, dialup, mobile, oc3, oc12, satellite, t1, t2, wireless, and xdsl.

**Guardrails:**

* The Connection Speed field is based on the type of connection and not the actual speed itself. Target cannot determine the exact connection speeds of connections.
* The Broadband connection type is used when there is no indication of other connection types so a specific type cannot be chosen.

**Terminology:**

* Canonical name: Network
* Do not confuse: "Domain Name" in Network (the domain name for the visitor's IP address) ≠ the domain name of the website you are using with Target

**FAQ:**

* **How do I create an audience based on network details in Target?** In the Target interface, go to Audiences > Create Audience, add Network to the audience builder pane, and select ISP, Domain Name, or Connection Speed.
* **Which network details can I use to create an audience?** You can create audiences based on network details, such as ISP, domain name, and connection speed.
* **Should I use the ISP name or the popular name when targeting based on ISP?** Use the ISP name, not the popular name.
* **Does the Domain Name option refer to the domain name of my website?** No. The Domain Name option is the domain name for the visitor's IP address, not the domain name of the website you are using with Target.
* **Can Target determine the exact connection speed of a visitor?** No. Target cannot determine the exact connection speeds of connections, and the Connection Speed field is based on the type of connection.
* **How can I test the ISP and domain name values?** You can use the sample IP addresses given in the ISP table, or enter your own, and then use the `mboxOverride.browserIp= URL` parameter to mimic that IP address.

**Examples:**

* An audience that targets visitors using AT&T with a connection speed of Mobile (shown in the page's Network illustration).
* Popular ISPs in the United States listed on the page in a table with the columns Popular Name, ISP Name, Domain Name, and Sample IP Address (some rows have no sample IP address; the sample IP addresses given can be used to test the ISP and domain name values). For example, Comcast has the ISP name Comcast Cable Communications, Inc., the domain name `*.comcast.net`, and the sample IP address 76.27.24.28.

**Best practices:**

* When targeting based on ISP, use the ISP name, not the popular name. Ensure that you build the rule to be case-insensitive or always use lowercase format.

**Personas:**

* **marketer:** Can create an audience in Adobe Target based on network details, such as ISP, domain name, and connection speed. To do so, select Audiences > Create Audience, name the audience, add an optional description, drag and drop Network into the audience builder pane, select Select, and then select one of the options. Where: "Network".

**Onboarding:**

* **Level:** Beginner, Intermediate
* **First minimal step:** In the Target interface, select Audiences > Create Audience.

+++

<!-- ai-section-version: 1 | source-hash: e0308221 -->
