[Home](https://github.com/ISO-TC211/UML-Best-Practices/wiki) [Modelling](https://github.com/ISO-TC211/UML-Best-Practices/wiki/Best-practices-for-modelling)
***
## Introduction
Generalization into **superclasses** and specialization into **subclasses** is an important and valuable part of domain modelling. [Inheritance](https://github.com/ISO-TC211/UML-Best-Practices/wiki/Introduction-to-UML#associations) from superclasses to subclasses reduces duplication in the model and makes sure common concepts are treated in the same manner. 

An example of subclasses and superclasses is shown in the figure. _Vehicle_ is a superclass for the subclasses _Car_ and _Train_. 

![](https://github.com/ISO-TC211/UML-Best-Practices/raw/master/Illustrations/Example%20class%20diagram.png)

An other example, from ISO19157 - Data quality shows the [abstract](https://github.com/ISO-TC211/UML-Best-Practices/wiki/Introduction-to-UML#classes) superclass DQ_Result with subclasses for different result types:
![](https://github.com/ISO-TC211/UML-Best-Practices/raw/master/Illustrations/Figure%208%20Data%20quality%20result.png)

## Specialization into subclasses
> The main motivation for specializing a class into subclasses is if there are attributes, associations and/or operations that apply only to a identifiable selection of the class. 

For example, the attributes on each subclass under _DQ_Result_ apply only to a specific kind for result. But there may also be situations where the motivation is just that the subclass is conceptually different from other subclasses, even without special attributes, associations or operations. The subclass _train_ is an example here. It has no special attributes or associations in the model, but it is something conceptually different from a _car_. Such subclasses must be used with care, they may as well make the model more complex.
>Subclasses are valuable for reducing duplication of attributes, associations and operations, but must be used with care. Unnecessary subclasses makes the model more complex. Do not create subclasses without the motivations above.

## Generalization into superclasses
>The main motivation for generalization into superclasses is when several classes are variations of the same concept, with the same attributes, association and/or operations. 

For example, in the figures above: Both _Car_ and _Train_ is a kind of vehicle, and may have a number of passengers. And all the subclasses under _DQ_Result_ are kinds of results, with possible dates and scopes. By using the superclasses _Vehicle_ and _DQ_Result_, the amount of duplication is reduced, and we make sure the same concept is used for all subclasses.

When the question comes up if whether or not classes can be generalized into a superclass, two simple rules shall be concerned: 
 
>* **100% rule**: All of the superclass's required attributes and associations must be applicable also for the subclass
* **Is a-rule**: In a natural language - test the sentence _subclass_ is a _superclass_ (train is a vehicle)

In many cases, a superclass will be [abstract](https://github.com/ISO-TC211/UML-Best-Practices/wiki/Introduction-to-UML#classes), while the subclasses are the ones that are implemented. 
