
```mermaid
classDiagram
class AppCommandStack~ReadWriteStream~
class AppCommandManager {
   stack
   presenter
   undo()
   redo()}

AppCommandStack --> "0..n" AppCommand
AppCommandManager --> "1" AppCommandStack

```