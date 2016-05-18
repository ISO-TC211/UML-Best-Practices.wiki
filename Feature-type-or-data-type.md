Conceptual classes in UML modelas may represent physical objects like rivers, roads or buildings, but also more abstract objects like organisations, transactions or observations. Identifying conceptual [classes](https://github.com/ISO-TC211/UML-Best-Practices/wiki/Introduction-to-UML#classes) is the first and probably the most important step of domain modeling, and the question often arises whether something is a conceptual class (feature type within ISO/TC211) or an attribute to a class, with an according data type. 

A data type is a special kind of classifier, similar to a class. It differs from a class in that instances of a data type are identified only by their value. In other words - it does not exist as identifiable instances of its own, only as values for one or more attributes. Data types are typically used when it is not meaningful with unique identification of a single value (or a set of values). 

There is no strict answear to the question of when to use conceptual classes versus data types, but a basic rule in UML modeling is to keep the model and the implmentation of the model as simple as possible.  

> **In cases of doubt - use conceptual classes instead of data types**
