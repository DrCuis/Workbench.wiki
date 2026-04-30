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
To interrogate a preferences, you need to know its symbols, Inspect [Ctrl]-i `Preferences allPreferences` to have the full list of the Cuis-Smalltalk system preferences. This is what does the World menu entry 'Preferences>All preferences...'

To read the value a preferences:
```smalltalk
Preferences at: #soundQuickStart
=> false
Preferences at: #defaultAuthorName
=> Hilaire Fernandes
Preferences at: #messageCategoryAnnotations 
=> #(#messagesCount #messageSendsCount)
Preferences at: #pointer 
=> #mouse
```
You can also request a ``Preference`` instance:
```smalltalk
Preferences instanceAt: #pointer
=> Preference (#pointer = #(#touch #mouse)::#mouse) .
```
Refer to the ``Preference`` class to discover what you can do with such instance:
``smalltalk
(Preferences instanceAt: #pointer) value
=> #mouse
(Preferences instanceAt: #pointer) type
=> #(#touch #mouse)
(Preferences instanceAt: #pointer) category
=> #system
``
Preferences are grouped in categories, but honestly, it is not very important:
```smalltalk
Preferences categories 
=> #(#font #gui #programming #system)
```
To change the value of a preference, you can do it from its instance:
```smalltalk
(Preferences instanceAt: #pointer) value: #touch
(Preferences instanceAt: #pointer) value
=> #touch
```
Beware that the Preference system only loosely enforce type. The following will not raise an error:
```smalltalk
(Preferences instanceAt: #pointer) value: #trackpad
```
#trackpad was not an option among the type #(#touch #mouse).

A preference may be changed directly from the its ``PreferenceSet``:
```smalltalk
Preferences name: #pointer category: #system value: #mouse
```

## Application Preferences