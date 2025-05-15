# Command line options
The Open Smalltalk Virtual Machine has command line options interpreted at its own C level, Cuis has also its own command line options interpreted at the Cuis Smalltalk image level, therefore accessible to the Smalltalk developer.

This technical document describes these options.

## List of options

This shell statement executed in a Cuis-Smalltalk-Dev directory:
```
Cuis-Smalltalk-Dev$ ./CuisVM.app/Contents/Linux-x86_64/squeak ./CuisImage/Cuis7.3-7036.image -h
```
revealed the available options:
```
Command line options:
  -h Display this help message and quit
  -v Display the system information, containing the version and quit
  -q Just quit
  -e Do not ignore exceptions, but open a Debugger
  -u Install updates from CoreUpdates directory
  -r <feature> Require <feature>
  -d <code> Evaluate <code>
  -l <codeFile> Load e.g. file in <codeFile>
  -s <scriptFile> Evaluate code in <scriptFile>
  -ud <directory> Set User Directory to be <directory>
  -udIsBase Set User Directory to be Cuis Base directory
  -- end of options; stop processing options

Arguments for scripts, code files, packages (and <code>):
  are available in 'Smalltalk startUpScriptArguments'

Multiple options:
  any option can be passed multiple times
```

## Descriptions

### -h
Display this help message and quit

### -v
Display the system information, containing the version and quit

### -q
Just quit

### -e 
Do not ignore exceptions, but open a Debugger.

[See -d option](#-d) for more details

### -u

At start-up, the latest Cuis updates will be installed. When using this option, you should first update your `Cuis-Smalltalk-Dev` repository with `git pull`. An alternative is to execute `./pullAllRepos.sh` to additionally update the related Cuis repositories around.

### -r
Install a Cuis package, a file with the `.pck.st` extension.

```
squeak Cuis.image -r SVG
```

When the package is not found, Cuis quit with an error message in the console:
```
squeak cuis.image -r SVGMorph
Could not find code package file for [SVGMorph].
Installation failed.
```
Several packages can be installed, each one with its `-r` option:
```
squeak cuis.image -r Goodies -r Theme-Themes
```

### -d

Write Smalltalk code to be executed between double quote:

```
squeak cuis.image -d "Transcript logToStdout: true. 'Hello message to stdout' print"
2025-05-15T11:31:21.101 process:40 47139 Hello message to stdout
```

When the Smalltalk code fails at execution time, by default there is no notice from Cuis. In that circumstance add the `-e` option if a Debugger window is wished:
```
squeak cuis.image -e -d "1/0"
```

With this `-d` option it is possible to pass information from the host to Cuis. In [Dr. Geo](http://gnu.org/s/dr-geo), to know about the home directory of the user, this option is added to the Dr.Geo start-up script:
```
-d "Smalltalk at: #home put: '$HOME' asDirectoryEntry"
```
Then from Cuis, the information can be accessed:
```smalltalk
Smalltalk at: #home 
=> /home/hilaire
```

### -l

### -s

### -ud

### -udIsBase

### --