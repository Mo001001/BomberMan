# AI Usage and Verification Log
**Zhou Mo — Game State & Application Control**  
**Date:** 1 December 2026
## 1. AI Tool Used

| Item | Details |
|---|---|
| AI Tool | ChatGPT |
| Project | BomberMan |
| Module | Game State & Application Control |
| Programming Language | Java |
| Purpose | Class analysis, game state management, and execution-flow analysis |

## 2. AI-Assisted Activities

| Activity | AI Assistance | Source Code Checked |
|---|---|---|
| System overview | Explained the main game startup process and functionalities. | `BomberManLauncher.java`, project source code |
| Component analysis | Identified the responsibilities of the game state and application control components. | `it.bomberman.launcher`, `it.bomberman.gamestates`, `it.bomberman.arena` packages |
| Class analysis | Explained the responsibilities of the nine assigned classes and their relationships. | `GameState.java`, `GameStateManager.java`, `MenuState.java`, `HelpState.java`, `ArenaState.java`, `WinnerState.java`, `ArenaModel.java`, `ArenaModelImpl.java`, `BomberManLauncher.java` |
| Execution flow | Explained application startup, state transitions, gameplay updates, and game-over flow. | `BomberManLauncher.java`, `GameStateManager.java`, `ArenaState.java`, `ArenaModelImpl.java` |
| Runtime testing | Provided a manual testing procedure for the main game states. | Running BomberMan application |

## 3. AI Output Verification

AI-generated explanations were compared with the actual source code and runtime behaviour.

**Example 1: Incomplete Application Startup Analysis**

- **Initial AI limitation:** The initial analysis could not explain the application entry point because `BomberManLauncher.java` was not provided.
- **Source code evidence:** `BomberManLauncher.main()` creates `MenuView` and `MenuController`, then calls `menuController.start()`.
- **Correction:** The application starts through `MenuView` and `MenuController`. The internal implementation of `MenuController.start()` requires separate verification.

**Example 2: Game State Management**

- **AI explanation:** `GameStateManager` manages transitions between Menu, Help, Arena, and Winner states.
- **Source code evidence:** `GameStateManager.setState()` creates the selected state, updates the JFrame content pane, and calls `init()`.
- **Correction:** The explanation was confirmed by inspecting `GameStateManager.java` and the individual state classes.

## 4. Runtime Verification and Limitations

The application was successfully built and launched using Java 17 and Gradle 8.3.

Manual runtime testing confirmed:

- The main menu appeared and keyboard navigation worked.
- The Help state displayed correctly.
- The Arena state loaded and gameplay controls worked.
- The Winner state appeared after the game ended.
- Retry restarted the game, and Quit exited the application.

Screenshots of the Help and Winner states were included in `class-analysis.md`.

**Verification limitations:**

- The internal implementation of `MenuController.start()` was not included in the reviewed source code.
- Testing was performed manually rather than through automated unit tests.
- The potential entity removal queue issue in `ArenaModelImpl.update()` requires further testing to confirm its runtime impact.

## 5. Conclusion

ChatGPT helped analyse the Game State & Application Control module, identify important classes, and understand the application execution flow. AI-generated explanations were checked against the Java source code and actual runtime behaviour. This process helped correct incomplete explanations and identify potential maintenance issues.
