[Home](https://github.com/ISO-TC211/UML-Best-Practices/wiki) [Modelling](https://github.com/ISO-TC211/UML-Best-Practices/wiki/Best-practices-for-modelling)

***

--- what tagged values is ---

### From 19103
Stereotypes and tagged values extend existing UML model elements to adapt them for different purposes. In earlier versions of UML stereotypes and tagged values could be attached to every UML element in a flexible way, but in UML 2 they are defined and used within a profile. Stereotypes are specific metaclasses and tagged values are in this respect metaattributes

A tagged value is a tag value pair that can be used to add properties to model elements in UML. In UML 2 tagged values can only be applied to model elements that use a stereotype with a tag definition. Tagged values are shown in the form tag = value where tag is the tag name and value is a literal value. Tagged values are especially relevant for code generation or configuration management.
EXAMPLE A tagged value attached to a classifier can be defined as follows: {author = “Joe Smith”, deadline = 31 March 1997, status = analysis}.

Tagged values are defined as attributes for the stereotypes, for instance attribute 'codeList' of stereotype CodeList which represents a URI referencing the original code list maintained by e.g. some authority.

Recommendation 4. The value of the tagged value “codeList” should be a persistent URI identifying the code list.

--- tagged values from iso/tc211-standards ---
19109
| Stereotype|    Tagged value    |  Description |
|:----------|:-------------|:--------|
|ApplicationSchema|version|The application schema version|
|ApplicationSchema|description|Secondary descriptions and informative notes|
|ApplicationSchema|catalogue-entry|Rthe reference to a catalogue|
|ApplicationSchema|language|The primary language used for names and definitions in the application schema|
|ApplicationSchema|designation|The name of the package in an alternative language to the primary language. Shall be formatted according to the pattern:"{Name}"@{language}|
|ApplicationSchema|definition||
|FeatureType|designation|The name of the feature type or property type in an alternative language to the primary language. Shall be formatted according to the pattern:"{Name}"@{language}|
|FeatureType|description|Secondary descriptions and informative notes|
|FeatureType|definition|Textual definition in an alternative language to the primary language|

19136
Other?