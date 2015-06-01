[Home](https://github.com/ISO-TC211/UML-Best-Practices/wiki) [Modelling](https://github.com/ISO-TC211/UML-Best-Practices/wiki/Best-practices-for-modelling)

***
**Short version: Use associations for classes and attributes for data types**
***

This page is inspired by Geert Bellkeens' blog post [Attribute or Association](http://bellekens.com/2011/08/10/uml-best-practice-attribute-or-association/).

UML and the General Feature Model in ISO19109 has two similar ways of providing characteristics to an object: **Attributes** and **associations**. The simple approach for characteristics of an object is attributes with the primitive data types from ISO19103 (Integer, CharacterString etc). But attributes can also have complex data types with several attributes of their own, for instance the Citation classes and data types from ISO19115 Metadata are widely used as characteristics of classes in other standards. The question in such cases is often when to use attributes with complex types, and when to use associations. 

In the General Feature Model, attributes and associations are both based on the metaclass PropertyType, and they are in many ways equivalent. As described in Geert Beelkens [blog post](http://bellekens.com/2011/08/10/uml-best-practice-attribute-or-association/), they are also based on the same mechanisms in the UML meta model, and will look quite similar in an implementation.

The basic rule to follow is to look at what kind of classifier the characteristic is based on. Is it a data type or a class? According to the UML specification, _"A data type is a special kind of classifier, similar to a class. It differs from a class in that instances of a data type are identified only by their value"_.

In other words, an instance of a data type can not exist on its own. Therefore, for characteristics based on data types, we should always use attributes. And on the other hand, for characteristics based on classes, an association will be the better solution.  

However, this basic rule has not been followed in all ISO/TC211 models, for various reasons. 












 