# Asteroids

A classic Asteroids arcade game remake built with Python and Pygame. Navigate your spaceship through an asteroid field, shooting and avoiding asteroids to survive as long as possible.

## About

This is a Python implementation of the classic 1979 Atari Asteroids arcade game. Control a triangular spaceship as you navigate through space, destroying asteroids while avoiding collisions. When large asteroids are destroyed, they split into smaller, faster-moving fragments, increasing the challenge.

## Features

- **Classic Asteroids Gameplay**: Faithful recreation of the original arcade experience
- **Physics-Based Movement**: Smooth rotation and momentum-based movement
- **Asteroid Splitting**: Large asteroids break into smaller, faster pieces when shot
- **Continuous Asteroid Spawning**: New asteroids spawn at regular intervals
- **Collision Detection**: Precise circle-based collision system
- **Event Logging**: Tracks game events for debugging and analytics

## Prerequisites

- Python 3.13 or higher
- pip or uv package manager

## Installation

### Option 1: Using uv (Recommended)

If you have [uv](https://github.com/astral-sh/uv) installed:

```bash
# Clone the repository
git clone https://github.com/Feranno/Asteroids.git
cd Asteroids

# Install dependencies
uv sync

# Run the game
uv run python main.py
```

### Option 2: Using pip

```bash
# Clone the repository
git clone https://github.com/Feranno/Asteroids.git
cd Asteroids

# Create a virtual environment (optional but recommended)
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install pygame==2.6.1

# Run the game
python main.py
```

### Option 3: Direct Download

1. Download the repository as a ZIP file from GitHub
2. Extract the ZIP file
3. Open a terminal in the extracted folder
4. Install pygame: `pip install pygame==2.6.1`
5. Run the game: `python main.py`

## How to Play

### Controls

- **W** - Move forward (thrust)
- **S** - Move backward
- **A** - Rotate left
- **D** - Rotate right
- **SPACEBAR** - Shoot

### Gameplay

1. Your spaceship starts in the center of the screen as a white triangle
2. Asteroids spawn from the edges of the screen and drift across
3. Use the movement controls to navigate and avoid asteroids
4. Press SPACEBAR to shoot bullets at asteroids
5. Large asteroids split into 2 smaller, faster asteroids when shot
6. The smallest asteroids are destroyed completely when shot
7. If your ship collides with an asteroid, the game ends

### Objective

Survive as long as possible by destroying asteroids and avoiding collisions. The game gradually becomes more challenging as asteroids accumulate and split into faster-moving fragments.

## Game Mechanics

### Asteroid Behavior
- **Spawn Rate**: New asteroids spawn every 0.8 seconds
- **Three Sizes**: Large (60px radius), Medium (40px radius), Small (20px radius)
- **Splitting**: When shot, large and medium asteroids split into 2 smaller pieces
- **Speed Increase**: Child asteroids move 1.2x faster than their parent

### Player Ship
- **Turn Speed**: 300 degrees per second
- **Movement Speed**: 200 pixels per second
- **Shoot Cooldown**: 0.3 seconds between shots
- **Bullet Speed**: 500 pixels per second

## Project Structure

```
Asteroids/
├── main.py              # Game entry point and main loop
├── player.py            # Player ship class and controls
├── asteroid.py          # Asteroid class and splitting logic
├── asteroidfield.py     # Asteroid spawning system
├── shot.py              # Bullet/projectile class
├── circleshape.py       # Base class for circular game objects
├── constants.py         # Game configuration and constants
├── logger.py            # Event logging system
├── game_events.jsonl    # Log file for game events
├── pyproject.toml       # Project dependencies
└── README.md            # This file
```

## Technical Details

- **Game Engine**: Pygame 2.6.1
- **Resolution**: 1280x720 pixels
- **Frame Rate**: 60 FPS
- **Collision Detection**: Circle-based collision using pygame.sprite groups
- **Event Logging**: Records gameplay events to `game_events.jsonl`

## Development

The game uses object-oriented design with sprite groups for efficient collision detection and rendering:

- **CircleShape**: Base class providing collision detection for circular objects
- **Player**: Handles ship movement, rotation, and shooting
- **Asteroid**: Manages asteroid movement and splitting behavior
- **AsteroidField**: Spawns asteroids at regular intervals from screen edges
- **Shot**: Projectile class for bullets

## Troubleshooting

**Game won't start:**
- Ensure Python 3.13+ is installed: `python --version`
- Verify pygame is installed: `pip show pygame`
- Try reinstalling pygame: `pip install --force-reinstall pygame==2.6.1`

**Game runs slowly:**
- Close other applications to free up system resources
- The game targets 60 FPS; performance issues may indicate hardware limitations

**Controls not responding:**
- Make sure the game window has focus (click on it)
- Try pressing the keys more deliberately

## Future Enhancements

Potential improvements for future versions:
- Score tracking system
- Multiple lives
- Saucer enemies (like the original game)
- Power-ups and special weapons
- High score leaderboard
- Sound effects and music
- Difficulty levels

## License

This project is for educational purposes. Feel free to modify and distribute.

## Credits

Developed by Feranno as a Python/Pygame learning project, inspired by the 1979 Atari classic Asteroids designed by Ed Logg and Lyle Rains.

## Acknowledgments

- Original Asteroids game by Atari (1979)
- Pygame community for excellent documentation
- Python community for educational resources
