Gathering of existing material ...

## Writing a XML file

https://wiki.squeak.org/squeak/6338

## Reading a XML file

https://wiki.squeak.org/squeak/6433

## FAO country names example

https://wiki.squeak.org/squeak/6342

````
(XMLDOMParser parseFileNamed: 'fao_country_names.xml')
  firstNode
  allElementsSelect: [ : each |
    each localName = 'geographical_region' ].
````

The file _fao_country_names.xml_ seems to be no longer available in XML, see https://data.apps.fao.org/catalog/dataset/country-names

Find another candiate.