from: 
https://wiki.squeak.org/squeak/1145

About creating a subclass of ColoredBoxMorph and overriding the method #drawOn:

````smalltalk
!classDefinition: #CrossMorph category: 'MorphSubclassDemo'!
ColoredBoxMorph subclass: #CrossMorph
	instanceVariableNames: ''
	classVariableNames: ''
	poolDictionaries: ''
	category: 'MorphSubclassDemo'!

!CrossMorph methodsFor: 'as yet unclassified' stamp: 'hjh 5/13/2025 20:30:00'!
drawOn: aCanvas
 
     | crossHeight crossWidth horizontalBar verticalBar | 
 
    crossHeight := self morphHeight / 3.0 . 
    crossWidth := self morphWidth / 3.0 . 

    horizontalBar := self localBounds insetBy: 0 @ crossHeight. 
    verticalBar := self localBounds insetBy: crossWidth @ 0. 

    aCanvas fillRectangle: horizontalBar color: self color. 
    aCanvas fillRectangle: verticalBar color: self color! !

````

