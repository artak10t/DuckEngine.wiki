Renders a Sprite for 2D graphics.

**THE SPRITE LOCATIONS ARE RELATIVE TO bin/data**

## Properties
| Name | Description |
| --- | --- |
| `ofImage sprite` | The actual sprite that should be rendered |
| `ofColor color` | The sprite color |
| `vec2 scale` | The sprite scale |

## Example
```c++
player->AddComponent<SpriteRenderer>()->sprite.load("player.png");
```