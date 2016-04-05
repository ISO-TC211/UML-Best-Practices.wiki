[Home](https://github.com/ISO-TC211/UML-Best-Practices/wiki) [Basic UML](https://github.com/ISO-TC211/UML-Best-Practices/wiki/Basic-UML)
***

## What is UML
* UML is a graphical language for object oriented modeling
* UML is short for Unified Modeling Language.
* UML is developed by the Object Management Group (www.omg.org)
* UML version 2.4.1 is an internasjonal standard numbered ISO 19505:2012.

## UML Diagrams
The graphical language consists of diagrams with graphical model elements. In addition, a modeling tool will store textual definitions of model elements. If the graphic language is not enough, one may also enter keywords and restrictions in their own precise textual language.

UML has many different kinds of diagrams to describe information, behavior, use cases and components.
Geographic information is described mainly with 3 diagram types for static structure:
* [Package diagrams](https://github.com/ISO-TC211/UML-Best-Practices/wiki/Introduction-to-UML#model-elements-in-package-diagrams) shows packages and relationships between them.
* [Class diagram](https://github.com/ISO-TC211/UML-Best-Practices/wiki/Introduction-to-UML#model-elements-in-class-diagrams) shows the classes and associations between them. Class diagram shows the classes' names and attributes.
* [Object Diagrams](https://github.com/ISO-TC211/UML-Best-Practices/wiki/Introduction-to-UML#model-elements-in-object-diagrams) can display real instances that describe the real world.

The diagrams show the different types of model elements graphically.

## Model elements in package diagrams
* A UML package is a container for a group of elements, and is represented by a tabbed folder in package diagrams.
* Package dependencies shows that classes in one package need classes from another package. This is illustrated with a dashed arrow, pointing to the package which the other package is depending on. 

In the diagram below, the package _Lineage information_ contains classes that need classes from the package _Citation and responsible party information_. More specific - several classes in Lineage information have attributes with data type CI_Citation, which again is defined in _Citation and responsible party information_.

![Simple package diagram](https://github.com/ISO-TC211/UML-Best-Practices/blob/master/Illustrations/Simple%20Package%20diagram.png)





## Model elements in class diagrams

## Model elements in object diagrams