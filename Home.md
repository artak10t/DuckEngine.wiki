The engine uses Entity Component System. Each entity (gameobject) has list of components which control functionality of it.

# Getting Started

## Entity
First we need to create the entities (gameobjects). All entities are stored inside static vector gameObjects in Entity.h file.

**Create new Entity**
```c++
Entity* object = new Entity();
```

**Add Component to the Entity**
```c++
object->AddComponent<SpriteRenderer>().sprite = "sprite.png";
```

**Delete the Entity**
```c++
object->Destroy();
```