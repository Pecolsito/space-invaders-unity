# 👾 Space Invaders · Unity

A remake of the arcade classic made with **Unity 6** and **C#**, built as a team project during the 2nd year of
my **DAM** degree.

> **Team project:** built by a team of 3 classmates, all of us working across every part of the game.

## Features

- **Player ship** with movement and shooting
- **Invader grid** that moves, speeds up and drops down as it loses ships, with animated sprites
- **Mystery ship** crossing the top of the screen for bonus points
- **Destructible bunkers** that take damage from lasers, missiles and invaders
- **Power-ups** dropped by invaders: an extra life and bunker repair
- **Game manager** (singleton) with score, lives, victory and game-over screens

## Tech stack

`Unity 6 (6000.2)` · `C#` · `Universal Render Pipeline` · `Input System` · `TextMeshPro` · `2D physics and triggers`

## Scripts

| Script | What it does |
| --- | --- |
| `Player.cs` | Movement and shooting |
| `Invaders.cs` · `Invader.cs` | Grid movement, speed and invader animation/drops |
| `MysteryShip.cs` | Bonus ship |
| `Bunker.cs` | Bunker health and collisions |
| `Projectile.cs` | Lasers and missiles |
| `PoweUp.cs` | Power-up behaviour |
| `GameManager.cs` | Score, lives and game states |

## Run it

Open the folder with **Unity Hub** (Unity 6000.2.7f2 or later) and play `Assets/Scenes/SampleScene.unity`.

---

*Fan-made student project for learning purposes. Space Invaders is a trademark of Taito.*
