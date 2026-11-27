# Orbital-Waddle
Orbital Waddle is a rogue-style hack-and-slash being built by PG Studios, a 7-person team, using C++ and Android Studio.

I'm responsible for physics and collision for planet-rotation traversal. I'm also helping with character assets, animations and tileset drawing.

> Note: this is a showcase repo. The game's source is under DigiPen's copyright, so this page documents the design rather than the code.

## About the game
An astronaut penguin travels across rotating isometric cube-world planets to rescue a kidnapped partner. The game is still in development.

## Team: PG Studios
- Tin Yi Ting
- Pye Oo
- Pranav Balasubramaniam
- Davina Chin Xiangling
- Felicia Goh Yi Ying
- Zahra Surya
- Muhammad Putra Zulkiflee

## My work

### Physics and collision: planet-rotation traversal
- **World rotation:** when the player crosses a cube edge, the world turns smoothly so the new face becomes the ground.
- **Gravity:** gravity changes direction to match, while active enemies and projectiles stay stable during the turn.
- **Combat collision:** hits and knockback resolve without objects passing through collision boundaries.

### Art support
I'm helping with character assets, animations and tileset drawing.

## Game features
These are planned features of the team's game as a whole.

- Rogue-style hack-and-slash gameplay
- Rotating isometric cube-world planets
- Timed enemy waves

## Stack
C++ · Android Studio
