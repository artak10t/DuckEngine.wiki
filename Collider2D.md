Adds 2D collider.

## Properties
| Name | Description |
| --- | --- |
| `vector<vec2> vertices` | The collider bounding vertices |
| `bool overlap` | Has the collider intersected with other collider |

## Static Methods
| Name | Return | Description |
| --- | --- | --- |
| `CollisionCheck(Collider2D& poly1, Collider2D& poly2)` | `bool` | Checks if two colliders overlap |

## Example
```c++
Collider2D* col1 = gameObject1->AddComponent<Collider2D>();
col1->vertices.clear();
col1->vertices.push_back(vec2(-45, -30));
col1->vertices.push_back(vec2(-24, 28));
col1->vertices.push_back(vec2(24, 28));
col1->vertices.push_back(vec2(45, -30));

Collider2D* col2 = gameObject2->AddComponent<Collider2D>();
col2->vertices.clear();
col2->vertices.push_back(vec2(-45, -30));
col2->vertices.push_back(vec2(-24, 28));
col2->vertices.push_back(vec2(24, 28));
col2->vertices.push_back(vec2(45, -30));

col1->overlap = Collider2D::CollisionCheck(*col1, *col2);
```