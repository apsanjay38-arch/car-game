# Car Racing Game (2D)

A simple 2D car racing game built with Java Swing where you dodge obstacles and race against time.

## Features

### Core Gameplay
- **Speed Control**: Use Up/Down arrow keys to adjust your car's speed (20-80 mph)
- **Movement**: Use Left/Right arrow keys to steer your car
- **Obstacles**: Dodge colored obstacles that fall from the top
- **Timer**: Race against a 60-second timer
- **Advanced Score System**: Earn points with combo multipliers
- **Dynamic Difficulty**: Game speed increases as you progress
- **Collision Detection**: Real-time collision with particle effects

### Creative Graphics & Effects
- **3D Car Design**: Realistic car with gradient effects, rotating wheels, and headlights
- **Particle Effects**: 
  - Green particles when avoiding obstacles
  - Red explosion particles on collision
  - Realistic gravity and fade effects
- **Motion Graphics**: Speed lines that appear at high speeds
- **Professional UI**:
  - Glass-effect HUD panels
  - Color-coded speed indicator
  - Visual speedometer bar
  - Combo multiplier display
  - Real-time performance stats
- **Visual Feedback**:
  - Combo system (x2 to x5 multipliers)
  - Time color changes (green → orange → red)
  - Speed color coding
  - Wheel rotation animation
- **Enhanced Road Graphics**:
  - Gradient grass background
  - 3D road with realistic textures
  - Lane markings with dashed lines
  - Safety barriers with reflectors

## How to Play

1. Press **SPACE** to start the game
2. Use **Arrow Keys**:
   - **Left/Right**: Move your car horizontally
   - **Up**: Increase speed
   - **Down**: Decrease speed
3. Dodge the obstacles for 60 seconds
4. Get the highest score possible!

## Controls

| Key | Action |
|-----|--------|
| Space | Start the game |
| ← | Move left |
| → | Move right |
| ↑ | Increase speed |
| ↓ | Decrease speed |
| R | Restart after game over |

## Running the Game

### Using Maven

```bash
# Compile the project
mvn compile

# Run the game
mvn exec:java -Dexec.mainClass="com.carracing.CarRacingGame"
```

### Using IDE

1. Import the project into your IDE (Eclipse, IntelliJ IDEA, NetBeans)
2. Run the `CarRacingGame.java` main class

### Quick Start (Windows)

1. Compile the project (already done):
   ```bash
   javac -d bin src/main/java/com/carracing/*.java
   ```

2. Run the game:
   ```bash
   run.bat
   ```

   Or directly:
   ```bash
   java -cp bin com.carracing.CarRacingGame
   ```

### Manual Compilation

```bash
# Compile all Java files
javac -d bin src/main/java/com/carracing/*.java

# Run the game
java -cp bin com.carracing.CarRacingGame
```

## Game Mechanics

- **Speed**: Higher speed makes obstacles approach faster
- **Scoring**: 10 points for each obstacle you successfully avoid
- **Timer**: Game ends after 60 seconds or if you crash
- **Difficulty**: Obstacle spawn rate increases as your score increases
- **Road**: Stay within the road boundaries!

## Requirements

- Java 11 or higher
- Maven (optional, for build automation)

## Game Screenshots

- Start Menu: Welcome screen with instructions
- Game Screen: 3-lane road with obstacles and UI
- Game Over Screen: Final score and restart option

Enjoy the game!

