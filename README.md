# 🏏 Cricket Scorer

A ball-by-ball cricket scoring app in **one HTML file**. No install, no account, no server: open `cricket-scorer.html` in any modern browser and start scoring.

Tap the runs, then tap **where the ball went on the field**. The app keeps the batting and bowling figures, partnerships, a match summary and **wagon wheels** up to date for you.

<img src="docs/screenshots/03-scoring-screen.png" alt="Scoring screen" width="820">

## What it does

- Ball-by-ball scoring with wides, no-balls, byes, leg byes, wickets, undo and strike change
- **Click-on-the-field scoring:** 22 fielding areas (Long off, Mid wkt, Slip, Third man and more), flipped for left-handers
- Players are typed once, then picked from a dropdown
- Batting and bowling figures update automatically (overs, maidens, runs, wickets, economy)
- Match **summary**: top performers and key turning points
- **Stats**: partnerships, how each batter played, runs per over
- **Wagon wheels** for each team and for every batter with more than 10 runs in one area
- Matches are saved automatically, can be resumed any time, exported, and reopened from a file

## Quick start

> **All you need is `cricket-scorer.html`.** The `docs` and `examples` folders are optional: they only hold the screenshots used in this README and a demo match.

1. Download `cricket-scorer.html`.
2. Double-click it (Chrome, Edge, Safari and Firefox all work).
3. Fill in the new-match form and start scoring.

Want to see the app with data first? (Optional) Open **Matches → Open a match file** and pick the demo file from the [`examples`](examples) folder.

---

## How to use the app

### 1. Start a new match

Enter the two team names, the overs per innings, the players per side and who bats first, then tap **Start match**.

<img src="docs/screenshots/01-new-match.png" alt="New match form" width="720">

### 2. Add the players

**Openers and opening bowler.** Type the two openers and the opening bowler, and pick right- or left-handed for each batter. A name only has to be typed once.

<img src="docs/screenshots/02-add-openers.png" alt="Adding the openers" width="720">

**Adding a new batter.** When a wicket falls, the app asks for the next batter. Type the name the first time; the app remembers it.

<img src="docs/screenshots/05-new-batter.png" alt="Adding a new batter" width="720">

**Choosing the bowler for each over.** At the end of every over, pick the next bowler from the dropdown, or type a new name. The same bowler cannot bowl two overs in a row.

<img src="docs/screenshots/06-pick-bowler.png" alt="Choosing the next bowler" width="720">

### 3. Score the runs

1. Tap the **runs** the batter took (0 to 6).
2. Tap **the area of the field** where the ball went. The ball is recorded and the strike changes on its own.

<img src="docs/screenshots/04-tap-area.png" alt="Tap the runs, then the area" width="820">

| You want to record | What to tap |
| --- | --- |
| A dot ball | **0** (no area needed) |
| Runs off the bat | The runs, then the area |
| A wide, bye or leg bye | **Wide**, **Bye** or **Leg bye** first, then the runs (no area needed) |
| A no-ball | **No ball**, then the runs off the bat, then the area |
| A mistake | **Undo** |
| Strike changed by mistake | **Swap strike** |
| End the innings early | **End innings** |

**A wicket.** Tap **Wicket**, then choose how the batter was out and the fielder (type or pick the name). For a run out, choose which batter is out.

<img src="docs/screenshots/04b-wicket.png" alt="Recording a wicket" width="720">

Bowling figures, extras, maidens, partnerships and the required run rate update after every ball.

### 4. Review the match

Four tabs sit beside the live score: **Scorecard**, **Ball by ball**, **Stats** and **Summary**.

**Summary:** top performers for each side, the best partnership, and the key turning points of the match.

<img src="docs/screenshots/07-match-summary.png" alt="Match summary" width="820">

**Stats:** partnerships, runs per over, and how each batter played (strike rate, dot-ball %, boundaries, off/straight/leg split).

<img src="docs/screenshots/08-stats-partnerships.png" alt="Match statistics" width="820">

**Wagon wheels:** one for each team, and one for every batter with more than 10 runs in a single area (that area is shaded).

- Thick red straight line: a **four**
- Thick red curved line: a **six**
- Thin black line ending in a dot: **1, 2 or 3 runs**

<img src="docs/screenshots/09-wagon-wheels.png" alt="Wagon wheels" width="820">

### 5. Save, resume and share

Every ball is saved automatically in your browser. Close the page or restart the device and the latest unfinished match opens again. The **Matches** button lists every saved match.

<img src="docs/screenshots/11-matches-list.png" alt="Saved matches" width="720">

| Button | What it does |
| --- | --- |
| **Matches** | Lists saved matches, and lets you open an earlier one |
| **Save to a folder** | (Chrome or Edge on a computer) Pick a folder once; every match is also written there as its own small `.json` file |
| **Save file** | Downloads the current match as a `cricket-scorer.<match>.json` file |
| **Open a match file** | Loads a match from a file, for example one saved on another device |
| **Export** | Shows the summary, scorecard and stats as text you can copy or download |

Browser storage can be cleared by the browser, so use **Save file** or **Save to a folder** for matches you want to keep.

### 6. Start another match

Tap **New match**. The app warns you before anything is cleared and lets you save a copy first.

<img src="docs/screenshots/10-new-match-confirm.png" alt="New match confirmation" width="720">

Nothing is cleared until you press **Yes, clear this match and start new**.

---

## Demo match

The optional [`examples`](examples) folder holds a simulated 6-over match, **WorldLegendsIX v NewgenIX**, so you can explore the summary, stats and wagon wheels without scoring anything.

> The scores in the demo are **made up for illustration**. Player names are used only as labels in a fictional example.

## Notes

- Everything runs in your browser. Match data stays on your device unless you save or share a file.
- Not included yet: retired batters, penalty runs, free hits and changing the bowler mid-over.
- It is a single HTML file with plain JavaScript and no dependencies, so it is easy to read, copy and change.

## Author

Built by **Abhishek VCP**

[GitHub](https://github.com/abhishekvcp) · [YouTube](https://www.youtube.com/@abhichelsea) · [Instagram](https://www.instagram.com/abhivcp1)
