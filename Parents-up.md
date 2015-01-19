[Back to diagram design](https://github.com/ISO-TC211/UML-Best-Practices/wiki/Best-practices-for-diagram-design)

***

This page is inspired by rule four in Geert Bellkeens' blog post [5 rules for better UML diagrams](http://bellekens.com/2012/02/21/uml-best-practice-5-rules-for-better-uml-diagrams/).

The elements that are highest in a hierarchy should also be placed highest in a diagram. In other words: 
* Subclasses should be placed bellow their parents. 
* In aggregation relationships, the element on "whole-side" should never be bellow the element on the "part-side".
* For realizations, the original element should be on top.

In the first diagram bellow, subclasses are placed above their mothers. This makes it difficult to understand the hierarchy in the diagram:
![Parents up - wrong](https://github.com/ISO-TC211/UML-Best-Practices/blob/master/Illustrations/Figure%2013%20Data%20quality%20evaluation%20method%20classification%20Parents%20up%20-%20wrong.png)

Instead, the subclasses should be aligned bellow their mother, like in the figure bellow:
![Parents up](https://github.com/ISO-TC211/UML-Best-Practices/blob/master/Illustrations/Figure%2013%20Data%20quality%20evaluation%20method%20classification.png)

The figure bellow illustrates an aggregation, with the "whole-side" on top. This is also a hierarchy since DQ_EvaluationMethod is a part of DQ_Element. 

![Whole side up](https://github.com/ISO-TC211/UML-Best-Practices/blob/master/Illustrations/Figure%207%20Data%20quality%20evaluation%20method.png) 



