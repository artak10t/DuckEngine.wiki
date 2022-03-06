Base class for everything attached to Entity.

## Constructors
| Name | Description |
| --- | --- |
| `Component(Entity* gameObject)` | Creates component and with pointer to parent |

## Properties
| Name | Description |
| --- | --- |
| `Entity* gameObject` | Entity that the component is attached to |

## Messages
| Name | Description |
| --- | --- |
| `Start()` | Being called when the component has been attached to entity |
| `Update()` | Being called at every frame |
| `Draw()` | Being called at every frame, use it for drawing only |
| `OnDestroy()` | Being called after entity has been destroyed |
| `KeyPressed(int key)` | Key pressed |
| `KeyReleased(int key)` | Key released |
| `MouseMoved(int x, int y)` | Mouse moved |
| `MouseDragged(int x, int y, int button)` | Mouse dragged |
| `MousePressed(int x, int y, int button)` | Mouse pressed |
| `MouseReleased(int x, int y, int button)` | Mouse released |
| `MouseEntered(int x, int y)` | Mouse entered |
| `MouseExited(int x, int y)` | Mouse exited |
| `WindowResized(int w, int h)` | Window resized |

## Example
```c++
#pragma once
#include "../Component.h"
#include "../Entity.h"
#include <iostream>

class CustomComponent : public Component
{
public:
	using Component::Component;

	bool fKeyPressed;

        void Start(){
                fKeyPressed = false;
        }

        void Update(){
                if (fKeyPressed){
                        std::cout << "You are holding 'f' key" << std::endl;
                }
        }

	void KeyPressed(int key){
        	if (key == 'f'){
			fKeyPressed = true;
		}
        }

	void KeyReleased(int key){
        	if (key == 'f'){
			fKeyPressed = false;
		}
        }
};
```