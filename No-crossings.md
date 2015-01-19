[Back to diagram design](https://github.com/ISO-TC211/UML-Best-Practices/wiki/Best-practices-for-diagram-design)

***

This page is inspired by rule two in Geert Bellkeens' blog post [5 rules for better UML diagrams](http://bellekens.com/2012/02/21/uml-best-practice-5-rules-for-better-uml-diagrams/).

Diagrams with crossing lines are difficult to read. Therefore, no lines in a diagram should cross each other. If this is not possible, try splitting the diagram into several smaller diagrams, and also evaluate if all relationships are correct and have to be viewed in the current diagram. Remember that [each diagram shall focus on a few elements, and have a defined perspective](https://github.com/ISO-TC211/UML-Best-Practices/wiki/Less-is-more).

In the first figure bellow, there are several mistakes: crossing lines, and the unnecessary element DQ_Element. The purpose of the figure is to show evaluation methods, and the relation to DQ_Element is not relevant for this purpose. By removing DQ_Element and moving DQ_AggregationDerivation up, we get a tidy and more readable diagram

Wrong:
![Crossing lines](https://github.com/ISO-TC211/UML-Best-Practices/blob/master/Illustrations/Figure%2013%20Data%20quality%20evaluation%20method%20classification%20-%20crossing%20lines.png)

***

Correct:
![No crossings](https://github.com/ISO-TC211/UML-Best-Practices/blob/master/Illustrations/Figure%2013%20Data%20quality%20evaluation%20method%20classification.png)
