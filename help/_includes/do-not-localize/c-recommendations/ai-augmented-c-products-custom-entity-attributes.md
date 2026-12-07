---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** Single- and multi-value custom entity attributes define additional information about items in the Adobe Target Recommendations catalog, and the page explains how to send them, how operators evaluate them in rules, and how they appear in designs.

**Intents:**

* Define single-value and multi-value custom entity attributes for catalog items.
* Send a multi-value attribute as a valid JSON array using feeds (CSV), `targetPageParams` or the Delivery API.
* Predict how operators evaluate multi-value attributes in algorithm inclusion rules, catalog rules and exclusion rules.
* Know which attribute names and value types are not supported.
* Know how multi-value attributes are displayed in a design.

**Glossary:**

* **Custom entity attribute:** an attribute, such as `entity.genre`, that defines additional information about an item in the catalog. It can contain a single value or multiple values.
* **Single-value attribute:** a custom entity attribute formed the same way as a single-value predefined entity attribute, for example `entity.genre=genre1`.
* **Multi-value attribute:** a custom entity attribute sent as a valid JSON array, for example `entity.genre=["genre1", "genre2"]`.
* **Predefined entity attribute:** an entity attribute whose name cannot be reused for a custom entity attribute.
* **`entity.environment`:** an attribute reserved by the system.
* **Double:** a Java data type. For operators that require numeric values, converting to double eliminates non-numeric values from consideration in the results.

**Guardrails:**

* Up to 100 custom entity attributes.
* Single-value entity custom attributes: maximum length of 15,000 characters for one- and two-byte UTF-8 encoded languages such as English and other Latin-script alphabets, or 10,000 characters for three-byte UTF-8 encoded languages such as Chinese, Japanese and Korean (hard limit).
* Multi-value entity custom attributes: no more than 500 values (hard limit). Each individual value is limited to 100 characters (hard limit). The total number of characters across all values must conform to the maximum length of single-value entity custom attributes.
* A multi-value attribute must be sent as a valid JSON array.
* Mixed value types in multi-value attributes are not supported. Arrays must contain a single value type.
* A multi-value attribute that includes a nested JSON array is treated as a single-value attribute.
* Predefined entity attribute names cannot be used for custom entity attributes.
* `entity.environment` is reserved by the system and cannot be used for custom entity attributes. Attempts to pass it using `targetPageParams`, feeds or APIs are ignored.
* After a custom attribute is sent as a valid JSON array, it is treated as a multi-value attribute for all products in the catalog.
* To change an attribute from multi-value to single-value, you must delete your catalog and upload corrected product data. Deleting your catalog does not delete the historical data associated with your product IDs.
* New values replace current values; they are not appended. Empty arrays are treated as having no values.
* Double quotes must be escaped, for example `"[""test"", ""value""]"` in CSV.
* Operators on multi-value attributes: a positive operator is true if at least one value passes (boolean or), and a negative operator requires all values to pass (boolean and). For example, with `notEquals` the result is false if any value matches.
* For operators that require numeric values, each value is converted to double, and values that cannot be converted are skipped while the rule runs.

**Applicability:**

* Multi-value custom entity attributes are supported when using feeds (CSV), `targetPageParams` and the Delivery API to upload products.
* The operators Dynamically matches, Dynamically does not match and Dynamically ranges are only available in item-based algorithms.
* Operators apply to multi-value custom attributes in algorithm inclusion rules, catalog rules and exclusion rules.

**Terminology:**

* Canonical name: custom entity attributes — variants: single-value custom entity attributes, multi-value custom entity attributes.
* Do not confuse: "Equals" with "Does not equal" and the other negative operators, because positive operators need any value to pass while negative operators need all values to pass.

**FAQ:**

* **How many custom entity attributes can I include?** Up to 100.
* **How do I send a multi-value attribute?** As a valid JSON array, for example `entity.genre=["genre1", "genre2"]`, using feeds (CSV), `targetPageParams` or the Delivery API.
* **Can I mix strings and numbers in one array?** No. Arrays must contain a single value type, so `["AB","BC"]` or `[1,2]` are supported and mixed-value arrays are not.
* **Are new values added to the existing values?** No. New values replace current values; they are not appended.
* **How do I change an attribute from multi-value to single-value?** You must delete your catalog and upload corrected product data.
* **How does a rule evaluate a multi-value attribute?** The result is true if at least one value passes the operation, except for negative operators, where all values must pass.
* **How does a multi-value attribute appear in a design?** As a comma-separated list. For example, `entity.genre=["genre1","genre2"]` referenced as `$entity<N>.genre` gives `genre1, genre2`.

**Examples:**

* A custom attribute called `entity.genre` defines a book or movie.
* A ticket vendor creates attributes for an event venue to include a secondary performer, such as a visiting team in a sporting event or an opening act at a concert.
* Rule `message contains abc`: `entity.genre = ["ab", "bc", "de"]` gives false, and `entity.genre = ["abcde","de","ef"]` gives true.
* Rule `genre not equals abc` with `["abc", "de", "ef"]` gives false because one value is equal to `abc`.
* Rule `price greater than or equal to 100` with `["10", "20", "45", "de"]` gives false, and the value `de` is skipped because it cannot be converted to double.
* The raw CSV form of `["1","2","3"]` is `"[""1"",""2"",""3""]"`.
* In `targetPageParams`: `'entity.MultiValueAttribute': '["X", "Y", "Z"]'`.
* In the Delivery API, an mbox parameter: `"entity.MultiValueAttribute": "[\"X\", \"Y\", \"Z\"]"`.

**Best practices:**

* Use caution when editing a raw catalog CSV file directly, because spreadsheet software adds double quotation marks around cell contents and around JSON string values.

**Related pages:**

* To see the predefined entity attribute names that cannot be used for custom entity attributes: Entity Attributes (c-recommendations/c-products/entity-attributes.md)

**Personas:**

* **developer:** Can send a multi-value custom entity attribute as a valid JSON array, for example `entity.genre=["genre1", "genre2"]`, using feeds (CSV), `targetPageParams` or the Delivery API. In the Delivery API, the array is passed in an mbox parameter as a string value containing an escaped JSON array. Double quotes must be escaped, for example `"[""test"", ""value""]"` in CSV. The page states that multi-value attributes can contain no more than 500 values, each value is limited to 100 characters, and arrays must contain a single value type. Where: "Implementing multi-value attributes".
* **marketer:** Can apply operators such as Equals, Does not equal, Contains, Starts with and Ends with to multi-value custom attributes in algorithm inclusion rules, catalog rules and exclusion rules. Can also display a multi-value attribute in a design, where `$entity<N>.genre` gives `genre1, genre2`. The page states that the result is true if at least one value passes the operation, and that for negative operators all attribute values must pass. Where: "Using operators with multi-value attributes".

**Onboarding:**

* **Level:** Intermediate, Experienced
* **First minimal step:** Send a multi-value custom entity attribute as a valid JSON array, for example `entity.genre=["genre1", "genre2"]`, using feeds (CSV), `targetPageParams` or the Delivery API.
* **Success check:** Entity attribute values are displayed in the product view, and a multi-value attribute referenced in a design appears as a comma-separated list.
* **Previous:** You need the predefined entity attribute names, which cannot be used for custom entity attributes: Entity Attributes (c-recommendations/c-products/entity-attributes.md)

+++

<!-- ai-section-version: 1 | source-hash: beaf51f9 -->
