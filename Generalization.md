[Home](https://github.com/ISO-TC211/UML-Best-Practices/wiki) [Modelling](https://github.com/ISO-TC211/UML-Best-Practices/wiki/Best-practices-for-modelling)
***
## Introduction
Generalizing into superclasses and dividing into subclasses is an important and valuable part of domain modelling. The use of [inheritance](https://github.com/ISO-TC211/UML-Best-Practices/wiki/Introduction-to-UML#associations) between classes reduces duplication in the model and makes sure common concepts are treated in the same manner. 

An example of subclasses and superclasses is shown in the figure. _Vehicle_ is a superclass over the subclasses _Car_ and _Train_. 

![](https://github.com/ISO-TC211/UML-Best-Practices/raw/master/Illustrations/Example%20class%20diagram.png)

## Dividing into subclasses

Two good rules for testing if it is correct to divide into subclasses: 
100% rule: subclass conform to all of the superclass's required attributes and associations
Is a-rule: In natural language test the sentence _subclass_ is a _superclass_

## Generalization into superclasses

.... often, a superclass will be [abstract](https://github.com/ISO-TC211/UML-Best-Practices/wiki/Introduction-to-UML#classes), while the subclasses are the ones that are implemented. 

