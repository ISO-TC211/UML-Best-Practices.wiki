[Back to diagram design](https://github.com/ISO-TC211/UML-Best-Practices/wiki/Best-practices-for-diagram-design)

***

ISO19103 - Conseptual Schema Language have rules and recomendations for documentation of models, including which diagrams that should be part of the documentation. 


## Package dependency diagrams
According to requirement 17 and requirement 21 in ISO19103, all package dependencies shall be shown in one or more package diagrams for each package, including external package dependencies.

...Illustration...

## Package overview diagram
According to recommendation 16 in ISO19103, each package should have a overview diagram which shows all classes, without operations, attributes and role names. Associations may be shown if they are important for the context.

...Illustration...

## Context diagram for each classifier
According to requirement 18 in ISO19103, all model classifiers shall be documented in a context diagram where all attributes, operations and all relationships that are navigable from the central classifier are displayed. Closely related classifiers may share context diagram, but remember that [less is more](https://github.com/ISO-TC211/UML-Best-Practices/wiki/Less-is-more) - few elements and few perspectives for one diagram improves readability.

...Illustration...

## Major overview diagram
Overview diagrams consisting of all major classes in a document may be included if found feasible. Overview diagrams can focus on the most important parts of the model, and package diagrams can also give a full and complete picture of the whole package content.

...Illustration...