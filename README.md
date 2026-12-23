# Tower Assault

A 3D tower defence game built in Unity and C# for a university project at UEA. The enemies shoot back, so you have to keep your towers alive as well as stop enemies reaching the end of the path.

<!-- Add a screenshot or GIF of a level here. Drag the image into GitHub's editor and it will insert the link. -->

## Gameplay

- Start with $500 and 20 lives. Each enemy that reaches the end costs a life.
- Click an empty tile to build a tower, or click a tower to upgrade it.
- Killing enemies earns money, and finishing a level gives a $400 bonus.
- Clear every wave across three levels to win.

### Towers

Each tower has two upgrade paths with three upgrades each. Your first upgrade locks that tower into its path.

| Tower | Cost | Role | Path A | Path B |
| --- | --- | --- | --- | --- |
| Basic | $50 | High damage, short range | Precision Blaster: range and damage | Self Sufficient: self-repair and damage |
| Rapid | $75 | Low damage, very fast fire rate | Bulky Sprayer: health, self-repair and damage | Glass Shooter: fire rate and damage |
| Rocket | $100 | Long range, splash damage | Super Rockets: damage and range | Better Logistics: fire rate and self-repair |

### Enemies

| Enemy | Health | Behaviour |
| --- | --- | --- |
| Minion | 60 | Fast and weak, comes in groups |
| Rogue | 100 | Quick, with a high rate of fire |
| Mage | 120 | Hits towers hard from long range |
| Warrior | 250 | Slow, and taunts towers into targeting it first |

## How to run

You need **Unity 6 (6000.3.7f1)**, which you can install through Unity Hub.

1. Clone the repo:
   ```
   git clone https://github.com/Simon-E-H/Tower-Assault.git
   ```
2. In Unity Hub, choose **Add project from disk** and select the `Tower Defence` folder inside the repo.
3. Open `Assets/StartScreen.unity`.
4. Press **Play**.

## How it works

Towers, enemies, waves, levels and upgrade paths are all ScriptableObjects, so they can be added or rebalanced in the Unity editor without changing code.

| Script | Responsibility |
| --- | --- |
| `WaveSpawner.cs` | Runs the waves and moves between levels |
| `Turret.cs` | Targeting, shooting, health and upgrades |
| `Enemy.cs` | Following the path and attacking towers |
| `BuildManager.cs` | Building towers and opening the menus |
| `PlayerStats.cs` | Money, lives and game over |

The scripts are in `Tower Defence/Assets/Scripts`, and the balance data is in `Tower Defence/Assets/DataStructs`.
