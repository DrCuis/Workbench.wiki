
```mermaid
---
  config:
    class:
      hideEmptyMembersBox: true
---
classDiagram
class AppCommandStack~ReadWriteStream~
class AppCommandManager {
   stack
   presenter
   undo()
   redo()
   rotateLeft()
   rotateRight()
   flipHorizontally()
   flipVertically()
   zoomIn()
   zoomOut()
}

AppCommandStack --> "0..n" AppCommand
AppCommandManager --> "1" AppCommandStack

```