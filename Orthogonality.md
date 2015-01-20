[Back to diagram design](https://github.com/ISO-TC211/UML-Best-Practices/wiki/Best-practices-for-diagram-design)

***

This page is inspired by rule three in Geert Bellkeens' blog post [5 rules for better UML diagrams](http://bellekens.com/2012/02/21/uml-best-practice-5-rules-for-better-uml-diagrams/).

A tidy diagram is easier to understand then a messy one. Aligning the elements horizontally and vertically, and using right angled connector lines is a simple step to improve readability. 

In the first figure bellow, the elements have been automaticaly arranged, with direct connector lines. In the next one, the elements are arranged horisontally and vertically, evenly spaced and with [harmonized sizes](https://github.com/ISO-TC211/UML-Best-Practices/wiki/Harmonize-sizes), and the connector lines are orthogonal. The last diagram is much more tidy and easier to understand.

Messy:
![Orthogonality - messy](https://github.com/ISO-TC211/UML-Best-Practices/blob/master/Illustrations/Figure%208%20Data%20quality%20result%20messy.png)

***
Tidy:
![Orthogonality - tidy](https://github.com/ISO-TC211/UML-Best-Practices/blob/master/Illustrations/Figure%208%20Data%20quality%20result.png)

Tools for alligning elements and setting heigth and with is accessible by selecting one or more elements and right-click. Line styles are set by selectinging a line, right-click and select _Line Style_. The line style in the example above is _Tree style - Vertical_. This style can be used because all three result classes have the same relationship to DQ_Result: Generalization (subclasses). If one of them had an aggregate relationship, this one would have to be shown with a separate line. 