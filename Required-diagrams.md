[Back to diagram design](https://github.com/ISO-TC211/UML-Best-Practices/wiki/Best-practices-for-diagram-design)

***

ISO19103 - Conseptual Schema Language have rules and recomendations for documentation of models, including which diagrams that should be part of the documentation. In addition, there are some other useful diagrams that should be included.

## Package dependency diagrams
According to requirement 17 and requirement 21 in ISO19103, all package dependencies shall be shown in one or more package diagrams for each package, including external package dependencies.

## Package overview diagrams
According to recommendation 16 in ISO19103, each package should have a overview diagram which shows all classes, without operations, attributes and role names. Some associations may be shown if they are important for the context.

## Perspective specific diagrams
Diagrams with focus on specific parts of the model and the major classifiers in this perspective are useful for understanding the model. Remember that [less is more](https://github.com/ISO-TC211/UML-Best-Practices/wiki/Less-is-more) - few elements and few perspectives for one diagram improves readability. Do not show attributes and associations that are not relevant for the given perspective.

## Code lists, enumerations and data types
Specific diagrams with all code lists and enumeration or all data types in a package are also useful. These classifisers are often reused in different parts of a model, and it is much help in having them all collected in one diagram. 

## Context diagram for each classifier
According to requirement 18 in ISO19103, all model classifiers shall be documented in a context diagram where all attributes, operations and all relationships that are navigable from the central classifier are displayed. Closely related classifiers may share context diagram, but remember that [less is more](https://github.com/ISO-TC211/UML-Best-Practices/wiki/Less-is-more) here as well - few elements and few perspectives for one diagram improves readability.