# Individual Class Analysis - Graphics, Input & User Interface

## 1. Assigned Classes

The nine assigned classes are located in the following packages under `BomberMan/src/main/java/it/bomberman/`:

- `gfx`: `ImageLoader`, `SpriteSheet`, `Assets`, `Animation`
- `input`: `KeyManager`
- `menu`: `MenuController`, `MenuView`
- `hud`: `Clock`, `Hud`

## 2. Class Responsibilities and Important Methods

- **ImageLoader** loads image resources from the specified classpath using `ImageIO.read()`. Its static method `loadImage()` returns a `BufferedImage`. If an `IOException` occurs, it prints the error and terminates the application. It does not implement image caching.

- **SpriteSheet** stores a sprite sheet as a `BufferedImage`. Its `crop()` method uses `getSubimage()` to extract individual image regions based on the specified coordinates, width, and height.

- **Assets** acts as a central static graphics resource holder. Its static initialization block loads the sprite sheet through `ImageLoader` and creates a `SpriteSheet`. It extracts and stores player animations, bombs, explosions, walls, HUD icons, and power-up images in static fields and arrays. Frame counts are not uniform: `player_d`/`player_u` hold **2** frames while `player_r`/`player_l` hold **3** (`Assets.java:30-33`). Therefore, any code that assumes all directions contain 3 frames should be checked to avoid incorrect frame indexing or animation behaviour.

- **KeyManager** implements `KeyListener` and manages keyboard input states using a boolean array. `keyPressed()` and `keyReleased()` update the corresponding key states. `tick()` converts these states into public action flags for two players, including movement and bomb placement.

- **MenuController** manages the menu update loop using a separate thread. `start()` creates and starts the thread, while `run()` repeatedly calls `MenuView.update()`. It uses `System.nanoTime()` and `Thread.sleep()` to control the approximate update frequency, with a target of 60 FPS.

- **MenuView** extends `JFrame` and manages the main game window. Its constructor initializes `GameStateManager`, sets the initial menu state, configures the window, and makes it visible. `update()` delegates updates to `GameStateManager`, while `paint()` calls `draw()`. The current `draw()` method is empty, meaning that `MenuView` does not implement its own custom drawing logic. The actual game rendering should be examined through the corresponding game-state rendering methods.

- **Animation** manages animated image sequences using a `BufferedImage` array. `tick()` updates the current frame based on elapsed time and the configured animation speed. `getCurrentFrame()` returns the currently selected image. When the timer exceeds the configured speed, it advances one frame and resets the timer.

- **Clock** implements a countdown using `java.util.Timer` and an inner `RemindTask` class. The constructor schedules the task with an initial delay of 0 milliseconds and a period of 1000 milliseconds. Therefore, the first decrement is scheduled immediately rather than after the first second. Consequently, a `Clock(200)` instance reaches zero approximately 199 seconds after its construction, assuming the scheduled task executes normally. `RemindTask.run()` decreases the remaining time, while `getTime()` returns the remaining time as a string, displaying `"000"` when the countdown reaches zero.

- **Hud** displays the statistics of both players and the countdown timer. Its constructor receives two `Player` objects and a `Clock`. `render()` draws player health, speed, bomb capacity, blast extension, HUD icons, and remaining time. `update()` calls several player getter methods but does not store or modify their returned values.

## 3. Class Relationships and Dependencies

- `ImageLoader` is used by `Assets` to load the sprite sheet.
- `Assets` creates a `SpriteSheet` object and uses its `crop()` method to extract individual graphics resources.
- Other game components, including `Player`, `Bomb`, `Explosion`, `PowerUp`, and `Hud`, access the static graphics resources provided by `Assets`.
- `Player` and `Bomb` use `Animation` objects to manage their animated image sequences.
- `Player` directly depends on `KeyManager` to read input states. `KeyManager` does not directly reference or control `Player`. Therefore, the direct dependency between these two classes is one-way, following a pull-based input mechanism.
- `MenuController` holds a reference to `MenuView` and repeatedly calls its `update()` method from a separate thread.
- `MenuView` owns a `GameStateManager` and delegates game-state updates to it.
- `Clock` is created by `ArenaModelImpl` and passed to `Hud` through `ArenaState`.
- `Hud` receives references to both `Player` objects and the `Clock`, allowing it to display player statistics and countdown information.

## 4. Source Code Verification

The implementation was examined by reviewing class attributes, constructors, important methods, and references across the project.

The following verification activities were performed:

- Checked `ImageLoader.loadImage()` and its usage in `Assets` to verify the image-loading process.
- Examined `SpriteSheet.crop()` to confirm that sprite extraction uses `BufferedImage.getSubimage()`.
- Searched for `Assets.` references to identify the game components that use the shared graphics resources.
- Examined `KeyManager` event methods and searched for `keyManager.` references to verify how `Player` reads keyboard states.
- Inspected `MenuController.run()` and `MenuView.update()` to understand the menu update process and thread relationship.
- Examined `Animation.tick()` and `getCurrentFrame()` to verify animation frame handling.
- Traced `Clock` creation and its usage in `Hud` to understand the countdown display.
- Checked `Hud.update()` and `Hud.render()` to distinguish player-statistic retrieval from actual rendering.

The verification was primarily based on source code inspection and cross-file reference searches. The game application was also launched manually to observe its basic behaviour, but no automated runtime test scripts were written.

## 5. AI Explanation and Correction

**Example 1: Incorrect explanation of keyboard input handling (Architectural Assumption)**

- **Original AI explanation:** The AI initially suggested that `KeyManager` directly controls the `Player`'s movement when keyboard keys are pressed.
- **Source code evidence:** In `Player.java`, the entity actively reads the states (`if (this.keyManager.up)`). Further inspection of `KeyManager.java` confirmed that it does not directly reference or control the `Player` class.
- **Correction:** `KeyManager` does not directly control or notify the `Player` entity. Instead, it acts as an input state provider by updating keyboard states. The relationship follows a pull-based mechanism, with `Player` depending on `KeyManager`, rather than the other way around.

**Example 2: Incomplete explanation of timer behaviour (Off-by-one error)**

- **Original AI explanation:** The AI assumed the `Clock(200)` constructor ensures an exact 200-second match countdown.
- **Source code evidence:** The constructor in `Clock.java` uses `timer.schedule(remindTask, 0, 1000)`.
- **Correction:** Because the initial delay is `0`, the first task executes immediately, decrementing the timer from 200 to 199 before the game even starts. A `Clock(200)` instance reaches zero approximately 199 seconds after its construction.

## 6. Potential Maintenance and Evolution Opportunities

- **Clean up `SpriteSheet` fields:** The public fields `Path`, `width`, `height`, and `pixel` appear unused and could be removed or implemented to reduce unnecessary state.
- **Improve `Animation.tick()`:** Preserve excess elapsed time instead of resetting the timer to zero after each frame transition. This would improve animation timing when updates are delayed.
- **Improve `MenuController` thread management:** Provide a proper stopping mechanism and handle thread interruption appropriately to ensure controlled thread termination and improve lifecycle management.
- **Review Swing UI thread safety:** Check whether any Swing component updates are performed outside the Event Dispatch Thread (EDT). If so, move those UI operations to the EDT to follow Swing's thread-safety requirements.
- **Improve timer lifecycle management in `Clock`:** Provide a cancellation mechanism. Its current initial delay of zero means the first countdown decrement occurs immediately (leading to the 199-second behavior).
- **Remove unnecessary getter calls in `Hud.update()`:** Or implement actual update logic if required. The current method retrieves player statistics without storing or modifying them, creating redundant method calls.