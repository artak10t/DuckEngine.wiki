Base class for all entities.

## Constructors
| Name | Description |
| --- | --- |
| `Entity()` | Creates a new game object and adds to scene |
| `Entity(string name)` | Creates a new game object and adds to scene |
| `Entity(string name, vec3 position, float rotation, vec3 scale)` | Creates a new game object and adds to scene |

## Properties
| Name | Description |
| --- | --- |
| `string name` | The name of the object |
| `bool isActive` | Activates/Deactivates the Entity, depending on the given true or false value |
| `Transform transform` | The Transform attached to the Entity. Controls position, rotation, scale, and attached parent |

## Public Methods
| Name | Return | Description |
| --- | --- | --- |
| `AddComponent<Component>()` | `*Component` | Adds new component to the entity |
| `GetComponent<Component>()` | `*Component` | Gets the attached component or returns NULL |
| `RemoveComponent<Component>()` | `None` | Remove the component from the entity |
| `Destroy()` | `None` | Removes the entity from scene |

## Static Methods
| Name | Return | Description |
| --- | --- | --- |
| `Clear()` | `None` | Deletes all the existing entities |

## Example
```c++
Entity* object = new Entity();
object->name = "cool name";
player->transform.position = vec3(360, 600, 0);
player->AddComponent<SpriteRenderer>().sprite = "sprite.png";
```