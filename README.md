# Towers+

**The Tower of Hanoi, plus puzzles, variants and speedruns.** A mobile-first browser game in a single HTML file, with touch and keyboard controls and no build step.

## Modes

- **Guide:** a path for new players, shown on a first visit and at `#welcome`. A coached 3-disk lesson, then Classic, then (optionally) the advanced modes: Colour Clash, Flip, Clash × Flip and Best move (with a no-clock practice round). It ends with the Daily puzzle as a send-off. The first game of each new rule has training wheels (the green outline that shows the quickest move), then the same game again without them. Players pick Relaxed (fewest moves) or Race (speedruns) once. The Guide button in the menu shows a dot while advanced stops are untried.

- **Menu:** pick a game (Classic, Colour Clash, Flip, Clash × Flip, or More for Neighbours and One-way), then how to play it: Free play, Puzzles or Best move. The Speedrun switch is remembered. Choosing a game opens a short popup that can jump into that part of the guide; tick "Don't show this again" to hide it (Rules has a button to bring hidden popups back).
- **Daily puzzle:** one scrambled position per calendar day (250–500 moves, sometimes with a variant rule, including Clash × Flip), played for fewest moves or as a speedrun. Links like `#daily-speed` open the player's own *today* puzzle in that mode. The date comes from the player's device, never the link, so links can't unlock future puzzles.
- **Levels:** 3 to 16 disks, with stars for solving in the fewest moves.
- **Puzzles:** 9 scrambled starting positions per disk count, each with an exact par. Play them with any rules: Classic, Neighbours, One-way, Colour Clash, Flip or Clash × Flip (in the flip games some disks start upside down).
- **Variants:** extra rules that make the classic game harder:
  - *Neighbours only:* disks move only between adjacent rods.
  - *One-way:* disks only travel clockwise.
  - *Colour Clash:* a disk may never land on one of its own colour.
  - *Flip:* every move turns the disk over, and every disk must finish the right way up.
  - *Clash × Flip:* Flip and Colour Clash at once.
  - *Mystery (experimental, under More):* every disk looks the same size and the tower starts in a random order. Sizes are hidden; a disk only fits on a bigger one, so you find out by trying. Each game deals a new tower; instead of a fixed par it gets a target range (from a simulated player who can't see the sizes either), and sizes are revealed at the end. Speedruns deal a new tower at every level. Two crossovers: Mystery × Clash (every disk also has a secret Clash colour) and Mystery × Flip (up to 6 disks).
- **Best move:** 10 positions; make the single best move in each. Works with every rule, the flip games included (up to 8 disks).
- **Speedrun:** a switch that turns any of the above into a timed run, with records and split times.
- **Christmas trees (temporary):** a festive look you switch on in Rules. Each tower becomes a Christmas tree: green tiers with baubles, a gold star on the smallest disk, candy-cane rods, a snowdrift base and falling snow. Colour Clash games keep their red, green and blue disks so the rule still reads. Everything for it is marked `XMAS` in `index.html`, so it can be taken out in one go.

Also: an exact solver with a step-by-step solution player, shareable scores, and portrait and landscape layouts.

## Links

Every game has its own link, so you can send someone straight to it (add `-speed` for the speedrun version):

| Link | Opens |
|---|---|
| `#level-7` / `#level-7-speed` | 7 disks / speedrun from 3 to 7 disks |
| `#puzzle-5-3` / `#puzzle-5-3-speed` | 5-disk puzzle #3, for fewest moves / as a speedrun |
| `#puzzle-flip-5-3` (+ `-speed`) | 5-disk Flip puzzle #3 (also `neighbours`, `oneway`, `colours`) |
| `#neighbours-6`, `#oneway-6`, `#colours-6`, `#flip-6`, `#flipcolours-6` (+ `-speed`) | that variant at 6 disks / speedrun from 3 to 6 disks |
| `#daily-moves` / `#daily-speed` | today's daily puzzle |
| `#welcome` | the guide for new players |
| `#christmas` | switches the Christmas tree look on (temporary) |
| `#learn` / `#learn-4` / `#best-practice` | the coached first game (3 or 4 disks) / a Best move practice round |

## Keyboard

`1` `2` `3` or `←` `→` + `Space` to move disks · `U` undo · `R` restart · `L` menu · `S` toggles speedrun and `D` opens the daily puzzle in the menu.

## Install on your phone

Open the site in Safari on iPhone (or Chrome on Android), tap **Share → Add to Home Screen**, and Towers+ gets its own icon and opens full screen like an app. It also works offline once it has been opened.

## Play locally

Open `index.html` in a browser. Scores are saved in the browser's local storage.

## Deploy

GitHub Pages serves the site from the `main` branch root. To update it, replace `index.html` and push.
