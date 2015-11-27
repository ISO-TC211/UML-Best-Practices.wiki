[Home](https://github.com/ISO-TC211/UML-Best-Practices/wiki) [Modelling](https://github.com/ISO-TC211/UML-Best-Practices/wiki/Best-practices-for-modelling)
***
## Prefixes
> In older UML editors there were “bugs” that would not allow different packages to contain elements with the same name. For this reason, ISO TC 211 at that time introduced, essentially, “namespace” prefixes to the classifier names, like “GM_” for geometry and “TP_” for topology. 

In the current UML editors (Enterprise Architect in particular), the separation of packages is handled correctly and therefore the prefixes used in older standards are not longer needed. Where confusion in a diagram is possible, the namespace packages can be easily displayed to clarify the intent of the diagram. 

However, in some cases there may still be a value in the prefixes - for human readability. But the main rule of thumb is to view namespaces in diagrams instead.

## Rules and recomendations from ISO19103
ISO19103 - Conceptual Schema Language - have several rules and recomandations for naming of packages, classes, attributes and roles. The main rules is 
> Requirement 16: The names of UML elements shall be case-insensitive unique within their namespace and not contain white space.

Remark: For attributes and roles, the namespace is the class.
In addition, there are several recomendations that should be followed:
> Recomendation 8: Names of UML elements should use precise and understandable technical names for classifiers, attributes, operations and parameters.

> Recommendation 9: Names of UML elements should use short parameter names when the parameter container or type carries meaning.

Example: If the name of the class is "Building", an attribute should not be named "buildingName", only "name". 

> Recommendation 10: Names of UML elements should combine multiple words as needed to form precise and understandable names without using any intervening characters (such as “_”, “-”or space).

> Recommendation 11: For UML attributes and operation names, association roles and parameters, capitalize only the first letter of each word after the first word that is combined in a name. Capitalize the first letter of the first word for each name of a classifier, package, type specification and association names.

Example: A class may be named **T**ransport**L**ink, and have attributes **v**alid**F**rom and **v**alid**T**o.

