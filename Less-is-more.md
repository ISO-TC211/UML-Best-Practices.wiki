[Back to diagram design](https://github.com/ISO-TC211/UML-Best-Practices/wiki/Best-practices-for-diagram-design)

***

This page is inspired by rule one in Geert Bellkeens' blog post [5 rules for better UML diagrams](http://bellekens.com/2012/02/21/uml-best-practice-5-rules-for-better-uml-diagrams/)

* Instead of creating large and overwhelming diagrams for a complex model, split models into several smaller diagrams. 
* Each UML diagram should focus on a few elements, and have a defined perspective. 
* Hide attributes, associations and constraints that are not relevant for the perspective of the diagram

In the diagram below, from ISO19157, the purpose is to illustrate the data quality unit, which consists of DQ_DataQualiy and one or more DQ_Element. The attributes of DQ_Element are not relevant for this perspective, and have been hidden. Also, other related elements of DQ_Element are not relevant, and are not included in the diagram.

![Data quality unit](https://github.com/ISO-TC211/UML-Best-Practices/blob/master/Illustrations/Figure%203%20Data%20quality%20unit.png)

You may have some overview diagrams with many elements. These diagrams should only show the elements and associations, not attributes. You may also want to hide role names for associations.

### Hide or view attributes:
* To hide or view attributes, operations, constraints or notes for one element: Select _Element - Feature and Compartment Visibility_ (Or press _Ctrl-Shift-Y_).
* To hide or view attributes, operations, constraints or notes for all elements in a diagram: Select _Diagram_ (or press _F5_) _- Properties - Element_.

### Hide or view role names:
* To hide a role name (label): Right click on the label and select _Hide label_
* To hide all labels for an association: Right click on the association and select _Visibility - Hide all labels_
* To hide or view several labels: Right click on the association and select _Visibility - Set label visibility_

### Hide or view associations:
* To hide an association: Right click on the association and select _Visibility - Hide connector_
* To hide or view several associations: Select _Diagram - Visible relations_ (or click _Ctrl+Shift+I_)
* To hide or view all associations in a diagram: Select _Diagram (or press F5) - Properties - Connectors_, and check or uncheck _Show relationships_.