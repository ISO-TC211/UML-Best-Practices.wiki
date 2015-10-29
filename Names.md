[Home](https://github.com/ISO-TC211/UML-Best-Practices/wiki) [Modelling](https://github.com/ISO-TC211/UML-Best-Practices/wiki/Best-practices-for-modelling)
***

> In older UML editors there were “bugs” that would not allow different packages (with essentially different namespaces) to contain elements with the same name. For this reason, ISO TC 211 at that time introduced, essentially, “namespace” prefixes to the classifier names, like “GM_” for geometry and “TP_” for topology. 

This was more a protective step to make sure that the internal linkages of the UML editors referenced the correct type. In the current UML editors (Enterprise Architect in particular), the separation of packages is handled correctly and therefore the prefixes used in older standards are not longer needed. Where confusion in a diagram is possible, the namespace packages can be easily displayed to clarify the intent of the diagram. 

