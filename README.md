# 🚀 Space Breaker Game

A classic arcade-style brick breaker game built with Python's Turtle graphics library. Experience the thrill of "Alien Wars" as you destroy colorful bricks with a bouncing ball!

![Space Breaker Gameplay](gameplay_screenshot.png)

## 🎮 Game Overview

Space Breaker is a modern take on the classic breakout/arkanoid game. Control your carrier (paddle) to keep the ball in play while destroying all the bricks on the screen. The game features:

- **150 randomly positioned colorful bricks** to destroy
- **3 lives** to complete the challenge
- **Dynamic ball physics** with collision detection
- **Smooth carrier movement** with keyboard controls
- **Victory and game over screens**

## 🎯 Gameplay

- **Objective**: Destroy all bricks to win the alien wars!
- **Controls**: Use Left ⬅️ and Right ➡️ arrow keys to move the carrier
- **Lives**: You start with 3 lives (shown as red circles at the top)
- **Ball Physics**: The ball bounces off walls, bricks, and your carrier
- **Winning**: Clear all bricks to see the victory message
- **Losing**: Game ends when you lose all 3 lives

## 🏗️ Code Structure

The game is built using object-oriented programming with the following components:

### Core Files

- **`main.py`** - Main game loop and initialization
- **`ball.py`** - Ball class with movement and collision logic
- **`carrier.py`** - Player-controlled paddle/carrier
- **`bricks.py`** - Destructible brick objects
- **`life.py`** - Life indicator system

### Classes Overview

#### `Ball` Class (`ball.py`)
- Handles ball movement with `x_move` and `y_move` velocity
- Collision detection methods: `bounce_x()`, `bounce_y()`
- Reset functionality for new lives

#### `Carrier` Class (`carrier.py`)
- Player-controlled paddle at the bottom
- Boundary-aware movement (stays within screen limits)
- Rectangular shape stretched horizontally for better gameplay

#### `Brick` Class (`bricks.py`)
- Randomly colored bricks (magenta, red, blue, orange, yellow)
- `crush()` method handles destruction animation
- Rectangular bricks positioned randomly on the screen

#### `Life` Class (`life.py`)
- Visual life indicators (red circles)
- `remove()` method for losing lives

## 🚀 Getting Started

### Prerequisites
- Python 3.6 or higher
- Turtle graphics library (included with Python)

### Installation & Running

1. **Clone or download** the game files
2. **Navigate** to the game directory:
   ```bash
   cd space_breaker_game
   ```
3. **Run the game**:
   ```bash
   python main.py
   ```

## 🎮 Game Features

### Visual Elements
- **Bright green background** (`#04ff56`)
- **White bouncing ball**
- **Dark gray carrier** (`#333333`)
- **Colorful bricks** in 5 different colors
- **Red life indicators**
- **Game boundary** drawn with turtle graphics

### Game Mechanics
- **Collision Detection**: Ball bounces off walls, carrier, and bricks
- **Random Brick Placement**: 150 bricks randomly positioned for unique gameplay
- **Life System**: Lose a life when ball goes below the carrier
- **Progressive Difficulty**: Game gets easier as bricks are destroyed
- **Countdown Timer**: 3-second countdown before game starts

### Screen Layout
- **Game Area**: 400x500 pixel screen
- **Brick Area**: Upper portion with randomly placed colorful bricks
- **Play Area**: Middle section where ball bounces
- **Carrier Area**: Bottom section with player-controlled paddle
- **Life Display**: Top area showing remaining lives

## 🎯 Game Flow

1. **Welcome Screen**: Displays game title and instructions
2. **Countdown**: 3-second countdown with basketball emoji
3. **Gameplay**: Active game with ball movement and collision detection
4. **Life Loss**: Ball goes below carrier, lose a life and reset
5. **Victory**: All bricks destroyed - "Congratulations" message
6. **Game Over**: All lives lost - "Game Over" message

## 🔧 Technical Details

- **Graphics Engine**: Python Turtle Graphics
- **Game Loop**: Continuous while loop with screen updates
- **Input Handling**: Keyboard event listeners for arrow keys
- **Collision System**: Distance-based collision detection
- **Animation**: 60+ FPS with 0.01-second sleep intervals

## 🎨 Customization Ideas

Want to modify the game? Here are some ideas:

- **Difficulty Levels**: Adjust ball speed or brick count
- **Power-ups**: Add special bricks with bonus effects
- **Sound Effects**: Add audio feedback for collisions
- **Better Graphics**: Replace turtle shapes with custom images
- **Scoring System**: Add points for different colored bricks
- **Multiple Balls**: Release multiple balls simultaneously

## 📁 Project Structure

```
space_breaker_game/
├── main.py              # Main game loop
├── ball.py              # Ball physics and movement
├── carrier.py           # Player paddle controller
├── bricks.py           # Destructible brick objects
├── life.py             # Life indicator system
├── gameplay_screenshot.png  # Game screenshot
├── .gitignore          # Git ignore file
└── README.md           # This file
```

## 🐛 Known Issues

- Ball speed is constant (no acceleration)
- Brick collision might occasionally miss at high speeds
- No pause functionality during gameplay

## 🤝 Contributing

Feel free to fork this project and submit pull requests for improvements!

## 📝 License

This project is open source and available under the MIT License.

---

**Enjoy playing Space Breaker and good luck winning the Alien Wars! 🛸👾**
