# Command line options
The Open Smalltalk Virtual Machine has command line options interpreted at its own C level, Cuis has also its own command line options interpreted at the Cuis Smalltalk image level, therefore accessible to the Smalltalk developer.

This technical document describes these options.

## List of options

This shell statement executed in a Cuis-Smalltalk-Dev directory:
```
./CuisVM.app/Contents/Linux-x86_64/squeak ./CuisImage/Cuis7.3-7036.image -h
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

### -v

### -q

### -e 

Do not ignore exceptions, but open a Debugger

### -u

### -r

### -d

### -l

### -s

### -ud

### -udIsBase

### --