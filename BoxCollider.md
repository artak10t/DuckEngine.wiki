3D BoxCollider component, used for collision detection.

## Properties
| Name | Description |
| --- | --- |
| `AABB aabb` | Axis Aligned Bounding Box |
| `bool debugOverlap` | If true, draws collider box in red |

## Public Methods
| Name | Return | Description |
| --- | --- | --- |
| `Init(vec3 min, vec3 max)` | `None` | Initialization of the bounding box |

## Example
```c++
collider = gameObject->AddComponent<BoxCollider>(); 
AABB aabb = AABB::MeshBounds(mesh->getMesh()); 
collider->Init(aabb.Min(), aabb.Max());
```