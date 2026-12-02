# Individual Class Analysis - Game Entities & Mechanics

## 1. Assigned Classes

The ten types below are in `BomberMan/src/main/java/it/bomberman/entities/`.
Reviewed revision: `abaf5d4`.

## 2. Class Responsibilities and Important Methods

- **Entity** provides `tick()` and `render(Graphics)` and extends `ICollidable`.
- **AbstractEntity** stores position, size, and the collision body. Its constructor calls `initBody()`.
- **EntityController** exposes `register()` and `notifyDisposal()` for lifecycle changes, plus `verifyCollision()` and `checkAndResolveCollisions()` for collision handling.
- **Player** handles movement, health, bombs, and upgrades. `tick()` reverses movement on wall overlap. `dropBomb()` checks placement limits. The `collision()` overloads handle damage and upgrades.
- **Bomb** detonates after a three-second fuse in `tick()` or on `collision(Explosion)`. `explode()` creates a blast and queues removal.
- **Explosion** builds a cross-shaped hitbox in `initBody()`. `tick()` checks overlaps and queues removal after about one second.
- **PowerUp** grants health, speed, bomb capacity, or blast range. `collision()` passes the upgrade to the player and queues item removal.
- **Wall** marks entities that block player movement.
- **WallFactory** declares `simpleWall()`, `hardWall()`, `mapLimitWall()`, and `deathWall()`.
- **WallFactoryImpl** creates destructible, hard, and invisible boundary walls. Simple walls have a 20% chance of dropping a power-up. `deathWall()` currently returns `null`.

## 3. Class Relationships and Dependencies

- `Player`, `Bomb`, and `PowerUp` extend `AbstractEntity`. `Explosion` implements `Entity` directly, and `Wall` extends `Entity`.
- `WallFactoryImpl` implements `WallFactory` and creates `Wall` objects.
- `ArenaModelImpl` implements `EntityController` and applies queued entity changes before each update.
- A player places a bomb. Its explosion can damage players, detonate other bombs, or destroy simple walls that may drop collectible upgrades.

## 4. Source Code and Runtime Verification

The Java sources compiled directly, and a headless test using the arena model and collision manager confirmed three behaviors.

- A hard wall survived while a bomb on the other side detonated.
- A simple wall inside the blast was removed. A wall outside it remained.
- A range upgrade raised the player's blast extension from 1 to 2 and was then removed.

The Gradle download failed. Desktop play and fuse timing remain unverified.

## 5. AI Explanation and Correction

**Original AI explanation**

> Hard Wall: Blocks the explosion and remains in the arena.

`Explosion.initBody()` creates two rectangles without checking wall positions.

```java
int w = (1 + 2 * this.explExtension) * UNIT;
this.body.add(new Rectangle(this.x - (w - THICKNESS) / 2, this.y, w, THICKNESS));
this.body.add(new Rectangle(this.x, this.y - (w - THICKNESS) / 2, THICKNESS, w));
```

`WallFactoryImpl.HardWall.collision()` leaves the wall in place.

```java
@Override
public void collision(ICollidable collidable) {
    // DO NOTHING
}
```

**Correction.** Hard walls survive explosions, and the blast can reach targets
on the other side.

## 6. Potential Maintenance and Evolution Opportunities

- Clear `removeLater` after applying removals. `ArenaModelImpl.update()` currently clears `registerLater` twice.
- Guard `Bomb.explode()` against repeat calls to prevent duplicate blasts.
- Fix the short `PowerUp` constructor so it assigns the supplied type and value.
- If walls should block blasts, calculate each blast arm using wall positions.
