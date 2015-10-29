[Home](https://github.com/ISO-TC211/UML-Best-Practices/wiki) [Basic UML](https://github.com/ISO-TC211/UML-Best-Practices/wiki/Basic-UML)
***

## Introduction
> In ISO19103, requirement 4 states that a model shall have documented a clear description of its **level of abstraction**. 

**“Level of abstraction”** refers to the amount of detail captured in a model, and **how specific that detail is to a particular implementation**. Models may range in abstraction from definitions of the underlying patterns in modeling, to definitions of concepts, through to platform-specific implementation specifications. 

Four main levels of abstraction are described in ISO19103:

1. **Metamodels** (Most abstract - metamodels like the General Feature Model from ISO19109 and the UML Metamodel from ISO19505)

2. **Conceptual Schema - Abstract Schema** (Core models with basic concepts, i.e. geometry and topology from ISO19107)

3. **Conceptual Schema - Application Schema** (Still conceptual models, but spesific for applications. I.e. Roads, Buildings)

4. **Implementation Schemas** (Schemas for spesific implementations, i.e. GML application schemas (XSD))

The figure bellow is an illustration of the different levels of abstraction.
![Figure 4 from ISO19103 (ISO/TC211 Harmonized model)](https://github.com/ISO-TC211/UML-Best-Practices/blob/master/Illustrations/Figure%204%20-%20Levels%20of%20Abstraction.png)

Ref [OGC Domain modelling cookbook](https://github.com/ISO-TC211/UML-Best-Practices/blob/master/Reference%20material/11-107_OWS-8_Domain_Modelling_Cookbook.pdf) page 16-17