[Back to modelling](https://github.com/ISO-TC211/UML-Best-Practices/wiki/Best-practices-for-modelling)

[Back to diagram design](https://github.com/ISO-TC211/UML-Best-Practices/wiki/Best-practices-for-diagram-design)

***

A constraint is a "_condition or restriction expressed in natural language text or in a machine readable language for the purpose of declaring some of the semantics of an element_" (ref. ISO19103). Constraints are important as they add precision to the models, for instance by setting conditions under which an attribute is mandatory. Expressing constraints at the conceptual level is important for validation, management and maintenance of data. 

**Recomendation 14** in ISO19103 states that "_Constraints should be expressed using the Object Constraint Language (OCL) as defined in OCL 2.0. In addition, constraints should be expressed in natural language in the accompanying documentation of the model_". The OCL expression is important for implementation, while the natural language expresion is important for human understanding of the model. 
* Writing constraints in OCL is not very intuitive, so it is recomended to **write the natural language first**, and then add the OCL expression based on this.
* The [INSPIRE Repository tutorial](https://github.com/ISO-TC211/UML-Best-Practices/blob/master/Reference%20material/INSPIRE_UML_repository_tutorial.pdf) has some hints on how to write OSC on page 10-11
* The OCL specification can be found on this address: [OCL 2.2](http://omg.org/spec/OCL/2.2/PDF/)

In Enterprise Architect, constraints may be described in a note that is attached to the element, or in the class itself. But it is recomended 