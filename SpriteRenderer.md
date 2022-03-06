Renders a Sprite for 2D graphics.

## Properties
| Name | Description |
| --- | --- |
| `ofImage sprite` | The actual sprite that should be rendered |
| `vec2 scale` | The sprite scale |

## Example
```c++
player->AddComponent<SpriteRenderer>()->sprite.load("player.png");
```