# AI Usage and Verification Log
下面是可填写的记录模板。AI 工具、日期和实际提问内容要按照你们真实使用的情况填写，不要伪造使用记录。
## 1. AI Tool Used

| Item | Details |
|---|---|
| AI Tool | ChatGPT |
| Project | BomberMan |
| Programming Language | Java |
| Purpose | Program comprehension and execution-flow analysis |

## 2. AI-Assisted Activities

| Activity | AI Assistance | Source Code Checked |
|---|---|---|
| System overview | Explained the main game functionalities | Project source code and README |
| Component analysis | Identified major packages and their responsibilities | Java package structure |
| Class analysis | Explained important classes and their roles | `Player.java`, `Bomb.java`, `Explosion.java` |
| Execution flow | Explained player input, bomb placement, and game-over flow | `ArenaState.java`, `ArenaModelImpl.java` |
| Collision analysis | Explained collision detection and effects | `CollisionManager.java`, `Explosion.java` |

## 3. AI Output Verification

AI-generated explanations were compared with the actual source code.

One verified example:

- **Potential misleading explanation:** The bomb directly damages the player when its timer expires.
- **Source code evidence:** `Bomb.explode()` creates an `Explosion` object. The explosion then checks collisions with players, walls, and other bombs.
- **Correction:** The explosion object handles the collision effects, while the bomb is responsible for timing and triggering the explosion.

## 4. Verification Limitation

The current analysis is mainly based on source code inspection.

Runtime testing and screenshots should be added after the application is executed and the relevant game behaviours are tested.

## 5. Conclusion

AI tools helped the team understand the project structure and execution flow. Source code inspection was used to verify AI explanations and improve the accuracy of the analysis.

---

# AI Usage and Verification Log (Individual)

## 226939-stack — Collision & Physics

| Item | Details |
|---|---|
| AI Tool | ChatGPT |
| Project | BomberMan |
| Module | Collision & Physics |
| Date | 1 December 2026 |
| Purpose | Class analysis, collision logic verification, and AI error correction |

### AI-Assisted Activities

| Activity | AI Assistance | Source Code Checked |
|---|---|---|
| Component analysis | Identified the responsibilities of collision boundaries and managers. | `Body.java`, `Circle.java`, `CollisionManager.java`, `Rectangle.java` |
| Class analysis | Explained relationships between `ICollidable`, `Body`, and `Shape`. | `ICollidable.java`, `Shape.java`, `Vector2.java` |
| Execution flow | Explained how `CollisionManager` uses streams to detect and delegate collisions. | `CollisionManager.java`, `Body.java` |
| Runtime testing | Verified collision behavior and test outputs. | `CollisionTestN1.java` |

### AI Output Verification & Correction

- **AI Inaccuracy Identified:** The AI initially claimed `Vector2.distance()` correctly calculates Euclidean distance, failing to flag potential integer overflow. It also overlooked the missing radius logic in `Circle.intersects(Circle)`.
- **Source Code Evidence:** 
  1. In `Vector2.java`, `distance()` uses `int` for `xOffset * xOffset`, risking overflow for large coordinates before `Math.sqrt()`.
  2. In `Circle.java`, `intersects(Circle circle)` only checks `distance <= radius` (using the current circle's radius), ignoring `circle.r`.
- **Corrected Explanation:** Distance calculation should cast to `double` or use `Math.hypot()`. Circle intersection should be `distance <= this.r + circle.r`.
