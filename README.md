# Brick Breaker Game

A desktop Brick Breaker game built with **Java Swing**. Move the paddle to keep the ball in play, break bricks to earn points, and advance through increasingly challenging levels.

## Screenshot

![Brick Breaker gameplay](BrickBreakerGame/Screenshots/Screenshot%202026-11-28%20230524.png)

## Features

- Keyboard-controlled paddle and ball launch
- Ball collisions with walls, the paddle, and bricks
- Score tracking and three lives
- Multiple levels with increasing ball speed
- Game-over display

## Technologies

- Java
- Java Swing (`JFrame`, `JPanel`, `Timer`)
- Java 2D Graphics
- Keyboard event handling

## Run the game

**Requirements:** A Java Development Kit (JDK) and a Java IDE. For VS Code, install the **Extension Pack for Java**.

1. Clone the repository:

   ```bash
   git clone https://github.com/BeingBornn/Brick-Breaker-Game.git
   ```

2. In VS Code, open the inner **`BrickBreakerGame`** folder.
3. Open **`src/view/GameView.java`**.
4. Click **Run** above the `main` method.

The entry point is `view.GameView`.

## Controls

| Key | Action |
| --- | --- |
| Left arrow | Move paddle left |
| Right arrow | Move paddle right |
| Up arrow | Release the ball |

The game ends when all three lives have been lost.

## Project structure

The source code is organized into **model**, **view**, and **controller** packages to separate game objects, rendering, and game logic.

```text
BrickBreakerGame/
└── src/
    ├── model/
    ├── view/
    └── controller/
```

### Class responsibilities

- **`view/GameView.java`** — Application entry point. Extends `JFrame`, configures the fixed-size game window (1024 × 768), creates the `GamePanel`, and makes the window visible.
- **`view/GamePanel.java`** — Initializes the game objects, handles rendering, and connects keyboard input and game controllers.
- **`model/Ball.java`** — Represents the game ball, manages its position and velocity, and provides methods for movement, direction reversal, and position resetting.
- **`model/Paddle.java`** — Represents the player-controlled paddle, manages horizontal movement and speed, and keeps the paddle within the game boundaries.
- **`model/Brick.java`** — Represents an individual brick, storing its position, dimensions, score value, and whether it still exists.
- **`model/BrickManager.java`** — Creates and manages the brick grid, calculating each brick's position and score based on its row and column.
- **`controller/InputHandler.java`** — Handles keyboard input for paddle movement and ball release, tracking held arrow keys to manage direction changes smoothly.
- **`controller/CollisionController.java`** — Detects ball-brick collisions, destroys hit bricks, updates the score, and determines the ball's bounce direction based on the overlap between objects.
- **`controller/GameController.java`** — Manages the main game loop using a Swing Timer, coordinates movement and collisions, tracks lives and scores, and handles ball release, game over, and level progression.
