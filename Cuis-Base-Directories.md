Cuis comes with a collection of preset directories, with accessors in the ``DirectoryEntry`` class side. Some of these directories can be adjusted, from the Cuis system itself or from its start-up sequence in the shell with command options.

The two most important directories are ``cuisBaseDirectory`` and ``userBaseDirectory``. A lot of the others, but not all, depend on these two ones. For clarity, in the section titles below, the append ``Directory`` was removed.

## cuisBase
### coreUpdate
### package
### projectBase
### trueTypeFonts

## userBase

The **userBaseDirectory** path is set in the ``#userBaseDirectory`` method of the ``DirectoryEntry`` class. It defaults to the current directory in the OS shell that starts Cuis, but if it happens to be the same as **cuisBaseDirectory** (see above), then it is set as a sibling of it. It is designed so to be comfortable for Cuis developers by default; their changes and stuff are created close enough to the Cuis instance they are running, so they are easy to find. It is also  flexible enough for application builders.

The following paths in the remaining of this section are set as sub-paths to **userBaseDirectory**. Indeed, they contain contents created by the developer. These directories are development oriented with the exception of the logs directory which may also be used to report information about the execution status of a Cuis application.

### fileOuts
The location to save file-out of classes and methods. It defaults to ``userBaseDirectory / 'FileOuts'``. 

If a ``#userFileOutsDirectory`` preference is set, it is used as the alternate location for file-out: ``Preferences at: #userFileOutsDirectory put: '/home/toto/.config/cuis/FileOuts'``

### logs
It is the location of the Cuis-Smalltalk system logs and possibly the Transcript output. Its path is  ``userBaseDirectory / 'Logs'``. There is no preference for alternate location, as it is the case for the file-outs.

To ask the Transcript to log out on file too: ``Transcript logToFile: true``.

### newPackages
The default location to save a new package, created directly from the system. Its path is ``userBaseDirectory / 'NewPackages'``

New packages are created from the [Package Tool](https://drcuis.github.io/TheCuisBook/The-Package.html).

### savedChangeSets
The default location to save new change sets, created directly from the system. Its path is ``userBaseDirectory / 'ChangeSets'``

New change sets are created from the [Change Set Tool](https://drcuis.github.io/TheCuisBook/The-Change-Set.html).

### userChanges
The default location where are saved the code changes to the image by the user, when installing code from file, creating new classes or editing methods. Its path is ``userBaseDirectory / 'UserChanges'``

## roots

## smalltalkImage
### current

## vm

## working