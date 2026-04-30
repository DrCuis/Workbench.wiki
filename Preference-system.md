## Introduction
Cuis-Smalltalk has its preferences system designed in two classes `PreferenceSet` and `Preference`. Then there is this `Preferences` global variable for the preferences of the Cuis-Smalltalk system itself.
```smalltalk
Preferences 
=> a PreferenceSet .
Smalltalk at: #Preferences 
=> a PreferenceSet .
```

Each preference is a `Preference` instance, member of a ``PreferenceSet`` instance collected in a dictionary. Here a few preferences of the own Cuis-Smalltalk system preferences:
```smalltalk
Preferences allPreferences
=>  a Dictionary(
   #checkForSlips->Preference (#checkForSlips = Boolean::true)
   #soundQuickStart->Preference (#soundQuickStart = Boolean::false)
   #defaultAuthorName->Preference (#defaultAuthorName = BlockClosure::[closure] in PreferenceSet class>>installMiscPreferences)
   #messageCategoryAnnotations->Preference (#messageCategoryAnnotations = Array::#(#messagesCount #messageSendsCount))
   #pointer->Preference (#pointer = #(#touch #mouse)::#mouse)
   #defaultFontSize->Preference (#defaultFontSize = SmallInteger::11)
   #defaultLineSpacingFactor->Preference (#defaultLineSpacingFactor = SmallFloat64::1.15)
```

There are various types of preference as Boolean, BlockClosure, numbers, Array (the preference can hold several values, example #messageCategoryAnnotations) and a value taken from a list (#pointer preference).

## Playing with the Preferences

## Application Preferences