# AI Usage and Verification Log

**DING ZIHAN (226669) - Graphics & User Interface**

**Date:** 1 December 2026

## 1. AI Tool Used

| Item                 | Details                                                                                                       |
| :------------------- | :------------------------------------------------------------------------------------------------------------ |
| **AI Tool**          | ChatGPT                                                                                                       |
| **Project**          | BomberMan                                                                                                     |
| **Programming Language** | Java                                                                                                      |
| **Purpose**          | Program comprehension, class responsibility analysis, dependency identification, and source code verification |

## 2. AI-Assisted Activities

| Activity | AI Assistance | Source Code Checked |
| :--- | :--- | :--- |
| Image loading analysis | Explained how images are loaded from resource paths and examined the image loading mechanism. | `ImageLoader.java`, `Assets.java` |
| Sprite sheet analysis | Explained how individual sprites are extracted from a sprite sheet using `getSubimage()`. | `SpriteSheet.java`, `Assets.java` |
| Graphics resource analysis | Identified `Assets` as a central static graphics resource holder and examined how other components access its images. | `Assets.java` |
| Keyboard input analysis | Explained how keyboard events are stored in an array and converted into player input states. | `KeyManager.java` |
| Menu controller analysis | Explained the separate thread, continuous update loop, and approximate 60 FPS target. | `MenuController.java` |
| Menu view analysis | Explained `JFrame` initialization, window configuration, game state initialization, and update delegation. | `MenuView.java` |
| Animation analysis | Explained how animation frames are updated based on elapsed time and retrieved using `getCurrentFrame()`. | `Animation.java` |
| Countdown analysis | Explained how `Timer` and `RemindTask` implement the countdown and how the remaining time is retrieved. | `Clock.java` |
| HUD analysis | Explained how player information and the countdown are displayed, and examined the `update()` and `render()` methods. | `Hud.java` |
| Component relationship analysis | Identified dependencies and interactions between the nine assigned classes. | All nine assigned Java classes |

## 3. AI Output Verification

AI-generated explanations were compared with the actual Java source code to verify their accuracy and identify misleading explanations.

### Example: Incorrect Explanation of Keyboard Input Handling (Misleading Architectural Assumption)

- **AI-generated explanation:** The AI initially suggested that `KeyManager` directly controls the `Player`'s movement when keyboard keys are pressed.
- **Source code evidence:** 
  - In `KeyManager.java`, the `keyPressed()` and `keyReleased()` methods update a boolean state array. The `tick()` method maps these states to action flags (e.g., `up`, `down`, `left`, and `right`).
  - In `Player.java`, the `Player` entity actively reads these states (e.g., `if (this.keyManager.up)` inside `handlePlayer1Movement()`) to determine its own movement.
- **How the issue was identified:** Source code inspection and global search (`Ctrl+Shift+F`) for `keyManager.` revealed that `Player` reads the input states from `KeyManager`. Further inspection of `KeyManager.java` confirmed that it does not directly reference or control the `Player` class.
- **Correction:** `KeyManager` does not directly control or notify the `Player` entity. Instead, it acts as an input state provider by updating keyboard states. The `Player` actively reads these states and handles its own movement logic. Therefore, the relationship follows a pull-based input mechanism, with `Player` depending on `KeyManager`. Notably, `KeyManager.tick()` must execute before `arenaModel.update()` (as seen in `ArenaState.java`); otherwise, `Player` may process stale input states.

> **Evidence Screenshot 1 (KeyManager - No reference to Player):**
> ![KeyManager Source](evidence/keymanager-no-player-ref.png)
> 
> **Evidence Screenshot 2 (Player actively reads KeyManager states):**
> ![Player Source](evidence/player-reads-keymanager.png)

## 4. Verification Limitation

The current analysis is based primarily on static source code inspection rather than comprehensive runtime execution.

While this approach allows for a detailed understanding of class structures, dependencies, and logical flows, it has limitations:

- Dynamic behaviours, such as actual graphical rendering (e.g., `MenuView` JFrame), real-time frame rate fluctuations, and live thread interactions, cannot be fully observed or empirically tested without executing the full application.
- Consequently, the verification conclusions are grounded in code logic and static analysis, rather than comprehensive automated unit testing or runtime profiling.

## 5. Conclusion

ChatGPT assisted in understanding the responsibilities, implementation details, and relationships of the nine assigned Java classes in the BomberMan project.

Source code inspection was used to verify AI-generated explanations and identify inaccurate or incomplete interpretations.

A key finding was identified during verification: AI initially misunderstood the relationship between keyboard input handling and player movement. In reality, `KeyManager` only manages keyboard input states, while `Player` actively reads these states and handles its own movement. This demonstrates a pull-based input mechanism with a one-way dependency.

Overall, AI assistance served as a preliminary program comprehension tool, but the actual Java source code remained the primary basis for verification and architectural understanding.