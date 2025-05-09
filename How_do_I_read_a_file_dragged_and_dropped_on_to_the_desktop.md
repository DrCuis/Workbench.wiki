

DrGeo 19.06 version at https://launchpad.net/drgeo/trunk/19.09
has an implementation of this.
https://lists.cuis.st/mailman/archives/cuis-dev/2025-April/010839.html

The implementation is probably similar to the implementation in Squeak:
- [SimpleServiceEntry](https://wiki.squeak.org/squeak/2380)
- [List of classes which provide file reader services](https://wiki.squeak.org/squeak/1005)

````
(Smalltalk allClasses select: [:aClass| 
		(aClass class includesSelector: #fileReaderServicesForFile:suffix:)])  sorted: [:a :b | a name < b name] 
````