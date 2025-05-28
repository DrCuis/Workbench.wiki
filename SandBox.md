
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

class DrGMacroFactory{
   degrees
   degrees:()
   rotateBy:()
}
class DrGMathItemFactory 

DrGFactory <|-- DrGMathItemFactory
DrGFactory <|-- DrGMacroFactory

```