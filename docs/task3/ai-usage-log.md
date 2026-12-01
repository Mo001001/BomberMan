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


2026/12/01 Li Xuan
## 1. AI-Assisted Activities

- **Tool:** ChatGPT
- **Activity:** Game Entities & Mechanics class analysis
- **Purpose:** Identify class responsibilities and trace bomb placement, detonation, and collision effects.
- **Verification:** Checked `Player.dropBomb()`, `Bomb.explode()`,`Explosion.initBody()`, and `HardWall.collision()` against the Java source.

## 2. AI Output Verification

- **Original AI claim:** "Hard Wall: Blocks the explosion and remains in the arena."
- **Source check:** `Explosion.initBody()` creates two blast rectangles without checking wall positions. `HardWall.collision()` has an empty body.
- **Runtime check:** In a headless Java test, the hard wall remained in the arena while the blast detonated a bomb on the other side.
- **Correction:** Hard walls survive explosions, and the blast can reach targets beyond them.

## 3. Verification Limitation

The headless test verified collision behavior. Desktop gameplay and fuse timing were not tested.