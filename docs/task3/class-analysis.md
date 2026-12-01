# Class Analysis: Collision & Physics Module (Member 1)

## 1. Module Overview
The Collision & Physics module is responsible for representing the collision boundaries of game objects, detecting intersections between these boundaries, and notifying game objects when collisions occur. It consists of 7 main classes/interfaces (`Body`, `Circle`, `CollisionManager`, `ICollidable`, `Rectangle`, `Shape`, `Vector2`) and 1 test file (`CollisionTestN1`).

The architecture is well-designed with a clear separation of concerns:
- `ICollidable` acts as the contract for participating game objects.
- `CollisionManager` manages the registry and coordinate checks.
- `Body` composes multiple `Shape` objects to define an entity's boundaries.
- `Shape`, `Circle`, and `Rectangle` implement the geometric logic.

## 2. AI-Assisted Analysis & Source Code Verification
An AI tool (ChatGPT) was used to analyze the source code of this module. The AI successfully identified the main responsibilities and several logical bugs (such as the missing radius in `Circle.intersects(Circle)` and the inverted logic in `Body.hasBoundingShapes()`). 

However, manual verification against the actual source code revealed some incomplete analyses and assumptions made by the AI.

## 3. AI Inaccuracies and Corrections (Verification Record)

### Issue 1: Unverified Assumption in `Body.equals()`
- **AI Initial Claim:** The AI stated that `Body.checkCollision(Body other)` includes a safeguard `if (this.equals(other)) return false;` to prevent self-collision.
- **Source Code Evidence:** By checking `Body.java`, we confirmed the code exists. However, the AI failed to point out that `Body.java` **does not override `equals()` or `hashCode()`**. 
- **Correction/Incomplete Analysis:** Because `equals()` is not overridden, Java uses reference equality (memory address). Two different `Body` instances with the exact same bounding shapes and coordinates will not be considered equal. Therefore, this check only prevents a Body from colliding with the exact same object reference, failing to account for duplicate bodies.

### Issue 2: Overlooked Design Hardcoding in `Rectangle.java`
- **AI Initial Claim:** The AI correctly noted that `Rectangle` uses Axis-Aligned Bounding Box (AABB) logic and treats touching edges as non-collisions.
- **Source Code Evidence:** Looking at `getTopLeft()` and `getBottomRight()`, the code explicitly returns `getVertices().get(0)` and `getVertices().get(2)`.
- **Correction/Incomplete Analysis:** The AI missed a critical design flaw. The `Rectangle` class has a commented-out constructor indicating future support for rotated rectangles. If rotation is added, relying on hardcoded vertex indices (0 and 2) for AABB collision detection will completely break the collision logic. The AI failed to highlight this rigid dependency.

## 4. AI Error Correction (Satisfying the Assignment Requirement)

**Original AI Explanation (Misleading):**
When analyzing `Vector2.distance(Vector2 other)`, the AI claimed: *"The method calculates the Euclidean distance... This is used by Circle.intersects(Circle circle)."* It provided the formula without flagging potential issues until later in the review.

**Source Code Evidence (`Vector2.java`):**
```java
int xOffset = this.x - other.getX();
int yOffset = this.y - other.getY();
return Math.sqrt(Math.abs(xOffset * xOffset + yOffset * yOffset));