[Home](https://github.com/ISO-TC211/UML-Best-Practices/wiki) [Basic UML](https://github.com/ISO-TC211/UML-Best-Practices/wiki/Basic-UML) [Useful tools](https://github.com/ISO-TC211/UML-Best-Practices/wiki/Useful-tools-for-use-in-or-together-with-Enterprise-Architect/_edit)
***
Enterprise Architect offers the capability to edit, run, debug and manage scripts. Note: scripting is not available in the Professional and Desktop editions [[Sparx](http://www.sparxsystems.com/products/ea/compare-editions.html)].

# Architecture
In short, EA serves as a [ActiveX](http://www.yourdictionary.com/activex#computer) [scripting host](http://www.yourdictionary.com/scripting-host#computer) for 3 ActiveX scripting engines, each supporting a different language, more specifically
* a VBScript engine (installed by default on Windows)
* a JScript engine (installed by default on Windows)
* a JavaScript engine (in the EA installation?)

# Languages
VBScript is a subset of Visual Basic [[Wikipedia](https://en.wikipedia.org/wiki/VBScript)]. JScript/JavaScript and Java are completely unrelated to each other [[Wikipedia](https://en.wikipedia.org/wiki/JavaScript)], but the syntax and naming conventions are similar. So depending on one's background, one may prefer one or the other language.

# Examples of useful scripts
EA is shipped with examples, especially in JScript and VBScript, in the "Local Scripts" script group (Tools | Scripting > Scripts).

EA also contains some helpful scripting functions that can be used in other scripts, by using the !INC statement at the top of those scripts. To use these functions, the EAScriptLib MDG Technology must be enabled  (Settings | MDG Technologies).

The sections below contain scripts present on this website.

## [VBScript](https://github.com/ISO-TC211/UML-Best-Practices/tree/master/Scripts/VBScript)
* [Control if elements are present in any diagram in the selected package or any of its subpackages, and lists elements that are not present in any diagram](https://github.com/ISO-TC211/UML-Best-Practices/blob/master/Scripts/VBScript/Control%20elements%20in%20diagrams.vbs)
* [Control that attributes are really connectet to data types and code lists](https://github.com/ISO-TC211/UML-Best-Practices/blob/master/Scripts/VBScript/Controll%20data%20type%20connection.vbs)
* [Count first level subpackages in the selected package](https://github.com/ISO-TC211/UML-Best-Practices/blob/master/Scripts/VBScript/Count%20subpackages.vbs)
* [Export diagrams to image files](https://github.com/ISO-TC211/UML-Best-Practices/blob/master/Scripts/VBScript/Export%20diagrams%20as%20images.vbs)
* [Export mapping files based on tagged values](https://github.com/ISO-TC211/UML-Best-Practices/blob/master/Scripts/VBScript/Export%20mapping%20files.vbs)
* [List name and package for referenced data types](https://github.com/ISO-TC211/UML-Best-Practices/blob/master/Scripts/VBScript/List%20data%20type%20references.vbs)
* [List elements and attributes that have no definitions](https://github.com/ISO-TC211/UML-Best-Practices/blob/master/Scripts/VBScript/Missing%20definitions.vbs)
* [Sort elements in a package](https://github.com/ISO-TC211/UML-Best-Practices/blob/master/Scripts/VBScript/Sort%20elements.vbs)
* [Get all latest for a selected package and subpackages, and not all other packages in the project](https://github.com/ISO-TC211/UML-Best-Practices/blob/master/Scripts/VBScript/VC_GetAllLates.vbs)
* [Clean up version control - loop trough a selected package and subpackages, and resync status with VC Proovider](https://github.com/ISO-TC211/UML-Best-Practices/blob/master/Scripts/VBScript/VC_Resync%20status.vbs)

# More information
Books:
* [Scripting Enterprise Architect](https://leanpub.com/ScriptingEA)

Webinars:
* [Introduction to Scripting using Enterprise Architect](http://sparxsystems.com/resources/webinar/partners/scripting/scripting-introduction-bellekens.html)



