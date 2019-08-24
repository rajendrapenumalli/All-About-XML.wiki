* Introduction to XML
  * Element in XML message
  * Elements contains :
    * text
    * attributes
    * other elements
    * or a mix of the above
* Writing XML files
* XML Parsers:
  * DOM Parser – Writing into an XML file and Parsing an XML file
  * SAX Parser
  * Groovy Xmlslurper
* XML Schema
* XSLT
* XPATH
 
#### Sample XML-1: 

```
<book>
    <name>Rajendra Prasad</name>
    <city>Bangalore</city>
    <pincode>560001</pincode>
</book>

```

#### Sample XML-2:

```
<bookstore>
  <book category="children">
    <title>Harry Potter</title>
    <author>J K. Rowling</author>
    <year>2005</year>
    <price>29.99</price>
  </book>
  <book category="web">
    <title>Learning XML</title>
    <author>Erik T. Ray</author>
    <year>2003</year>
    <price>39.95</price>
  </book>
</bookstore>  

```

References:
* http://tutorials.jenkov.com/java-xml/dom.html