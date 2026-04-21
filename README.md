# 🐍 Java Snake Game

A classic Snake game built with Java Swing. Navigate the snake, eat apples to grow, and try to achieve the highest score without crashing!

![Snake Game Screenshot](snake.png)

## 🎮 Features

- **Classic Gameplay** — Control a snake that grows longer as it eats apples
- **Score Tracking** — Earn 1 point for each apple collected
- **Game Over Screen** — Displays your final score when the game ends
- **Instant Restart** — Press **SPACE** to play again after game over
- **Smooth Controls** — Responsive arrow key movement with collision prevention

## 🕹️ How to Play

| Key | Action |
|-----|--------|
| ⬆️ Arrow Up | Move Up |
| ⬇️ Arrow Down | Move Down |
| ⬅️ Arrow Left | Move Left |
| ➡️ Arrow Right | Move Right |
| **SPACE** | Restart (after Game Over) |

### Rules
- Eat the **red apples** to grow and increase your score
- Avoid hitting the **walls** or your **own body**
- The snake cannot reverse direction (e.g., can't go left if moving right)

## 🛠️ Tech Stack

- **Language:** Java
- **GUI Framework:** Java Swing (`JFrame`, `JPanel`)
- **Graphics:** Custom PNG sprites for snake head, body, and apple

## 📁 Project Structure

```
Java-Snake-Game/
├── src/
│   ├── com/zetcode/
│   │   ├── Snake.java        # Main entry point (JFrame window)
│   │   └── Board.java        # Game logic, rendering & controls
│   └── resources/
│       ├── apple.png          # Apple sprite
│       ├── dot.png            # Snake body sprite
│       └── head.png           # Snake head sprite
├── snake.png                  # Game screenshot
├── .gitignore
├── LICENSE
└── README.md
```

## 🚀 Getting Started

### Prerequisites
- Java JDK 8 or higher

### Compile & Run

```bash
# Clone the repository
git clone https://github.com/Mansee0106/Java_snake_game.git
cd Java_snake_game

# Compile
javac -d . src/com/zetcode/Board.java src/com/zetcode/Snake.java

# Run
java com.zetcode.Snake
```

## 📐 Game Configuration

| Parameter | Value | Description |
|-----------|-------|-------------|
| Board Size | 300 × 300 px | Game area dimensions |
| Grid Cell | 10 × 10 px | Size of each grid unit |
| Grid | 30 × 30 cells | Total playable grid |
| Game Speed | 140 ms | Tick interval between moves |
| Starting Length | 3 segments | Initial snake size |

## 📄 License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- Original tutorial: [ZetCode - Java Snake Game](https://zetcode.com/javagames/snake/)
