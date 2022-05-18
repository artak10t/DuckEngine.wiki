3D TerrainCollider component, used for terrain collision detection.

## Properties
| Name | Description |
| --- | --- |
| `int debugLevel` | Show debug octree level, if 0 doesn't show |

## Public Methods
| Name | Return | Description |
| --- | --- | --- |
| `Init(int levels)` | `None` | Creates octree with the given levels |
| `bool IntersectAABB(const AABB& aabb, TreeNode& node, vector<AABB>& aabbList)` | `bool` | Takes AABB, the starting node, and a list of AABB. Finds collision for the node and modifies list of AABB's by adding colliders of terrain that intersected |
| `bool IntersectRay(const Ray& ray, TreeNode& node, TreeNode& nodeList)` | `bool` | Takes ray, the starting node, and an empty node reference that will be used as return node. Finds collision and returns true or false. For collider itself use nodeReturn |

## Example
```c++
Mesh* mesh = gameObject->AddComponent<Mesh>();
mesh->LoadModel("model.obj");
mesh->LoadTexture("texture.png");
mesh->Material.setShininess(0.01);
TerrainCollider* collider = gameObject->AddComponent<TerrainCollider>();
collider->Init(10);
```