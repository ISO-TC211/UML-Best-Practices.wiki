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
Each model module that will be implemented as a separate XML namespace must be in a separate UML package with the stereotype <<Application Schema>>.  The application schema package must have tags as shown in Table 1 and Figure 1.