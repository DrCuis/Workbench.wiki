## The question
https://lists.cuis.st/mailman/archives/cuis-dev/2025-April/010837.html

I am looking for hints/an explantation/howTo which explains how I can 
read a file dragged from the FileExplorer outside Cuis onto the Cuis 
desktop.

## The answer
An example class ```ReadDroppedFile```  which implements a method 
```readDocBookFromFileEntry: aFileEntry```
which is called when a file with a name ending with ```book.xml``` is dropped onto the desktop.

````
'From Cuis7.3 [latest update: #7102] on 9 May 2025 at 7:21:59 pm'!
!classDefinition: #ReadDroppedFile category: #MyFileDragAndDropExample!
Object subclass: #ReadDroppedFile
	instanceVariableNames: ''
	classVariableNames: ''
	poolDictionaries: ''
	category: 'MyFileDragAndDropExample'!

"-- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- "!

!classDefinition: 'ReadDroppedFile class' category: #MyFileDragAndDropExample!
ReadDroppedFile class
	instanceVariableNames: ''!

!ReadDroppedFile class methodsFor: 'as yet unclassified' stamp: 'hjh 5/9/2025 19:07:40'!
fileReaderServicesForFileEntry: aFileName suffix: aSuffix


(aFileName name endsWith: 'book.xml') ifTrue: [
	
		^ { self serviceReadDocBookFile } ].

	^#()! !

!ReadDroppedFile class methodsFor: 'as yet unclassified' stamp: 'hjh 5/9/2025 19:20:23'!
readDocBookFromFileEntry: aFileEntry

Transcript show: aFileEntry name; cr! !

!ReadDroppedFile class methodsFor: 'as yet unclassified' stamp: 'hjh 5/9/2025 19:19:15'!
serviceReadDocBookFile


^ (SimpleServiceEntry
		provider: self 
		label: 'import as DocBook file'
		selector: #readDocBookFromFileEntry:
		description: 'import image as DocBook'
		buttonLabel: 'import DocBook'
		icon: #imageIcon
		) argumentGetter: [ :fileList | fileList selectedFileEntry ]! !

````



## Steps for developing an answer

DrGeo 19.06 version at https://launchpad.net/drgeo/trunk/19.09
has an implementation of this.
https://lists.cuis.st/mailman/archives/cuis-dev/2025-April/010839.html
(not checked out yet)

The implementation is probably similar to the implementation in Squeak. In Squeak there is a class called SimpleServiceEntry
### SimpleServiceEntry

Squeak wiki: [SimpleServiceEntry](https://wiki.squeak.org/squeak/2380)

Cuis has a class with the same name, e.g. ChangeList>>serviceContents refers to this class.

ChangeList

````

serviceContents
     "Answer a service for opening a changelist browser on a file"

     ^ (SimpleServiceEntry
         provider: self
         label: 'open code changes'
         selector: #browseContents:
         description: 'open a code file contents tool on this file'
         buttonLabel: 'all changes'
         icon: #changesIcon)
             sortOrder: 20

````

In Cuis the class SimpleServiceEntry has 29 users.
For example the ImageReadWriter class has #serviceReadImage.

````
serviceReadImage
	"Answer the service of importing an image"

	^ (SimpleServiceEntry
		provider: self 
		label: 'import as ImageMorph'
		selector: #imageMorphFromFileEntry:
		description: 'import image as ImageMorph'
		buttonLabel: 'import image'
		icon: #imageIcon
		) argumentGetter: [ :fileList | fileList selectedFileEntry ]
````

This is called by
````
fileReaderServicesForFileEntry: filename suffix: suffix
	"FileList buttons that read a TrueType font on contents."

	( self allTypicalFileExtensions includes: suffix) ifTrue: [
		^ { self serviceReadImage } ].

	^#()
````



### [List of classes which provide file reader services](https://wiki.squeak.org/squeak/1005) (in Squeak)

````
(Smalltalk allClasses select: [:aClass| 
		(aClass class includesSelector: #fileReaderServicesForFile:suffix:)])  sorted: [:a :b | a name < b name] 
````

The Squeak method #fileReaderServicesForFile:suffix: is called
#fileReaderServicesForFileEntry:suffix:
in Cuis

So search in Cuis for implementors of #fileReaderServicesForFileEntry:suffix: with the following code
````
(Smalltalk allClasses select: [:aClass| 
		(aClass class includesSelector: #fileReaderServicesForFileEntry:suffix:)])  sorted: [:a :b | a name < b name] 
````

gives
````
{ChangeList . ChangeSet . CodeFileBrowser . CodePackageFile . GZipReadStream . GZipWriteStream . ImageReadWriter . TrueTypeFontFamily . ZipArchive} .
````


Let's take ImageReadWriter as an example to see how the file reading is implemented.

The list of classes which provide file reading services if built dynamically
````
FileList>>itemsForFileEntry: aFileEntry
````

Thus if I implement an example class
````
Object subclass: #ReadDroppedFile
	instanceVariableNames: ''
	classVariableNames: ''
	poolDictionaries: ''
	category: 'MyFileDragAndDropExample'
````
with 

### Three class methods

````
		 
fileReaderServicesForFileEntry: aFileName suffix: aSuffix

(aFileName name endsWith: 'book.xml') ifTrue: [
	
		^ { self serviceReadDocBookFile } ].

````

````
serviceReadDocBookFile 

^ (SimpleServiceEntry
		provider: self 
		label: 'import as DocBook file'
		selector: #readDocBookFromFileEntry:
		description: 'import image as DocBook'
		buttonLabel: 'import DocBook'
		icon: #imageIcon
		) argumentGetter: [ :fileList | fileList selectedFileEntry ]


````

````
readDocBookFromFileEntry: aFileEntry
self halt. 
"Implement the Docbook file reading call here: 
i.e. a call to Erudite
https://github.com/Cuis-Smalltalk/Erudite
to open it.
"
````
These three methods on the class side are sufficient to get a file reading service implemented which is activated when a file is dropped unto the desktop.

--Hannes Hirzel