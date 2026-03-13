# BasicEndlessRunner2D

A 2D endless runner game built with Unity. The player runs across procedurally generated platforms, collecting coins, avoiding spikes and missiles, and using power-ups to survive as long as possible while racking up the highest score.

## Features

- **Procedural Platform Generation** -- Platforms of varying widths and heights are generated at runtime using an object pooling system for efficient memory usage. Multiple platform themes are available (Chocolate, Purple, Steel).
- **Player Controls** -- Space bar to jump, with double-jump support. Movement speed increases progressively as the player advances, ramping up the difficulty over time.
- **Combat System** -- A raycast-based weapon that fires on left mouse click, complete with bullet trail, muzzle flash, and impact particle effects.
- **Health System** -- The player has a health bar (100 HP). Falling off platforms, colliding with spike obstacles, and incoming missiles all deal damage. Reaching zero health triggers a death screen.
- **Scoring** -- Points accumulate passively over time and can be earned by picking up coins. High scores are persisted locally via Unity's PlayerPrefs.
- **Power-ups** -- Randomly spawned power-ups that can double the player's point earnings or activate a "safe mode" that temporarily removes spike hazards.
- **Parallax Scrolling** -- Multi-layer background scrolling with configurable parallax speed for visual depth.
- **Multiple Scenes** -- Intro, Main Menu, Character Select, Map Select, Settings, and the main Endless Runner gameplay scene.
- **UI Menus** -- Main menu, pause menu, and death/restart screen.

## Tech Stack

- **Engine:** Unity 2017.4.1f1 (LTS)
- **Language:** C#
- **Rendering:** Unity 2D (sprites, 2D physics, 2D colliders)
- **Audio:** Unity AudioSource (jump and death sound hooks present)

## Prerequisites

- Unity 2017.4.x or a compatible later version
- A code editor such as Visual Studio, Visual Studio Code, or JetBrains Rider

## Getting Started

1. Clone the repository:
   ```bash
   git clone <repository-url>
   ```
2. Open Unity Hub and click **Open** (or **Add**).
3. Navigate to the project folder:
   ```
   Version_0.0.1/BasicEndlessRuner2D
   ```
4. Unity will import assets and regenerate the Library folder. This may take a few minutes on first open.
5. Open the main gameplay scene at `Assets/Scenes/EndlessRunner.unity`, or start from `Assets/Scenes/Intro.unity` for the full menu flow.
6. Press the **Play** button in the Unity Editor to run the game.

## Controls

| Action       | Input            |
|--------------|------------------|
| Jump         | Space            |
| Double Jump  | Space (in air)   |
| Shoot        | Left Mouse Click |

## Project Structure

```
Version_0.0.1/
└── BasicEndlessRuner2D/
    ├── Assets/
    │   ├── Animations/       # Animator controllers and animation clips
    │   ├── Art/              # Sprite sheets and 2D artwork
    │   ├── Audio/            # Sound effects and music
    │   ├── ButtonsSprites/   # UI button graphics
    │   ├── Fonts/            # Custom fonts for UI text
    │   ├── Materials/        # Unity materials
    │   ├── PreFabs/          # Prefabs (platforms, player, missiles, particles, etc.)
    │   ├── Scenes/           # Unity scenes
    │   │   ├── Intro.unity
    │   │   ├── MainMenu.unity
    │   │   ├── CharactersMenu.unity
    │   │   ├── SelectMap.unity
    │   │   ├── Settings.unity
    │   │   └── EndlessRunner.unity
    │   └── Scripts/          # All C# game scripts
    │       ├── PlayerController.cs    # Movement, jumping, speed progression
    │       ├── Player.cs              # Health system and damage handling
    │       ├── GameManager.cs         # Game state, restart, and reset logic
    │       ├── ScoreManager.cs        # Score tracking and high score persistence
    │       ├── PlatformerGenerator.cs # Procedural platform, coin, spike, and power-up spawning
    │       ├── PlatformDestroyer.cs   # Destroys off-screen platforms
    │       ├── ObjectPooler.cs        # Generic object pooling system
    │       ├── CoinGenerator.cs       # Coin placement on platforms
    │       ├── PickUpPoints.cs        # Coin pickup and point award
    │       ├── Powerups.cs            # Power-up pickup behavior
    │       ├── PowerupManager.cs      # Power-up effect management (double points, safe mode)
    │       ├── Weapon.cs              # Raycast shooting with visual effects
    │       ├── MissileAttack.cs       # Missile movement and collision damage
    │       ├── MissileInstantiate.cs  # Missile spawning
    │       ├── CameraController.cs    # Camera follow logic
    │       ├── ScrollAndParallax.cs   # Parallax background scrolling
    │       ├── MoveTrail.cs           # Bullet trail movement
    │       ├── StatusIndicator.cs     # Health bar UI
    │       ├── MainMenu.cs            # Main menu logic
    │       ├── PauseMenu.cs           # Pause menu logic
    │       └── DeathMenu.cs           # Death/restart screen logic
    └── ProjectSettings/              # Unity project configuration
```

## Architecture Notes

- **Object Pooling:** Platforms, spikes, coins, and power-ups are managed through `ObjectPooler` rather than instantiated and destroyed at runtime, which reduces garbage collection overhead.
- **Progressive Difficulty:** The player's movement speed increases at configurable milestones based on distance traveled, controlled by a speed multiplier.
- **Modular Prefabs:** Multiple platform variants (Choco, Purple, Steel) are stored as prefabs and randomly selected during generation.

## Version

Current version: **0.0.1**

## License

See the repository for license information.
