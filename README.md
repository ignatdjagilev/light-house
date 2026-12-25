# Light House

A turn-based tactics game on a hex board. You defend a lighthouse: gather fuel by day, keep enemies in the light by night. Survive 3 nights to win.

Made with Blueprints in Unreal Engine 5.9.

![Night: enemies closing in on the lighthouse](docs/screenshots/night.png)

## How to play

A game lasts 18 turns: three turns of day, three turns of night, three times over. If the lighthouse's health (10) drops to zero, you lose.

- **Light.** The lighthouse lights the tiles around it, and its beam reaches the edge of the board. Enemies are visible only in the light, and only there can you attack them. Most enemies also burn in the light, losing 1 health per turn.
- **Fuel.** The beam uses 1 per turn while it is on, and night uses 1 more. Without fuel the beam goes out, and at night the circle of light shrinks.
- **Squads.** Each squad can move once and attack once per turn. To pick up fuel (+3), move onto its tile.

| Day | Squad selected |
| --- | --- |
| ![Day: gathering fuel](docs/screenshots/day.png) | ![Tiles the squad can move to](docs/screenshots/select.png) |

Tiles the squad can move to are highlighted in blue, and enemies within its reach are marked in red.

### Squads

| Squad | Health | Move | Damage | Range | Cost |
| --- | --- | --- | --- | --- | --- |
| Watchman | 6 | 2 | 3 | 1 | 8 |
| Marksman | 4 | 1 | 2 | 3 | 8 |
| Runner | 4 | 4 | 1 | 1 | 5 |

You can have at most 6 squads at a time. A hired squad can act from the next turn.

### Enemies

| Enemy | Health | Steps in the dark / in the light | Damage to squad / lighthouse | Burns in the light |
| --- | --- | --- | --- | --- |
| Shadow | 4 | 2 / 1 | 2 / 1 | yes |
| Moth | 2 | 3 / 3 | 1 / 1 | yes |
| Shellback | 8 | 1 / 1 | 3 / 2 | no |

## Controls

| Key | Action |
| --- | --- |
| Left mouse button | Select a squad, move it or attack |
| Q / E | Rotate the beam |
| F | Turn the beam on or off |
| H | Heal the selected squad by 3 instead of attacking (3 fuel) |
| G | Place a lantern on the squad's tile (5 fuel) |
| 1 / 2 / 3 | Hire a watchman, marksman or runner |
| Space | End turn |
| R | Restart |

A lantern lights its own tile and the adjacent ones until an enemy steps on it.

## Running the project

You need Unreal Engine 5.9 and [Git LFS](https://git-lfs.com): without it, placeholder files are downloaded instead of the assets.

```
git lfs install
git clone https://github.com/ignatdjagilev/light-house.git
```

Open `FilmBlank.uproject`, then the level `Content/Lighthouse/L_Lighthouse`, and press Play.

## License

[MIT](LICENSE)
