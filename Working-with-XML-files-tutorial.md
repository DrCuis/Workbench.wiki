It seems that working with XML files is the same in Cuis, Squeak and Pharo.

*https://wiki.squeak.org/squeak/505*

XMLDOMParser
*https://wiki.squeak.org/squeak/6342*


Hernan Morales Durand: blog
*https://80738163270632.blogspot.com/2015/02/pharo-smalltalk-scripts-part-1.html*

Pharo
*https://github.com/SquareBracketAssociates/Booklet-XML*

````
(XMLDOMParser parseFileNamed: 'fao_country_names.xml') 
  firstNode 
  allElementsSelect: [ : each | 
    each localName = 'geographical_region' ].
````


## Reading an XML file

*https://wiki.squeak.org/squeak/6433*
## Writing an XML file

*https://wiki.squeak.org/squeak/6338*

SVG construction example 2 - rect (rectangle) and text (XMLElement)
*https://wiki.squeak.org/squeak/6438*
