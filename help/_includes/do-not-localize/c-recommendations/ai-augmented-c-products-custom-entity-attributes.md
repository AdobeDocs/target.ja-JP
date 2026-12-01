---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** Single- and multi-value custom entity attributes define additional information about items in the Adobe Target Recommendations catalog, and this page explains the limits, how to send them, and how operators and designs treat multiple values.

**Intents:**

* Define single-value and multi-value custom entity attributes for items in the catalog.
* Send a multi-value custom entity attribute as a valid JSON array.
* Implement multi-value attributes with feeds (CSV), `targetPageParams`, or the Delivery API.
* Predict the result of an operator applied to a multi-value custom attribute in algorithm inclusion rules, catalog rules, and exclusion rules.
* Display multi-value attributes in a design.

**Glossary:**

* **Custom entity attribute** *(product-specific)*: an attribute that defines additional information about items in the catalog. It can be used in algorithm inclusion rules, catalog rules, and exclusion rules, and it can be displayed in designs.
* **Single-value attribute**: a custom entity attribute with one value, formed the same way as a single-value predefined entity attribute, for example `entity.genre=genre1`.
* **Multi-value attribute**: a custom entity attribute that contains several values and is sent as a valid JSON array, for example `entity.genre=["genre1", "genre2"]`.
* **Double**: a Java data type. For operators that require numeric values, converting to double eliminates non-numeric values from consideration in the results.

**Guardrails:**

* You can include up to 100 custom entity attributes.
* The maximum length of single-value entity custom attributes is 15,000 characters for one- and two-byte UTF-8 encoded languages such as English and other Latin-script alphabets, or 10,000 characters for three-byte UTF-8 encoded languages such as Chinese, Japanese and Korean.
* Multi-value entity custom attributes can contain no more than 500 values. Each individual value is limited to 100 characters. The total number of characters across all values must conform to the limitations for the maximum length of single-value entity custom attributes.
* A multi-value custom entity attribute must be sent as a valid JSON array.
* Recommendations does not support mixed value types in multi-value entity attributes. Arrays must contain a single value type. For example, `["AB",1,true]` is not supported.
* You cannot use predefined entity attribute names for custom entity attributes.
* The attribute `entity.environment` is reserved by the system and cannot be used for custom entity attributes. Attempts to pass `entity.environment` using `targetPageParams`, feeds, or APIs will be ignored.
* After a custom attribute is sent as a valid JSON array, the attribute is treated as a multi-value attribute for all products in the catalog. To change an attribute from multi-value to single-value, you must delete your catalog and upload corrected product data. Deleting your catalog does not delete the historical data associated with your product IDs.
* When implementing multi-value attributes, double quotes must be escaped.

**Applicability:**

* Multi-value custom entity attributes are supported when using feeds (CSV), `targetPageParams`, and the Delivery API to upload products.
* The operators Dynamically matches, Dynamically does not match, and Dynamically ranges are only available in item-based algorithms.
* The operators Greater than or equal to, Less than or equal to, and Dynamically ranges apply to numeric values only.

**Terminology:**

* Canonical name: Custom entity attributes (the page also writes "custom attribute", "entity custom attributes" and, for multi-value, "multi-valued custom attributes").
* Product name: Adobe Target Recommendations (written "Recommendations" in the body).
* Variants: "single-value" and "multi-value" custom entity attributes.

**FAQ:**

* **How do I send a multi-value custom entity attribute?** Send it as a valid JSON array, for example `entity.genre=["genre1", "genre2"]`. In a Delivery API mbox parameter, pass it as a string value containing an escaped JSON array.
* **What happens when I send new values for a multi-value attribute?** New values replace current values; they are not appended. Empty arrays ( [] ) are treated as having no values.
* **How does an operator work on a multi-value custom attribute?** The result is true if at least one value in the list passes the operation (boolean or). For negative operators, all attribute values must pass (boolean and); for example, with the operator `notEquals`, the result is false if any value matches.
* **What happens to values that cannot be converted to double?** For operators that require numeric values, each value is converted to double, and values that cannot be converted are skipped while the rule runs.
* **How does a multi-value attribute appear in a design?** It appears as a comma-separated list when referenced in a design.
* **Where are entity attribute values displayed?** Entity attribute values are displayed in the product view.

**Examples:**

* Valid JSON arrays supported by Recommendations: `["AB","BC"]` (all values are strings) and `[1,2]` (all values are numeric).
* `targetPageParams` example of sending a multi-value attribute: `'entity.MultiValueAttribute': '["X", "Y", "Z"]'`.
* CSV example of a valid JSON array with escaped double quotes: `"[""test"", ""value""]"`. Spreadsheet software shows `["1","2","3"]`, while the raw file shows `"[""1"",""2"",""3""]"`.
* Delivery API example of sending a multi-value attribute in an mbox parameter: `"entity.MultiValueAttribute": "[\"X\", \"Y\", \"Z\"]"`.
* Rule `message contains abc`: with `entity.genre = ["ab", "bc", "de"]` the result is false because no value contains `abc`; with `entity.genre = ["abcde","de","ef"]` the result is true because one value contains `abc`.
* Rule `genre not equals abc`: with `["abc", "de", "ef"]` the result is false because one value is equal to `abc`; with `["ab", "bc", "de"]` the result is true.
* Rule `price greater than or equal to 100` with `["10", "20", "45", "de"]`: the result is false, and the value `de` is skipped because it cannot be converted to double.
* Design reference: when `entity.genre=["genre1","genre2"]` is referenced in a design as `$entity<N>.genre`, the result is `genre1, genre2`.

**Best practices:**

* Use caution when editing a raw catalog CSV file directly, because spreadsheet software adds double quotation marks around JSON string values in custom multi-value attributes, which can make working directly with the raw file unwieldy.

**Related pages:**

* Predefined entity attribute names that cannot be used for custom entity attributes: Entity Attributes (c-recommendations/c-products/entity-attributes.md)

**Personas:**

* **developer:** Can send multi-value custom entity attributes with feeds (CSV), `targetPageParams`, and the Delivery API. With the Delivery API, they are passed in an mbox parameter as a string value containing an escaped JSON array. Double quotes must be escaped. The page states that new values replace current values and are not appended. Where: "Implementing multi-value attributes".
* **marketer:** Can apply operators to multi-valued custom attributes in algorithm inclusion rules, catalog rules, and exclusion rules, where the result is true if at least one value passes the operation. The page states that for negative operators, all attribute values must pass. Where: "Using operators with multi-value attributes".

**Onboarding:**

* **Level:** Intermediate, Experienced
* **First minimal step:** Send a multi-value custom entity attribute as a valid JSON array, for example `entity.genre=["genre1", "genre2"]`.
* **Previous:** Check predefined entity attribute names that cannot be used for custom attributes: Entity Attributes (c-recommendations/c-products/entity-attributes.md)

+++

<!-- ai-section-version: 1 | source-hash: ff533c48 -->
