[Home](https://github.com/ISO-TC211/UML-Best-Practices/wiki) [Modelling](https://github.com/ISO-TC211/UML-Best-Practices/wiki/Best-practices-for-modelling)
***
## Introduction
Generalizing into **superclasses** and splitting into **subclasses** is an important and valuable part of domain modelling. [Inheritance](https://github.com/ISO-TC211/UML-Best-Practices/wiki/Introduction-to-UML#associations) from superclasses to subclasses reduces duplication in the model and makes sure common concepts are treated in the same manner. 

An example of subclasses and superclasses is shown in the figure. _Vehicle_ is a superclass for the subclasses _Car_ and _Train_. 

![](https://github.com/ISO-TC211/UML-Best-Practices/raw/master/Illustrations/Example%20class%20diagram.png)

An other example, from ISO19157 - Data quality shows the [abstract](https://github.com/ISO-TC211/UML-Best-Practices/wiki/Introduction-to-UML#classes) superclass DQ_Result with subclasses for different result types:
![](https://github.com/ISO-TC211/UML-Best-Practices/raw/master/Illustrations/Figure%208%20Data%20quality%20result.png)

## Splitting into subclasses
> The main motivation for splitting a class into subclasses is if there are attributes, associations and/or operations that apply only to a minor selection of the class. 

For example, the attributes on each subclass under _DQ_Result_ apply only to a spesific kind for result. But there may also be situations where the motivation is only that the subclass is conceptual different from other subclasses, even without special attributes, associations and operations. The subclass _train_ is an example here. It has no special attributes or associations in the model, but it is something conceptual different from a _car_. But such subclasses must be used with care, they may as well make the model more complex.
>Subclasses are valuable for reducing duplication of attibutes, associations and operations, but must be used with care. Unnecessary subclasses makes the model more complex. Do not create subclasses without the motivations above.**

There may also be situations where the question if whether or not an existing class can be added as a subclass of another class. In such, cases, two simple rules shall be concerned: 
 
>* **100% rule**: All of the superclass's required attributes and associations must be applicable also for the subclass
* **Is a-rule**: In a natural language - test the sentence _subclass_ is a _superclass_ (train is a vehicle)

## Generalization into superclasses
>the main motivation for generalization into superclasses 

If several classes have 
.... often, a superclass will be [abstract](https://github.com/ISO-TC211/UML-Best-Practices/wiki/Introduction-to-UML#classes), while the subclasses are the ones that are implemented. 
