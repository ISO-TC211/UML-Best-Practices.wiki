[Home](https://github.com/ISO-TC211/UML-Best-Practices/wiki) [Modelling](https://github.com/ISO-TC211/UML-Best-Practices/wiki/Best-practices-for-modelling)
***

> As UML models are revised, there will be created new packages for each different version, and thereby there will also excist multiple versions of the same class in the complete model registry. 

For example, the class CI_Citation is defined three places in the ISO/TC211 registry of conceptual models:
* ISO 19115:2003 Metadata
* ISO 19115:2006 Metadata (Corrigendum)
* ISO 19115-1:2014 Metadata - Fundamentals  

This class is being used by several other standards, and since the name is reused in different version packages it is challenging to determine which version of a class is being referenced. The namespace will be helpfull if [illustrated in diagrams](https://github.com/ISO-TC211/UML-Best-Practices/wiki/Illustrate-classes-from-other-standards#show-complete-namespace), but the namespace will not show in searches, as illustrated bellow.

![Model search for CI_Citation](https://github.com/ISO-TC211/UML-Best-Practices/blob/master/Illustrations/Search_CI_Citation.png)

It is not possible to see from this search which class is from different versions of ISO19115. The dates (in particular "Modified") may give an idea, but they can not be depended upon, as they are set and updated automatically by enterprise Architect. 

## Status, Phase and Version
Enterprise Architect has some usefull metadata on elements and packages: Status, Phase and Version. These parameters are usefull for identifying versions, and may be set for all packages and elements in one operation: [Project Browser | Right-click on Package | Advanced | Update Package Status](http://sparxsystems.com/enterprise_architect_user_guide/12.1/project_management/updatepkgstatus.html)

**...example CI_Citation with status, phase and version**

**...rules for setting status, phase and version**

### Status:
Approved
Proposed

### Phase:
* WD
* CD
* DIS
* FDIS
* IS

* DTS
* TS

### Version:
Year published









