# Welcome to the Engine wiki!
The engine uses Entity Component System. Each entity (gameobject) has list of components which control functionality of it.

## Getting Started
**Create new Entity**
```c++
Entity* object = new Entity();
```

**Delete the Entity**
```c++
object->Destroy();
```