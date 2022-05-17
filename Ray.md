The class is being used for raycasting.

## Constructors
| Name | Description |
| --- | --- |
| `Ray(vec3 origin, vec3 direction)` | Creates a new ray with given origin and direction |
| `Ray(const Ray &ray)` | Creates copy of the given ray |

## Properties
| Name | Description |
| --- | --- |
| `vec3 origin` | Origin of the ray |
| `vec3 direction` | Direction of the ray |
| `vec3 invDirection` | Inverse direction of the ray |
| `int sign[3]` |  |

## Static Methods
| Name | Return | Description |
| --- | --- | --- |
| `GetMousePointOnPlane(ofCamera camera, vec3 mousePosition, vec3 planePoint, vec3 planeNorm)` | `vec3 Point` | Finds the mouse position on the given plane |

## Example
```c++
vec3 mousePos = Ray::GetMousePointOnPlane(*mainCam, vec3(ofGetMouseX(), ofGetMouseY(), 0), entity->transform.position, mainCam->getZAxis());
```