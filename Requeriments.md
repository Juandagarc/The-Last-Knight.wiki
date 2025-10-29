# Project: The Last Samurai Path

## 1. Project Summary

A 2D action-platformer game with a samurai theme. The player controls a samurai who must navigate challenging levels using combat and parkour, with the goal of defeating a final boss. The project is developed in Python using the Pygame library.

## 2. Tech Stack

* **Language:** Python 3.x
* **Main Library:** Pygame
* **Level Format (Suggested):** Tiled Map Editor (`.tmx`) with `pytmx`
* **Version Control:** Git

## 3. Requirements

### 3.1. Functional Requirements (Gameplay)

The system must allow the player to perform the following actions:

#### Basic Movement
- [ ] **Idle:** The player stands still (animation `Idle`).
- [ ] **Walk:** Horizontal movement at base speed (animation `Walk`).
- [ ] **Run:** Horizontal movement at increased speed (animation `Run`).
- [ ] **Jump:** Vertical jump (animation `Jump`).
- [ ] **Dash:** A quick horizontal boost (animation `Dash`).

#### Parkour (Advanced Movement)
- [ ] **Wall Contact:** Detect collision with walls (animation `Wall Contact`).
- [ ] **Wall Slide:** Slide down a wall (animation `Wall Slide`).
- [ ] **Wall Jump:** Jump off a wall (animation `Wall Jump`).
- [ ] **Climbing:** Climb designated surfaces (animation `Climbing`).

#### Combat
- [ ] **Basic Attack (Combo):** A 3-hit attack sequence (animations `Attack 1`, `Attack 2`, `Attack 3`).
- [ ] **Air Attack:** Attack while in the air (animation `Air Attack`).
- [ ] **Block/Defend:** Reduce or nullify damage (animation `Defend`).
- [ ] **Throw:** Throw a projectile (e.g., kunai) (animation `Throw`).
- [ ] **Special Attack:** A high-power attack with a *cooldown* (animation `Special Attack`).

#### Player States
- [ ] **Hurt:** React to being hit (animation `Hurt`).
- [ ] **Healing:** Recover health (animation `Healing`).
- [ ] **Death:** Die when health reaches 0 (animation `Death`).

#### System & World
- [ ] **Enemies:** At least one basic enemy type with simple AI (patrol, attack).
- [ ] **Final Boss:** A unique enemy with multiple phases or special attacks.
- [ ] **Physics:** Gravity, collisions with platforms (ground, walls).
- [ ] **UI (Interface):** Display the player's health bar.
- [ ] **Game State:** Clear transitions between "Main Menu," "Playing," "Pause," and "Game Over."

### 3.2. Non-Functional Requirements

- [ ] **Performance:** The game must run at a stable minimum of 60 FPS.
- [ ] **Code:** The code must be modular, readable, and maintainable.
- [ ] **Controls:** Responsive controls (keyboard).
- [ ] **Portability:** The game must run on Windows, macOS, and Linux (a benefit of Pygame).

## 4. Software Architecture

### 4.1. Design Pattern

An **Object-Oriented Programming (OOP)** design will be used, following the **Separation of Concerns (SoC)** principle. Game logic, rendering, and event handling will be in distinct classes.

### 4.2. Main Components (Classes)

* **`main.py`**: Entry point. Initializes Pygame and the main `Game` class.
* **`config.py`**: Stores global constants (FPS, SCREEN_SIZE, COLORS, asset paths).
* **`src/game.py`**:
    * **`Game` Class**: Manages the main game loop, handles the overall game state machine (Menu, Playing, Pause), and orchestrates updates and rendering.
* **`src/player.py`**:
    * **`Player` Class**: Controls the samurai. Manages:
        * User input.
        * Physics (movement, gravity, collisions).
        * An internal **State Machine** to manage its current state (e.g., `idle`, `running`, `attacking`, `wall_sliding`).
        * Animation management and updates based on the current state.
* **`src/entities.py`**:
    * **`Enemy` Class**: Base class for enemies.
    * **`Boss` Class**: Inherits from `Enemy`, with complex AI and attack logic.
* **`src/level.py`**:
    * **`Level` Class**: Loads and renders the level map (platforms, background) from a file (e.g., Tiled).
* **`src/ui.py`**:
    * **`UI` Class**: Draws UI elements to the screen (health bar, etc.).

### 4.3. Directory Structure

```
The-Last-Samurai/
│
├── main.py             # Entry point
├── config.py           # Game constants
├── requirements.txt    # Dependencies (pygame)
│
├── assets/             # Game resources
│   ├── sprites/
│   │   ├── player/     # Player animations (idle.png, run.png...)
│   │   └── enemies/
│   ├── sfx/            # Sound effects
│   ├── music/          # Background music
│   └── levels/         # Level files (e.g., level_1.tmx, level_2.tmx)
│
└── src/                # Source code
    ├── __init__.py
    ├── game.py         # Game class (main loop)
    ├── player.py       # Player class
    ├── entities.py     # Enemy and Boss classes
    ├── level.py        # Class to load/manage levels
    └── ui.py           # UI class
```

## 5. Programming Best Practices

1.  **PEP 8:** The Python style guide (PEP 8) will be followed for code formatting.
2.  **OOP:** Object-oriented programming will be favored, using classes and inheritance (e.g., `Player` and `Enemy` can inherit from a base `Entity` class).
3.  **DRY (Don't Repeat Yourself):** Avoid duplicated code by creating reusable functions and methods.
4.  **Separation of Concerns:** Each class will have a single responsibility (e.g., `Player` should not draw the UI, `Game` should not handle `Player` physics).
5.  **Clean Code:**
    * Descriptive variable and function names (`def move_player(...)` instead of `def m_p(...)`).
    * Avoid unnecessary comments. The code should be self-explanatory.
    * Use Docstrings to document classes and methods.
6.  **Constant Management:** Do not use "magic numbers" or literal strings in the code. Define everything in `config.py` (e.g., `PLAYER_SPEED = 5` instead of `self.vel = 5`).
7.  **Version Control (Git):**
    * Make atomic and descriptive commits.
    * Use feature branches (`features/`) to develop new functionality.
    * Create a `.gitignore` to exclude files (`venv/`, `__pycache__/`).

## 6. Installation and Execution

1.  Clone the repository:
    ```bash
    git clone [https://github.com/Juandagarc/The-Last-Samurai](https://github.com/Juandagarc/The-Last-Samurai)
    cd The-Last-Samurai
    ```

2.  Create and activate a virtual environment:
    ```bash
    python -m venv venv
    # On Windows
    .\venv\Scripts\activate
    # On macOS/Linux
    source venv/bin/activate
    ```

3.  Install dependencies:
    ```bash
    pip install -r requirements.txt
    ```

4.  Run the game:
    ```bash
    python main.py
    ```