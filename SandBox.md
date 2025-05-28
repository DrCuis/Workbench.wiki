
```mermaid
---
  config:
    class:
      hideEmptyMembersBox: true
---
classDiagram
class DrGFactory{
   pool
   last
   pushAsLastWhenInPool:()
   findInPool:()
   indexOf:()
}

class DrGMacroFactory
class DrGMathItemFactory 

DrGFactory <|-- DrGMathItemFactory
DrGFactory <|-- DrGMacroFactory

```