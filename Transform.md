Every Entity has a Transform which is used to store and manipulate the position, rotation and scale of the object. Every Transform can have a parent, which allows you to apply position, rotation and scale hierarchically.

## Properties
| Name | Description |
| --- | --- |
| `Transform* parent` | The attached parent, can be NULL |
| `bool isActive` | Activates/Deactivates the Entity, depending on the given true or false value |
| `Transform transform` | The Transform attached to the Entity. Controls position, rotation, scale, and attached parent |

## Public Methods
| Name | Return | Description |
| --- | --- | --- |
| `AddComponent<Component>()` | `*Component` | Adds new component to the entity |
| `GetComponent<Component>()` | `*Component` | Gets the attached component or returns nullptr |
| `RemoveComponent<Component>()` | `None` | Remove the component from the entity |
| `Destroy()` | `None` | Removes the entity from scene |

## Static Properties
| Name | Description |
| --- | --- |
| `vector<Entity*> gameObjects` | All existing game objects |