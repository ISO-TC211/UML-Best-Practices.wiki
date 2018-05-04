
In order to utilize ISO TC211 UML models in practical applications, they must be implemented in a representation that can be serialized and transmitted between information processing agents.  Most current implementations are using XML as the serialization scheme, with XML schema documents used to define the structure of interchange documents. In order to automatically produce schema implementing the conceptual models, a software process is needed to generate XML schema from the UML models. The process described here was used for several recent standards.

## Software Requirements

## Model Setup
In order to generate XML schema for TC211, a [specific UML profile](http://shapechange.net/app-schemas/uml-profile/) must be followed in constructing the UML model. The online ShapeChange documentation is recommended if you have any questions. A few key stereotypes and tags are described here.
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

The application schema package must contain one or more child packages, each of which will be implemented in a separate xml schema file. These may have the stereotype \<\<Leaf>> assigned for clarity, but this is not a requirement. One XML schema file will be created at the application schema level, the name of which is specified by the xsdDocument tag on that package (cit.xsd in Figure 1). This schema will \<xsd:include> the schema files generated from sub packages within the application schema package.  If you want to have separate schema files (recommended), the packages within the application schema package require an xsdDocument and xsdEncodingRule tags. Note that the xsdDocument path should match the document path for the root xsd so the \<xsd:include> paths are simple (see Post Processing section below).  
