---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** Explains how to use the open-source Velocity design language to customize recommendation designs in Adobe Target Recommendations.

**Intents:**

* Use Velocity logic and syntax, such as loops and conditions, in a recommendation design instead of JavaScript.
* Display entity attributes in a design with the `$entityN.variable` syntax.
* Treat an entity attribute as a numeric value to perform a math operation or a comparison.
* Display the key item next to the recommended products with the `$key` attribute.
* Replace values within a string, such as the decimal point delimiter.
* Control the dynamic sizing of the entity display and check for blank values.

**Glossary:**

* **Velocity** *(product-specific)*: the open-source design language used to customize recommendation designs.
* **VTL Identifier**: the Velocity Template Language identifier that follows the leading `$` character in a Velocity entity attribute name.
* **`$key`**: the attribute that the recommendation is based on, used in a design instead of the `$entity` attribute to show the key item.
* **`algorithm.name`** and **`algorithm.dayCount`**: entity attributes that can be used in designs so that one design can be used to test multiple criteria and the criteria name can be dynamically displayed. `dayCount` is the number of days of data used in the criteria.

**Guardrails:**

* The maximum number of entities that can be referenced in a design, either hard-coded or through loops, is 99 (hard limit).
* The design script can contain up to 65,000 characters (hard limit).
* Entity attributes sent to Recommendations in the `productPage` mbox or the CSV upload can be displayed in a design, with the exception of "multi-value" attributes. Target does not pass attributes of type "multi-value" as an array over which a design can iterate.
* Entity attribute names must follow Velocity shorthand notation, which consists of a leading `$` character followed by a VTL Identifier. The VTL Identifier must start with an alphabetic character (a-z or A-Z).
* Velocity entity attribute names are restricted to alphabetic characters (a-z, A-Z), numeric characters (0-9), the hyphen ( - ) and the underscore ( _ ).
* If a profile script is used in a design, the `$` preceding the script name must be escaped with a `\` (backslash).
* To treat an entity attribute as a numeric value, ensure that the entity attribute is not blank. This is required for the design parser of Target Recommendations to validate and save the design.

**Terminology:**

* Canonical name: Velocity Template Language (VTL) Identifier
* Acronym: VTL (Velocity Template Language)
* Acronym: VEC (Visual Experience Composer)
* Synonyms: "Adobe Target Recommendations" = "Target Recommendations" = "Recommendations"

**FAQ:**

* Which entity attributes can be displayed in a design? Entity attributes sent to Recommendations in the `productPage` mbox or the CSV upload can be displayed, with the exception of "multi-value" attributes.
* How does a Velocity design treat entity attributes by default? A Velocity design treats all entity attributes as string values.
* How can an entity attribute be treated as a numeric value? Declare a dummy variable and initialize it to an arbitrary integer or double value, ensure that the entity attribute is not blank, pass the entity attribute into the `parseInt` or `parseDouble` method on the dummy variable, then perform the math operation or comparison on the new numeric value.
* What does the Visual Experience Composer (VEC) show when the key item is taken from the profile of the visitor, such as "last purchased item"? Target displays a random product in the VEC, because a profile is not available while the activity is designed. When visitors view the page, they see the expected key item.
* How can a design replace the decimal point delimiter used in the United States with the comma delimiter used in Europe and other countries? Use the `replace` method on the value, as in `$entity1.value.replace(".", ",")`.

**Examples:**

* To add text after the value of an attribute, before a tag that indicates that the attribute name has finished, use formal notation to enclose the name of the attribute, for example `${entity1.thumbnailUrl}.gif`.
* Calculating a discount price: to reduce the displayed price of an item by $0.99, the example declares `#set( $double = 0.1 )`, checks that `$entity1.get('priceBeforeDiscount')` is not blank, applies `parseDouble` and subtracts 0.99. When the value is blank, it displays "Item price unavailable".
* Choosing the number of stars to display: to display an appropriate number of stars based on the numerical average customer rating of an item, the example applies `parseDouble` to `$entity1.get('rating')` and compares the result to 4.5, 3.5, 2.5 and 1.5. When the rating is blank, it displays a default image.
* Calculating the time in hours and minutes: to display the length of a movie in hours and minutes when the length is stored in minutes, the example applies `parseInt` to `$entity1.get('length_minutes')`, divides by 60 for the hours and uses `% 60` for the minutes.
* Displaying a key item: to show the key item alongside the other recommended products, such as the current item for reference next to the recommendations, create a column in the design that uses `$key` instead of `$entity`, for example `$key.pageURL`, `$key.thumbnailUrl`, `$key.name`, `$key.message` and `$key.value`.
* Performing replacements in a string value: a single line, `$entity1.value.replace(".", ",")`, replaces the decimal point delimiter in a value. A complete conditional example of a sale price uses `#if($entity1.hasSalesprice==true)` to display both `$entity1.salesprice` and `$entity1.value` with the comma delimiter.
* Customizing the design size and checking for blank values: the example accommodates a 1-to-many result to avoid creating empty HTML elements when not enough matching entities are returned from Recommendations. This script is best for scenarios when backup recommendations would not make sense and Partial Design Rendering is enabled. It replaces the existing HTML portion in the 4x2 default design. If a fifth entity exists, the script inserts a closing div and opens a new row with `<div class="at-table-row">`. With 4x2, the maximum number of results shown is eight, which can be customized for smaller or larger lists by modifying `$count <=8`. The logic does not balance the entities on multiple rows: the top row displays four items before starting a second row.

**Personas:**

* **developer:** Can display entity attributes sent in the `productPage` mbox or the CSV upload, except multi-value attributes, by naming them with a leading `$` followed by a VTL Identifier that starts with a letter (a-z or A-Z). Can use alphabetic, numeric, hyphen and underscore characters in attribute names. If a profile script is used in a design, must escape the `$` preceding the script name with a `\` (backslash). The page states that a design can reference at most 99 entities and that the design script can contain up to 65,000 characters. Where: "Guardrails".
* **marketer:** Can use Velocity logic and syntax, such as loops and conditions, in a recommendation design instead of JavaScript. Can display the key item next to the recommended products with the `$key` attribute. Can replace values within a string, such as the decimal point delimiter. Can control the dynamic sizing of the entity display and check for blank values. Where: "Intents".

**Onboarding:**

* **Level:** Intermediate, Experienced
* **First minimal step:** Declare a dummy variable and initialize it to an arbitrary integer or double value to treat an entity attribute as a numeric value.

+++

<!-- ai-section-version: 1 | source-hash: c5a390ba -->
