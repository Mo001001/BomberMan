# AI Usage and Verification Log
## AI Tool Used

| Item | Details |
|---|---|
| AI Tool | ChatGPT |
| Project | BomberMan |
| Programming Language | Java |
| Purpose | Program comprehension and execution-flow analysis |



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