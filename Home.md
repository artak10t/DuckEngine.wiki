The engine uses Entity Component System. Each entity has list of components which control functionality of it.

# Getting Started
The entry point of the engine is void ofApp::setup() method inside ofApp.cpp.

## Entity (https://www.google.com)
First we need to create the entities. All entities are stored inside static vector gameObjects in engine/Entity.h file.

> Each entity has several main fields - _string name, bool isActive, Transform transform._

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

## Component
All default components can be found inside engine/components. We can also create custom components and add them to the object.
> Each component consist of methods that are being called by the engine - Start(), Update(), Draw(), OnDestroy()...

**Custom Component**
```c++
#pragma once
#include "../Component.h"
#include "../Entity.h"

class CustomComponent : public Component
{
public:
	using Component::Component;

	void Start(){

        }

        void Update(){

        }

	void Draw(){

        }
};
```