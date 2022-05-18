Basic particle system component. Shaders with Vertex Buffer Object are being used for fast particle rendering.

## Properties
| Name | Description |
| --- | --- |
| `ofShader Shader` | Shader to load |
| `vec3 InitialForces` | Initial forces acting on the particle, useful for explosions |
| `vec3 RandomForces` | Used for randomizing the initial forces |
| `vec3 Turbulence` | Force of turbulence acting on particles |
| `vec3 Origin` | Origin of particle spawn |
| `int Limit` | Particle limit |
| `float SpawnRate` | Spawn rate of particles |
| `float LifeTime` | Lifetime of the particles |
| `float InitialScale` | Initial scale of the particles |
| `float FinalScale` | If higher than initial scale, particles will grow in size |
| `bool WorldSpace` | Use worldspace or localspace for particles |
| `bool Enable` | Enable or disable particles |

## Public Methods
| Name | Return | Description |
| --- | --- | --- |
| `ShotAll()` | `None` | Instantly spawns particles limited by max count, useful for explosions |

## Example
```c++
ParticleSystem* particles = gameObject->AddComponent<ParticleSystem>();
particles->Shader.load("shader");
particles->InitialForces = vec3(0, -10, 0);
particles->RandomForces = vec3(1, 0, 1);
particles->LifeTime = 2;
```