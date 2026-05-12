# Craig's Trash & Lawn Day — Project Notes

## Live Site
https://mhdavids.github.io/craig-game

## Repo
https://github.com/mhdavids/craig-game.git
Local: `C:/Users/davidsm/Projects/craig-game/index.html`

## To deploy changes
```bash
cd /c/Users/davidsm/Projects/craig-game
git add index.html
git commit -m "your message here"
git push
```
GitHub Pages updates automatically within ~30 seconds of pushing.

---

## Gameplay
- Arrow keys / WASD to move Craig around the yard, road, and dump zones.
- Walk over trash bags to pick them up (max 3 at a time).
- Walk to the dumpster (right side) and press SPACE — a timing bar appears.
  Stop it in the green/yellow zone for a successful throw and bigger payouts.
- When carrying 0 bags, walk over tall grass tiles to mow them.
- Clear all bags + mow the whole lawn → round complete bonus, then next round
  spawns more bags.

## Payouts
- Mowed tile: +$1
- Throw (OK zone): +$4
- Throw (good zone): +$8
- Throw (perfect center): +$15
- Miss: $0, bag is lost
- Round bonus: $25 + ($5 × round number)

## Notes / Requested Changes
- [ ]
