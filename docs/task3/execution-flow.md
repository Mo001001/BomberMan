# Game Execution Flow Analysis

## 1. Game Startup

The application starts from `BomberManLauncher.main()`.

The main execution steps are:

1. `BomberManLauncher` creates a `MenuView`.
2. `MenuController` is created and started.
3. `GameStateManager` manages the current game state.
4. When the arena state is selected, `ArenaState` initializes the game model, keyboard manager, and HUD.

## 2. Player Input and Movement

The `KeyManager` reads keyboard input from both players.

| Player | Movement Keys | Bomb Key |
|---|---|---|
| Player 1 | W, A, S, D | Space |
| Player 2 | Arrow keys | Enter |

During each game update:

1. `ArenaState.update()` calls `keyManager.tick()`.
2. `ArenaModelImpl.update()` updates the game entities.
3. `Player.tick()` reads the player's input.
4. The player position is updated.
5. `CollisionManager` checks whether the player collides with a wall.
6. If the movement causes a collision, the player's position is corrected.

## 3. Bomb Placement and Detonation

When a player presses the bomb key:

1. `Player.getInput()` detects the bomb input.
2. `Player.dropBomb()` checks whether the player can place another bomb.
3. A new `Bomb` object is created.
4. The bomb is added to the player's bomb collection.
5. `EntityController.register()` schedules the bomb for registration in the game model.
6. After approximately three seconds, `Bomb.tick()` triggers `Bomb.explode()`.
7. An `Explosion` object is created and the bomb is scheduled for removal.

## 4. Explosion and Collision

The explosion lasts approximately one second.

The collision effects include:

- **Player:** Loses health unless temporarily invulnerable.
- **Simple Wall:** Can be destroyed.
- **Hard Wall:** Remains in the arena after an explosion. The blast can reach targets on the other side.
- **Bomb:** Can trigger another explosion (chain reaction).

The collision logic is handled through `Explosion`, `CollisionManager`, and the collision callbacks of the affected objects.

## 5. Game Over

The game ends when:

- The game timer reaches zero, or
- Either player's health reaches zero.

`ArenaModelImpl.checkClock()` checks these conditions and determines the winner based on player health.

`ArenaState.draw()` detects the game-over condition and switches the game to `WinnerState`.

## 6. Execution Flow Diagram

```mermaid
flowchart TD
    A[Start Application] --> B[BomberManLauncher]
    B --> C[MenuView and MenuController]
    C --> D[GameStateManager]
    D --> E[ArenaState]
    E --> F[Read Keyboard Input]
    F --> G[Update Player]
    G --> H[Check Wall Collision]
    H --> I{Place Bomb?}
    I -->|No| J[Continue Game Update]
    I -->|Yes| K[Create Bomb]
    K --> L[Wait for Bomb Timer]
    L --> M[Create Explosion]
    M --> N[Check Explosion Collisions]
    N --> O[Apply Damage or Destroy Wall]
    O --> P{Game Over?}
    J --> P
    P -->|No| F
    P -->|Yes| Q[Determine Winner]
    Q --> R[WinnerState]
```

## 7. Source Code Verification

The execution flow was traced by inspecting the following source files:

| Source File | Verified Functionality |
|---|---|
| `BomberManLauncher.java` | Application startup |
| `ArenaState.java` | Main game update and rendering |
| `KeyManager.java` | Keyboard input |
| `Player.java` | Player movement and bomb placement |
| `ArenaModelImpl.java` | Entity management and game-over checks |
| `Bomb.java` | Bomb timer and detonation |
| `Explosion.java` | Explosion collision effects |
| `CollisionManager.java` | Collision detection |

## 8. Conclusion

The game follows a continuous update cycle. Keyboard input controls player actions, the game model updates entities, and collision detection handles interactions. The game ends when the timer expires or a player's health reaches zero.