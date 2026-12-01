# AI-Assisted Program Comprehension

## 1. Introduction

AI-assisted tools were used to explore and understand the BomberMan project. The analysis focused on the main functionalities, software components, important classes, and relationships between classes.

The AI-generated explanations were compared with the actual Java source code to improve accuracy.

## 2. System Overview

BomberMan is a Java-based local multiplayer arcade game for two players.

The main objective is to place bombs, destroy obstacles, collect power-ups, and eliminate the opponent.

Main functionalities include:

- Two-player movement and keyboard control.
- Bomb placement and timed explosions.
- Collision detection between players, bombs, walls, and explosions.
- Power-ups that improve player abilities.
- Game timer and winner detection.

## 3. Main System Components

| Package | Main Responsibility |
|---|---|
| `launcher` | Starts the game application |
| `menu` | Handles the main menu |
| `states` | Manages game states, including menu, arena, help, and winner screens |
| `entities` | Contains players, bombs, walls, explosions, and power-ups |
| `collisions` | Handles collision detection and resolution |
| `input` | Processes keyboard input |
| `gfx` | Loads and manages game graphics and animations |
| `hud` | Manages the game timer and heads-up display |

## 4. Important Classes

| Class | Responsibility |
|---|---|
| `BomberManLauncher` | Application entry point |
| `GameStateManager` | Switches between different game states |
| `ArenaState` | Controls the main game screen |
| `ArenaModelImpl` | Manages game entities and game logic |
| `Player` | Handles player movement, health, and bomb placement |
| `Bomb` | Controls bomb timing and detonation |
| `Explosion` | Handles explosion duration and collision effects |
| `PowerUp` | Provides special abilities to players |
| `CollisionManager` | Detects and processes collisions |
| `KeyManager` | Reads keyboard input |

## 5. Class Relationships

The main relationships identified from the source code are:

- `BomberManLauncher` creates `MenuView` and `MenuController`.
- `GameStateManager` manages different `GameState` objects.
- `ArenaState` uses `ArenaModelImpl`, `KeyManager`, and `Hud`.
- `ArenaModelImpl` implements `ArenaModel` and `EntityController`.
- `Player`, `Bomb`, and other game entities interact with the model through `EntityController`.
- `CollisionManager` checks collisions between objects implementing `ICollidable`.

```mermaid
flowchart TD
    A[BomberManLauncher] --> B[MenuView]
    B --> C[MenuController]
    B --> D[GameStateManager]
    D --> E[GameState]
    E --> F[ArenaState]
    F --> G[ArenaModelImpl]
    F --> H[KeyManager]
    F --> I[Hud]
    G --> J[Player]
    G --> K[Bomb]
    G --> L[Explosion]
    G --> M[PowerUp]
    G --> N[Wall]
    G --> O[CollisionManager]
```

## 6. AI Output Verification

AI explanations were checked against the actual Java source code.

One important point is that a bomb does not directly damage a player when its timer expires.

The source code shows that:

1. `Bomb.tick()` checks whether the bomb timer has expired.
2. `Bomb.explode()` creates and registers an `Explosion`.
3. `Explosion` checks collisions with players, walls, and other bombs.
4. The collision callbacks determine the actual effects.

This confirms that the explosion object, rather than the bomb itself, handles the explosion's collision effects.

**Source files checked:**
- `entities/Bomb.java`
- `entities/Explosion.java`
- `entities/Player.java`

## 7. Conclusion

AI-assisted analysis helped identify the main components, important classes, and their relationships. However, source code inspection was necessary to verify the explanations and avoid inaccurate conclusions.