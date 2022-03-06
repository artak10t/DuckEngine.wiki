Every Entity has a Transform which is used to store and manipulate the position, rotation and scale of the object. Every Transform can have a parent, which allows you to apply position, rotation and scale hierarchically.

## Constructors
| Name | Description |
| --- | --- |
| `Transform()` | Creates a new transform with default values of zero |
| `Transform(vec3 position, float rotation, vec3 scale)` | Creates a new transform with the given values |

## Properties
| Name | Description |
| --- | --- |
| `Transform* parent` | The attached parent, can be NULL |
| `vec3 position` | The global position |
| `float rotation` | The global rotation |
| `vec3 scale` | The global scale |
| `vec3 localPosition` | The local position relative to parent |
| `float localRotation` | The local rotation relative to parent |
| `vec3 localScale` | The local scale relative to parent |

## Public Methods
| Name | Return | Description |
| --- | --- | --- |
| `Matrix4()` | `mat4` | Calculates and returns matrix from local space into world space |
| `LookAt(vec3 target)` | `None` | Rotates to face the target |
| `LookAt(vec3 target, float deltaTime)` | `None` | Rotates using linear interpolation to face the target |
| `Up()` | `vec3` | Returns normalized local up vector |
| `Right()` | `vec3` | Returns normalized local right vector |

## Example
```c++
Entity* parent = new Entity();
Entity* object = new Entity();
parent->transform.position = vec3(360, 600, 0);
object->transform.parent = &parent->transform;
object->transform.localPosition = vec3(400, 0, 0);
```