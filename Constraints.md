[Back to modelling](https://github.com/ISO-TC211/UML-Best-Practices/wiki/Best-practices-for-modelling)

[Back to diagram design](https://github.com/ISO-TC211/UML-Best-Practices/wiki/Best-practices-for-diagram-design)

***

# What are constraints
A constraint is a "_condition or restriction expressed in natural language text or in a machine readable language for the purpose of declaring some of the semantics of an element_" (ref. ISO19103). Constraints are important as they add precision to the models, for instance by setting conditions under which an attribute is mandatory. Expressing constraints at the conceptual level is important for validation, management and maintenance of data.

ISO19109 has some examples of contraints:
* A constraint may specify an acceptable combination of attribute values in one or more feature instances
(that may belong to different types);
* A constraint may restrict the cardinality of an association between feature instances;
* A constraint may require that if the real-world phenomenon is of a certain size, the feature instance be
represented by a certain subtype of GM_Object;
* The behaviour of a feature, as defined in a feature operation, may be restricted by a constraint. 

# How to express constraints
Constraints in UML can be expressed in natural language or in a machine readable language, normaly Object Constraint Language (OCL). **Recommendation 14** in ISO19103 states that "_Constraints should be expressed using the Object Constraint Language (OCL) as defined in OCL 2.0. In addition, constraints should be expressed in natural language in the accompanying documentation of the model_". The OCL expression is important for implementation (but not mandatory), while the natural language expresion is important for human understanding of the model. 

## Write the natural language first
Writing constraints in OCL is not very intuitive, so it is recommended to **write the natural language first**, and then add the OCL expression based on this.

## How to write OCL
* The [INSPIRE Repository tutorial](https://github.com/ISO-TC211/UML-Best-Practices/blob/master/Reference%20material/INSPIRE_UML_repository_tutorial.pdf) has some hints on how to write OCL on page 10-11.
* The past and current OCL specifications can be found on this address: http://www.omg.org/spec/OCL/.
* A helpful guide for writing OCL: [CABOT, Jordi and GOGOLLA, Martin. Object Constraint Language (OCL): A Definitive Guide. In : *Formal Methods for Model-Driven Engineering*. Springer Berlin Heidelberg, 2012. p. 58–90. Lecture Notes in Computer Science](http://modeling-languages.com/wp-content/uploads/2012/03/OCLChapter.pdf).

## The use of constraints in implementations
For the use of constraints in implementations, it should be noted that ISO19136 (GML) - annex E states that "_All OCL constraints are ignored. The assessment of the validity of the instance model with respect to these constraints is the task of the application processing the GML instances.
NOTE: The Schematron language may be used to express OCL constraints as part of the XML Schema representing
the GML application schema._". Which means that the GML application schemas does not include the contraints, they have to be handled in Schematron or in the applications used for processing data.


According to ISO19103, constraints may be described in a note that is attached to the element, or in the class itself, but: 
* It is recommended to **describe the constraints on the class itself, to make sure the constraint always follows the class** in diagrams.

# Tool support for constraints

## Enterprise Architect

In Enterprise Architect, constraints on a class/enumeration/data type are accessed from the properties, under _Constraints_. 
* To write an OCL expression: select _Type_ = _OCL_. The natural language expression can be added
  * as the name of the constraint
  * in the constraint itself, using the comment syntax: /* ... */
* To write a pure natural language expression: select _Type_ = _Invariant_

Do not add the context part, since that is implied via the GUI.

When saving a constraint with type OCL, EA will perform a (simple) syntax validation and will display a message about whether the OCL constraint is valid or not according to EA.

To show constraints in a diagram:
* To show contraints for all elements in a diagram: Select _Diagram_ - _Properties_ - _Elements_ and check _Constraints_ on.
* To show constraints for a single element: Select _Element_ - _Feature and Compartment Visibility_ and check _Constraints_ on.

The figure below shows the difference between constraints on the class itself, and as a note.

![Constraints](https://github.com/ISO-TC211/UML-Best-Practices/blob/master/Illustrations/Constraints.png)

Constraints can be attached to attributes and associations too. However, there does not seem to be a way to display constraints attached to attributes in diagrams.

## ShapeChange
See http://shapechange.net/app-schemas/constraints/