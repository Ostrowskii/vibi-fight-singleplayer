# Vibi Fight

A turn-based tactical combat game for the browser, written mainly in [Bend](https://github.com/HigherOrderCO/Bend).

**[Play it here](https://ostrowskii.github.io/vibi-fight-singleplayer/)** (interface partly in Portuguese)

![Campaign city, with shops, inventory and equipped skills](assets/readme/campaign.png)

## The game

- **Campaign:** 12 levels, with gold, armor and new skills to buy in the city. Levels 4, 8 and 12 are elimination rounds.
- **Test area:** choose up to 3 skills for you and for the bot, and fight.
- **34 skills** in three classes: melee, ranged and mage. Each one hits a different pattern of tiles, and some add fire, ice or a hook.

![Combat grid, with the player, a bot and the equipped skills](assets/readme/combat.png)

## Controls

| Key | Action |
| --- | --- |
| `W` `A` `S` `D` or arrows | Queue up to 2 moves |
| `1` `2` `3` | Aim a skill |
| `Space` | Confirm the turn |
| `Esc` | Undo the last decision |
| `Enter` | Resolve the round |

## How it is built

- **Game state and rules** are written in Bend, with typed states and events.
- **Python scripts** patch the generated pages, build the skill icons and generate the skill data used by the bot.
- **Balancing:** `scripts/skill_matchups_runner.py` runs skills against each other and records wins, draws and losses.
- **Deploy:** GitHub Actions publishes every push to `main` on GitHub Pages.

## Run locally

The built pages are in the repository, so any static server works:

```bash
git clone https://github.com/Ostrowskii/vibi-fight-singleplayer.git
cd vibi-fight-singleplayer
python3 -m http.server 8000
```

Then open http://localhost:8000.
