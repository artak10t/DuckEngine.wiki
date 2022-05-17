Mesh component. Used for rendering 3D objects.

## Properties
| Name | Description |
| --- | --- |
| `ofMaterial Material` | The default material |
| `bool visible` | Is mesh visible or not |

## Public Methods
| Name | Return | Description |
| --- | --- | --- |
| `LoadModel(string path)` | `None` | Loads model |
| `LoadTexture(string path)` | `bool` | Loads texture |
| `getMesh()` | `ofMesh` | Returns the loaded mesh |

## Example
```c++
mesh = gameObject->AddComponent<Mesh>(); 
mesh->LoadModel("model.obj"); 
mesh->LoadTexture("texture.png");
```