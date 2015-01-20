[Back to diagram design](https://github.com/ISO-TC211/UML-Best-Practices/wiki/Best-practices-for-diagram-design)

***

This page is inspired by rule five in Geert Bellkeens' blog post [5 rules for better UML diagrams](http://bellekens.com/2012/02/21/uml-best-practice-5-rules-for-better-uml-diagrams/).

Harmonizing the size of model elements is a good tool for improving readability. Subclasses and associated classes that are of equal importance to a main element should be equal in size, if possible. And you may also want to justify the heigth of an element to make [orthogonality] (https://github.com/ISO-TC211/UML-Best-Practices/wiki/Orthogonality) possible. 

In the figure bellow, all three subclasses of DQ_Result are of equal importance, but they have different number of attributes. The heigth and width are set equal for all three by selecting them, right-click and select _Same Heigth And Width_.

![Harmonized subclasses](https://github.com/ISO-TC211/UML-Best-Practices/blob/master/Illustrations/Figure%208%20Data%20quality%20result.png)

In the next figure, the associated classes to DQ_Element are set to the same size, to illustrate that they are of equal importance. The attributes of the associated classes are not relevant for the figure, and have been hidden to improve readability (see [less is more](https://github.com/ISO-TC211/UML-Best-Practices/wiki/Less-is-more))

![Harmonized size](https://github.com/ISO-TC211/UML-Best-Practices/blob/master/Illustrations/Figure%205%20Data%20quality%20element%20descriptors.png)
 
