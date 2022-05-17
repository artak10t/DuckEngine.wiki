Axis Aligned Bounding Box class. It is being used for fast collision detection.

## Constructors
| Name | Description |
| --- | --- |
| `AABB()` | Create AABB |
| `AABB(vec3 min, vec3 max)` | Creates AABB with given min and max vectors |

## Properties
| Name | Description |
| --- | --- |
| `parameters[2]` | The parameters of the box (min and max) |
| `vec3 offset` | Offset of the bounding box from global origin |

## Public Methods
| Name | Return | Description |
| --- | --- | --- |
| `Intersect(AABB aabb)` | `bool` | Checks if two bounding boxes intersect |
| `IntersectRay(Ray ray, float t0, float t1)` | `bool` | Checks if bounding box intersects with ray |
| `Inside(vec3 point)` | `bool` | Checks if point is inside the bounding box |
| `Max()` | `vec3` | Returns max value of AABB |
| `Min()` | `vec3` | Returns min value of AABB |
| `Center()` | `vec3` | Returns center of AABB |

## Static Methods
| Name | Return | Description |
| --- | --- | --- |
| `MeshBounds(ofMesh mesh)` | `AABB` | Creates and return AABB based on the given mesh |

## Example
```c++
if(gameObject1->boxCollider->aabb.Intersect(gameObject2->boxCollider->aabb)) {
   cout << "Collided" << endl;
}
```