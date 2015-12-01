[Back to diagram design](https://github.com/ISO-TC211/UML-Best-Practices/wiki/Best-practices-for-diagram-design)

***
Most standards include some classes, codelists etc from other standards. For better understanding, it should be illustrated in the diagrams where such elements come from. On this page, two possible approaches to do this is presented.

## Boundary

A simple and informative way of illustrating external elements is adding a boundary around the element in the diagram, and then add a text with the name and version of the standard (the year it was published). This will give an easy and inutitive presentation.

The figure bellow shows how this was done in ISO19157:2013 - Geographic information — Data quality:

![Figure 6 from ISO19157:2013](https://github.com/ISO-TC211/UML-Best-Practices/blob/master/Illustrations/Figure%206%20Data%20quality%20measure%20reference.png)

In Enterprise Architect, the boundary functionality can be found in the toolbox, under the group _Common_.

A downside is that the text will not be automatically changed if the name of the external standard changes. 

## Show complete namespace

Another and more flexible solution is to show the complete namespace for external classes, like in the figure bellow. This is will also show which package the element belongs to, not just the standard. But the text may be long and confusing, with the complete package structure. 

![Namespace example](https://github.com/ISO-TC211/UML-Best-Practices/blob/master/Illustrations/Figure%206%20Data%20quality%20measure%20reference%20with%20namespace.png)

To show full namespaces: Select _Diagram_ and _Diagram properties_. From the tab _Diagram_, select _Show Namespace_ and _Fully Qualified Namespace_.

Each one of these solutions may be applicable, but not in combination.