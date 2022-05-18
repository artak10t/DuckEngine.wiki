Adds 3D physics to solid objects.

## Properties
| Name | Description |
| --- | --- |
| `float drag` | Drag factor |
| `float angularDrag` | Angular drag factor |
| `float mass` | Mass of the object |
| `float momentOfInertia` | Moment of inertia of the object |
| `vec3 velocity` | The current velocity |
| `vec3 angularVelocity` | The current angular velocity |
| `vec3 acceleration` | The current acceleration |
| `vec3 angularAcceleration` | The current angular acceleration |
| `bool freeze` | Turn on or off physics of current object |

## Public Methods
| Name | Return | Description |
| --- | --- | --- |
| `AddForce(vec3 force)` | `None` | Used to add forces |
| `AddTorque(vec3 torque)` | `None` | Used to add torque |

## Example
```c++
Rigidbody* rigidbody = gameObject->AddComponent<Rigidbody>();
rigidbody->AddForce(gameObject->transform.Up() * 100);
rigidbody->AddTorque(vec3(0, 10, 0));
```