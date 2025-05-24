# Cuis Launching Procedure
*By Hilaire Fernandes*

## Sequence of Actions
Right after starting a Cuis-Smalltalk system, once the image is load
in memory, it executes a sequence of actions, part of its launching
procedure.

To know what are these actions and in which order they are executed is
of first importance, particularly when developing an application with
its own launching procedure.

These actions are executed in the
``SmalltalkDictionary>>snapshot:andQuit:embedded:clearAllClassState:``
method. This method is pretty large for a Smalltalk method, so we
extract the important actions

1. start-up actions on each class implementing it. Example ``InputSensor class
   startUp``
1. interpret some of the command line oprions: -h -v -q -ud -udIsBase
1. open and install source and change files
1. read and apply user preferences
1. interpret the remaining of the command line options: -u -r -d -l -s
1. execute the App Launcher if any


Observe how some command line options are interpreted earlier. For example
the -ud to set the location of the user directory. This location is
used for logging, package defaut location, user preferences, file out,
user change files.

The start-up actions occur early in the launching procedure, therefore
it should not depend on the any command line options.

## Application Launching Procedure

An application built with Cuis prepares its image from the standard
Cuis Smalltalk image, mainly by installing the required packages,
customizing it, then optionally installing a launching procedure --
DrGeo is such an application.

An application launching procedure is installed with the
``AppLauncher`` class. It is the last action in the Cuis launcher
procedure. 

In DrGeo it is set during image preparation

```smalltalk
   Smalltalk at: #drgeoApp put: DrGeoSystem.
   AppLauncher appGlobalName: #drgeoApp appSelector: #launch.

```

then at the end of the standard launching procedure, the dedicated
action is executed

```smalltalk
DrGeoSystem launch
```
