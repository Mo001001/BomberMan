# AI Usage and Verification Log

**DING ZIHAN — Graphics & User Interface**  
**Date:** 1 December 2026

## 1. AI Tool Used

| Item | Details |
|---|---|
| AI Tool | ChatGPT |
| Project | BomberMan |
| Module | Graphics & User Interface |
| Programming Language | Java |
| Purpose | Program comprehension, class analysis, execution-flow analysis, and AI verification |

## 2. AI-Assisted Activities

| Activity | AI Assistance | Source Code Checked |
|---|---|---|
| System overview | Explained the main game UI functionalities and layout structure. | Project source code and README |
| Component analysis | Identified the responsibilities of the graphics and UI components. | `it.bomberman.gfx`, `it.bomberman.input`, `it.bomberman.menu`, `it.bomberman.hud` packages |
| Class analysis | Explained the responsibilities of the nine assigned classes and their relationships. | `ImageLoader.java`, `SpriteSheet.java`, `Assets.java`, `Animation.java`, `KeyManager.java`, `MenuController.java`, `MenuView.java`, `Clock.java`, `Hud.java` |
| Execution flow | Explained the keyboard input mechanism and HUD updating flow. | `KeyManager.java`, `Player.java`, `ArenaState.java` |
| Animation and Graphics | Explained how sprite sheets are loaded, cropped, and animated over time. | `Assets.java`, `Animation.java` |

## 3. AI Output Verification

AI-generated explanations were compared with the actual source code to verify their accuracy.

### Example 1: Incorrect Explanation of Keyboard Input Handling
- **Potential misleading explanation:** The AI initially suggested that `KeyManager` directly controls the `Player`'s movement.
- **Source code evidence:** In `Player.java`, the entity actively reads the states (`if (this.keyManager.up)`). Further inspection of `KeyManager.java` confirmed that it does not directly reference or control the `Player` class.
- **Correction:** `KeyManager` does not directly control the player. Instead, it acts as an input state provider. The `Player` actively reads these states (Pull-based mechanism).

> **Evidence Screenshot (KeyManager - No reference to Player):**
> ![KeyManager Source](evidence/keymanager-no-player-ref.png)
> 
> **Evidence Screenshot (Player actively reads KeyManager states):**
> ![Player Source](evidence/player-reads-keymanager.png)

### Example 2: Incomplete Explanation of Timer Behaviour
- **Potential misleading explanation:** The AI assumed the `Clock(200)` constructor ensures an exact 200-second match countdown.
- **Source code evidence:** The constructor in `Clock.java` uses `timer.schedule(remindTask, 0, 1000)`.
- **Correction:** Because the initial delay is `0`, the first task executes immediately, decrementing the timer from 200 to 199 before the game even starts. A `Clock(200)` instance reaches zero approximately 199 seconds after its construction.

> **Evidence Screenshot (Clock - Initial delay is 0):**
> ![Clock Off-by-one Source](evidence/clock-off-by-one-proof.png)

## 4. Verification Limitation

The current analysis is based primarily on static source code inspection rather than comprehensive runtime execution. 

While the game application was launched manually to observe basic behaviour (such as menu display and keyboard input), no automated runtime test scripts or formal test suites were developed for this module. 

Consequently, dynamic behaviours such as live JFrame rendering, real-time frame rate fluctuations, and exact thread interactions could not be fully observed or empirically tested. The verification conclusions are grounded in code logic and static analysis.

## 5. Conclusion

AI tools helped the team understand the project structure and execution flow. Source code inspection was used to verify AI explanations and improve the accuracy of the analysis.

ChatGPT helped analyse the Graphics & UI module, identify important classes, and understand the rendering and input execution flows. AI-generated explanations were checked against the Java source code. This process corrected two incomplete AI explanations (the decoupled input mechanism and the timer off-by-one error). 

AI served as a preliminary program comprehension tool, but the actual Java source code remained the primary basis for verification.