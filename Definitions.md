[Home](https://github.com/ISO-TC211/UML-Best-Practices/wiki) [Modelling](https://github.com/ISO-TC211/UML-Best-Practices/wiki/Best-practices-for-modelling)
***
## Rules and recomendations
_ISO19103 - Conceptual Schema Language_ and_ ISO19109 - Rules for Application Schemas_ have several rules and recomandations for definitions of packages, classes, attributes and roles:

### ISO 19103
**General**
> **Requirement 3**: All normative class models shall contain definitions sufficient for understanding of all classes, attributes, associations, operations and appropriate data type definitions.

**Enumerations and codelists**
> **Requirement 7** (enumerations and codelists): As the values of enumerated types are concepts, each value shall have a definition for the value.

**Naming and namespaces**
> **Recommendation 12**: UML elements should use documentation fields to further explain the meanings (semantics) of named elements.

**Documentation of models**
> **Requirement 19**: Each classifier shall have a definition describing its intended meaning or semantics.

> **Requirement 20**: Each package, classifier, operation, attribute, association role, association and constraint shall have a textual description in the text near its context diagram.

### ISO 19109
**Documentation of an application schema**
> **/req/uml/documentation**: An application schema shall be documented.
> The textual definition of each CLASS, ATTRIBUTE, ASSOCIATION ROLE,
> OPERATION and CONSTRAINT should be recorded using the primary
> documentation facility provided by the tool if this information can be exported.

> Secondary descriptions and informative notes for each PACKAGE, CLASS,
> ATTRIBUTE, ASSOCIATION ROLE, OPERATION and CONSTRAINT may be
> recorded using a TAGGED VALUE with the name “description”.

> If a CLASS or other UML component is an implementation of a model element
> defined in a feature catalogue, the reference to the catalogue shall be
> documented in a TAGGED VALUE with the name “catalogue-entry”.


**Documenting classes, attributes, association roles** 
* ref [INSPIRE Repository tutorial](https://github.com/ISO-TC211/UML-Best-Practices/blob/master/Reference%20material/INSPIRE_UML_repository_tutorial.pdf) page 8

* use of notes field and tagged values