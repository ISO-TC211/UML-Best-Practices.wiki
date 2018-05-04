
In order to utilize ISO TC211 UML models in practical applications, they must be implemented in a representation that can be serialized and transmitted between information processing agents.  Most current implementations are using XML as the serialization scheme, with XML schema documents used to define the structure of interchange documents. In order to automatically produce schema implementing the conceptual models, a software process is needed to generate XML schema from the UML models. The process described here was used for several recent standards.

## Software Requirements
This section provides a high level overview; for details see the [Harmonized Model Management Group wiki](https://github.com/ISO-TC211/HMMG/wiki).

[Enterprise Architect](http://www.sparxsystems.com.au/) (EA):  A commercial software package used to create, update and manage the ISO TC211 Harmonized UML Model. Descriptions here are based on version 12.1.1230; as of 2017-07 the current version of Enterprise Architect is 13.5, but procedures here have not been tested with new versions.

[ISO TC211 Harmonized Model](https://inspire-twg.jrc.it/svn/iso/isotc211/):  The ISO TC211 Harmonized Model is stored in a web-accessible directory that contains files containing all UML models under the stewardship of TC211. Models are exported from Enterprise Architect using the XMI XML interchange format for UML models, and these XMI files are maintained under version control (see Subversion below) in the online directory. UML modeling software packages other than Enterprise Architect should be able to use these XMI files, but in practice, the format is not standardized enough to reliably translate all aspects of a model (notes, tags, color coding etc.).  The XMI documents in the TC 211 harmonized model repository use the following namespaces: xmi.version="1.1" xmlns:UML="omg.org/UML1.3", with Enterprise Architect exporter version 2.5, and windows-1252 character encoding.  

[Subversion](https://subversion.apache.org/): The TC211 Harmonized Model repository is managed using Subversion software, and open source package from the Apache Software Foundation. In order to check out model components and check in changes, you must have a subversion client on your machine that is connected to the model repository.

[ShapeChange](http://shapechange.net/): An open source software package from Interactive Instruments GmbH software that implements the UML to XML transformation to generate XML schema for model implementation.

[Solid Ground](https://confluence.csiro.au/display/solidground/Solid+Ground+Toolset): A software extensions for EA originated by CSIRO that is very useful for testing UML models before running ShapeChange. The software is no longer maintained by CSIRO. A copy of the installer for Windows (Solid_Ground_Setup.msi) is in the  [XML Maintenance Group](https://github.com/ISO-TC211/XML/tree/master/MaintenanceTools) repository.  Some documentation is available in a file in that repository.

## Model Setup
In order to generate XML schema for TC211, a specific [UML profile](http://shapechange.net/app-schemas/uml-profile/) must be followed in constructing the UML model. The online ShapeChange documentation is recommended if you have any questions. A few key stereotypes and tags are described here.
<table cellspacing="0" cellpadding="0">
 <tr>
  <td valign="top"><p>Stereotype</p></td>
  <td valign="top"><p>Scope</p></td>
  <td valign="top"><p>interpretation</p></td>
 </tr>
 <tr>
  <td valign="top"><p>Application Schema</p></td>
  <td valign="top"><p>UML package</p></td>
  <td valign="top"><p>Classes contained in the package will be implemented in a single XML namespace.</p></td>
 </tr>
 <tr>
  <td valign="top"><p>Abstract</p></td>
  <td valign="top"><p>Class</p></td>
  <td valign="top">
  <p>The UML class will be implemented as an abstract element in XML. The class must be the target of one or more concrete classes in the UML model.</p></td>
 </tr>
 <tr>
  <td valign="top"><p>Union</p></td>
  <td valign="top"><p>Class</p></td>
  <td valign="top">
  <p>Stereotype indicates that one, and only one, of the attributes
  in the UML class are allowed in each instance of the class, implemented as an
  xsd:choice in the XML schema.</p></td>
 </tr>
 <tr>
  <td valign="top">
  <p>CodeList</p></td>
  <td valign="top">
  <p >Class</p></td>
  <td valign="top">
  <p >Stereotype indicates that the UML class is implemented as
  a codelist as defined in the gco namespace, and the attributes in the class provide
  the allowed values.</p>
  </td>
 </tr>
</table>  
Each model module that will be implemented as a separate XML namespace must be in a separate UML package with the stereotype \<\<Application Schema>>.  The application schema package must have tags as shown in Table 1 and Figure 1.

|Tag|Example Value|Notes|
|:-- |:--| :--|
|targetNamespace|http://standards.iso.org/iso/19115/-3/cit/2.0|The namespace URI that will be declared in the XML schema|
|version|1.0||
|xmlns|cit|Three letter abbreviation, unique within scope of TC211, that will be used to prefix element names in the xml schema|
|xsdDocument|ISO19115-3/cit/1.0/cit.xsd|Path fragment and file name for generated XML schema. This file path will be appended on the location where the schema generation process is executed. See discussion below.|
|xsdEncodingRule|iso19139_2007|Identifier for the UML to XML transformation rule set. Currently this should always have the value iso19139_2007.|

![Figure 1. Enterprise Architect dialog for assigning tag values.](https://github.com/ISO-TC211/UML-Best-Practices/blob/master/Illustrations/ImplementationFigures/Figure1.png)  
_Figure 1. Enterprise Architect dialog for assigning tag values._

The application schema package must contain one or more child packages, each of which will be implemented in a separate xml schema file. These may have the stereotype \<\<Leaf>> assigned for clarity, but this is not a requirement.

One XML schema file, the name of which is specified by the xsdDocument tag on that package (cit.xsd in Figure 1), will be created at the application schema level. This schema will \<xsd:include> the schema files generated from sub packages within the application schema package.  If you want to have separate schema files (recommended), the packages within the application schema package require an xsdDocument and xsdEncodingRule tags. Note that the xsdDocument path should match the document path for the root xsd so the \<xsd:include> paths are simple (see Post Processing section below).  

### Tags for attributes in UML classes
Each attribute and navigable association end from a UML class should have a sequenceNumber tag, and the sequence numbers must be unique in the scope of an individual UML class. The sequence numbers are not mandatory--ShapeChange will generate XML schema without them. If they are not present, XML elements for properties inside a class will follow the order they appear in the class, but, if the class has associations to other classes, the sequence of those elements in the generated XML schema is unpredictable.  It's OK to leave gaps between sequence numbers, which can be handy for classes with many attributes and relationships if the sequence order is changed or new attributes added at a later time.  

### Linkage between packages
Classes from other TC211 application schema in the EA model must be included by linking to that class using the EA interface. Typing in the name of the class does not create the necessary internal linkages. These linkages allow EA to generate dependency diagrams and to import the necessary namespaces into the xml schema when they are generated by the UML to XML processor.

## Organization of schema files
The output schema are loaded into a directory structure for various ISO schemas (Figure 2), and the paths for importing schema from other models or including schema implementing various parts of  single model are based on this directory structure. There is a folder for each TC211 standard (e.g. ISO19115, ISO19110…) within the top-level folder. These folders contains subfolders for each xml namespace defined in the model, using the namespace abbreviations as folder names. The next level of subfolders are named using version numbers for implementations of that namespace, and the actual schema files are within the folders with the version number for those schema. 

![Figure 2. Folder naming for the ISO TC211 XML schema directories.](https://github.com/ISO-TC211/UML-Best-Practices/blob/master/Illustrations/ImplementationFigures/Figure2.png)  
_Figure 2. Folder naming for the ISO TC211 XML schema directories._

Schema are loaded into this structure by specifying ‘xsdLocation’ tagged values that provide paths (see Figure 1) to the location where the generated schema will be saved. The path locations are relative to the root directory where ShapeChange is executed.

## Workflow
The UML models in the main TC211 harmonized model [repository](https://inspire-twg.jrc.ec.europa.eu/svn/iso/isotc211/) have not been edited and configured to work directly with ShapeChange.  The 'implementation-XML' subdirectory in this repository should be accessed as a separate repository. It contains copies of the UML models from the main harmonized model that have been edited to enable xml schema generation. These copies were generated by exporting XMI from the main repository and importing into the implementation repository with new identifiers assigned to the model elements. Thus, cross model linkages can be established in the implementation model independent of the main harmonized model.  

Here’s the process. For more detailed information see the HMMG wiki pages on Connecting to the Harmonized Model Repository.

1. Check out the [Implementation-xml subversion directory](https://inspire-twg.jrc.ec.europa.eu/svn/iso/isotc211/implementation-XML/) \[accessed 2018-03-10, rev 3333] (this will require a username and password) to your local environment.
2. Set up an [EA version control configuration](https://www.sparxsystems.com/enterprise_architect_user_guide/12.1/the_model_repository/versioncontrol.html) named 'implementation-XML' linked to this directory. 
3. Get packages in EA ('package control/get package' on context menu for root of the EA project table of contents), and select the 'implementation-XML' version control configuration, and then the 'implementation-XML' package. This should load the directory structure for the workspace in the EA project. 
4. On the context menu for the model root, select 'Package Control/Get All Latest', and the models will load. You're ready to go.

To check, right click on root of package in Enterprise Architect, select 'Package Control → File properties' and you should see something like this:

![Figure 3. File properties from Enterprise Architect.](https://github.com/ISO-TC211/UML-Best-Practices/blob/master/Illustrations/ImplementationFigures/Figure3.png)  
_Figure 3. File properties from Enterprise Architect._

![Figure 4. Stacked context menus to access SolidGround functions.](https://github.com/ISO-TC211/UML-Best-Practices/blob/master/Illustrations/ImplementationFigures/Figure4.png)  
_Figure 4. Stacked context menus to access SolidGround functions._

![Figure 5. Caption.](https://github.com/ISO-TC211/UML-Best-Practices/blob/master/Illustrations/ImplementationFigures/Figure5.png)  
_Figure 5. Caption._

![Figure 6. Caption.](https://github.com/ISO-TC211/UML-Best-Practices/blob/master/Illustrations/ImplementationFigures/Figure6.png)  
_Figure 6. Caption._

![Figure 7. Caption.](https://github.com/ISO-TC211/UML-Best-Practices/blob/master/Illustrations/ImplementationFigures/Figure7.png)  
_Figure 7. Caption._


