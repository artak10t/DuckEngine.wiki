The engine uses Entity Component System. Each entity (gameobject) has list of components which control functionality of it.

```mermaid
graph TD;
    A-->B;
    A-->C;
    B-->D;
    C-->D;
```

# Getting Started
First we need to create the entities (gameobjects). All entities are stored inside static vector gameObjects in Entity.h file.

**Create new Entity**
```c++
Entity* object = new Entity();
```

**Delete the Entity**
```c++
object->Destroy();
```