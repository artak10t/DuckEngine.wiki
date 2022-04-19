Adds 2d physics to solid objects.

## Properties
| Name | Description |
| --- | --- |
| `float drag` | Drag factor |
| `float mass` | Mass of the object |
| `vec3 gravityForce` | The gravity force, default is 9.8 in y direction |
| `vec3 velocity` | The current velocity |
| `vec3 acceleration` | The current acceleration |

## Public Methods
| Name | Return | Description |
| --- | --- | --- |
| `AddForce(vec3 force)` | `None` | Used to add forces |

## Example
```c++
Rigidbody2D* rigidbody2D = gameObject->AddComponent<Rigidbody2D>();
rigidbody2D->AddForce(gameObject->transform.Up() * 100);
```