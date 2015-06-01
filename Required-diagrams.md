[Back to diagram design](https://github.com/ISO-TC211/UML-Best-Practices/wiki/Best-practices-for-diagram-design)

***

ISO19103 - Conseptual Schema Language have rules and recomendations for documentation of models, including which diagrams that should be part of the documentation. 

Recommendation 16:
For each package it is recommended to have a class diagram for the entire package
(without any associations, operations or attributes shown).

Requirement 18:
All classifiers shall be documented in a "context diagram" where all attributes,
operations and all relationships that are navigable from the central classifier are
displayed.

Requirement 19: 
Each classifier shall have a definition describing its intended meaning or semantics.
(relates to https://github.com/ISO-TC211/UML-Best-Practices/wiki/Best-practices-for-modelling - definitions)

Requirement 20:
Each package, class, operation, attribute, association role, association and constraint shall have a textual description in the text near its context diagram.
(documentation, not UML?)

Requirement 21:
Package dependency diagrams shall be included, including external package dependencies.

Also:
Overview diagrams consisting of all major classes in a document may be included if found feasible. Overview diagrams can focus on the most important parts of the model, and package diagrams can also give a full and complete picture of the whole package content