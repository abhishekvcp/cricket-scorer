# 🏏 Cricket Scorer

A ball-by-ball cricket scoring app in **one HTML file**. No install, no account, no server, free to use. Open it in any modern browser and start scoring.

**Try it now:** <https://abhishekvcp.github.io/cricket-scorer/cricket-scorer.html>

Tap the runs, then tap **where the ball went on the field**. The app keeps the live score, batting and bowling figures, partnerships, a match summary and **wagon wheels** up to date for you.

<img src="docs/screenshots/03-scoring-screen.png" alt="Scoring screen" width="820">

## Built for real club and street cricket

Real matches do not follow a plan, so the app does not ask for one.

- **Start without knowing the teams.** Enter only the two team names. Add players as they arrive, type a name when a batter or bowler walks in, or pick **Name later** and fix it afterwards.
- **Pick the overs at the start** (20 by default, any number such as 5, 7 or 13). It is a plan, not a limit: change it with **✎ Overs** during the first innings, or tap **End innings** whenever you decide. Each innings ends by itself when the planned overs are bowled.
- **Par score in the second innings** (DLS style). A **Par** pill in the green score box shows the par score for this ball and wickets, and how far ahead or behind you are. If play stops early, choose **Decide by par score** to get a result.
- **Any number of players.** Six against seven? Someone joins halfway? No problem. When no batters are left, tap **No more batters: end innings**.
- **Live score box** with score, overs, run rate and extras, plus the **last 12 balls** at a glance. In a chase it shows the target and the runs still needed.
- **Fix wrong names any time.** One tap on **✎ Rename** corrects a player or team everywhere: scorecard, ball by ball, wicket details and stats.
- **Built for scoring with one hand.** On a phone the run buttons and the field sit together, so you can score a ball without scrolling.
- **Hand the scoring to another phone** in the middle of a match, and carry on from the same ball.
- **Wagon wheels** for each team and for the top batters, a **Man of the Match** points table, partnership bars and worm charts.
- **Download the whole match report as a PDF** to keep or share outside the app.
- **Works offline and stays private.** Everything runs in your browser. Nothing is uploaded.

## Quick start

> **All you need is `cricket-scorer.html`.** The `docs` and `examples` folders only hold the screenshots used in this README and a demo match.

1. Open the [live app](https://abhishekvcp.github.io/cricket-scorer/cricket-scorer.html), or download `cricket-scorer.html` and double-click it (Chrome, Edge, Safari and Firefox all work).
2. Type the two team names and tap **Start match**.
3. Start scoring.

On first visit the app opens a **sample match** (a 20-over game with a full summary) so you can see what the finished reports look like. Tap **Start my own match** when you are ready. You can reopen the sample any time from **☰ Manage matches → Saved matches → View sample match**.

---

## How to use the app

### 1. Start a new match

Type the **first batting team** and the **second batting team**, choose the **overs per innings** (20 by default), then tap **Start match**. There is no squad size to set: add players as they arrive. **✕ Cancel** takes you back to the match you were scoring.

<img src="docs/screenshots/01-new-match.png" alt="New match form" width="720">

### 2. Add the players as you go

**Openers and opening bowler.** Pick a name from the list, type a new one (a name only has to be typed once), or choose **Name later** if you do not know it yet. Choose right- or left-handed for each batter.

<img src="docs/screenshots/02-add-openers.png" alt="Adding the openers, with Name later chosen for one batter" width="720">

**Adding a new batter.** When a wicket falls, the app asks for the next batter. If nobody is left to bat, tap **No more batters: end innings**.

<img src="docs/screenshots/05-new-batter.png" alt="Adding a new batter, with the No more batters button" width="720">

**Choosing the bowler for each over.** At the end of every over, pick the next bowler or type a new name. The same bowler cannot bowl two overs in a row.

<img src="docs/screenshots/06-pick-bowler.png" alt="Choosing the next bowler" width="720">

### 3. Score the runs

1. Tap the **runs** the batter took (0 to 6).
2. Tap **the area of the field** where the ball went. The ball is recorded and the strike changes on its own.

<img src="docs/screenshots/04-tap-area.png" alt="Tap the runs, then the area" width="820">

| You want to record | What to tap |
| --- | --- |
| A dot ball | **0** (no area needed) |
| Runs off the bat | The runs, then the area |
| A wide, bye or leg bye | **Wide**, **Bye** or **Leg bye** first, then the runs, then the area where they were run |
| A no-ball | **No ball**, then the runs off the bat, then the area |
| A mistake | **↶ Undo** |
| Strike changed by mistake | **⇄ Swap strike** |
| A wrong player name | **✎ Rename** |
| Stop the innings now | **End innings** (or **End match** in the second innings) |
| Change the planned overs | **✎ Overs** (first innings) |

**A wicket.** Tap **Wicket**, then choose how the batter was out and the fielder. For a run out, choose which batter is out and who threw and who collected the ball.

<img src="docs/screenshots/04b-wicket.png" alt="Recording a wicket" width="720">

### 4. The live score box and the last 12 balls

The green box always shows the score, overs (for example 3.5 / 20), run rate and extras. In the second innings it also shows the **Par** pill, for example **Par 10 · 4 ahead**. The pill turns yellow when you are behind par. Under the box, the **last 12 balls** run from the oldest on the left to the latest on the right, with a marker at every new over. Wides and no-balls get their own chip, wickets are red and boundaries are green.

<img src="docs/screenshots/13-live-score-mobile.png" alt="Live score box and last 12 balls on a phone" width="360">

### 5. Scoring on a phone

The layout is arranged so that scoring needs the least movement. The green score box is on top, then the run buttons and the action buttons (Wicket, Swap strike, Undo, End innings), then the field. The last 12 balls, the batter and bowler tables and the tabs come below the field.

<img src="docs/screenshots/20-phone-scoring.png" alt="Phone layout: score box, run buttons and field together" width="360">

### 6. End the first innings at any time

Tap **End innings** and confirm. The app goes straight to the second innings, with the target set from the score as it stands, whether that is 6.5 overs or 20. If the first innings stops early, both teams bat the same number of overs. The second innings can also be finished at any moment with **End match**. If the chase is still on, choose **Decide by par score** (the DLS style result) or **Decide by runs only**.

<img src="docs/screenshots/07b-second-innings-openers.png" alt="Second innings starts straight away" width="720">

During the chase the score box shows the target, the runs still needed and the par score.

<img src="docs/screenshots/03b-chase.png" alt="The chase, with the target line" width="820">

### 7. Fix a wrong name

Recorded the wrong name, or learnt it a few minutes later? Tap **✎ Rename**, pick the player (or a team) and type the correct name. It changes everywhere, including past balls, wicket descriptions, stats and the undo history. A name already used in the same team is refused.

<img src="docs/screenshots/12-rename.png" alt="Renaming a player" width="720">

### 8. Review the match

Four tabs sit beside the live score: **Scorecard**, **Ball by ball**, **Stats** and **Summary**.

**Summary:** Man of the Match, top performers for each side, key turning points and wagon wheels for the best batters.

<img src="docs/screenshots/07-match-summary.png" alt="Match summary" width="820">

**Stats:** runs per over, partnership bars with both batters' names inside their coloured segments, and how each batter played (strike rate, dot-ball %, boundaries, off/straight/leg split).

<img src="docs/screenshots/08-stats-partnerships.png" alt="Match statistics" width="820">

**Wagon wheels:** one for each team and for the top batters.

- Thick red straight line: a **four**
- Thick red curved line: a **six**
- Thin black line ending in a dot: **1, 2 or 3 runs**

<img src="docs/screenshots/09-wagon-wheels.png" alt="Wagon wheels" width="820">

**Worm charts:** the runs of each innings over by over, with every wicket marked: the batter out, their score and the bowler.

<img src="docs/screenshots/09b-worm-charts.png" alt="Worm charts" width="820">

### 9. Share the report and download a PDF

All the match actions are in one place: tap **☰ Manage matches** at the top. The menu has a **✕ Close** button and a **← Back to scoring** button, so nothing changes by accident.

<img src="docs/screenshots/18b-manage-menu-mobile.png" alt="Manage matches menu" width="360">

**📤 Share report** gives a short text report you can copy, download as text or send on WhatsApp.

<img src="docs/screenshots/15-share-report.png" alt="Share report" width="720">

Inside it, **📄 Download PDF** makes a report with every tab: summary, scorecard, ball by ball for both innings, and stats with the charts. The app shows the steps for your device (Chrome and Edge, Android, iPhone and iPad, Mac Safari). In short, tap **Open print dialog**, then choose **Save as PDF**.

<img src="docs/screenshots/16-pdf-help.png" alt="PDF instructions" width="720">

<img src="docs/screenshots/17-pdf-report.png" alt="Pages of the PDF report" width="900">

### 10. Hand over scoring to another phone

Need someone else to take over, or your battery is low? Tap **☰ Manage matches → 📲 Hand over scoring to another phone** and follow the steps.

1. On the first phone, finish the current ball and tap **Send match file**. Choose WhatsApp, AirDrop, email or Drive (if the phone cannot share it, the file is downloaded instead).
2. On the second phone, open the app, then tap **☰ Manage matches → 📂 Load match from file** (on the home page: **📂 Load match from file**) and choose the file you received.
3. Carry on scoring from the same ball. Score on the new phone only; the first phone does not update from it.

<img src="docs/screenshots/14-hand-over-mobile.png" alt="Hand over scoring to another phone" width="360">

### 11. Save, resume and keep your matches

Every ball is saved automatically in your browser. Close the page or restart the phone and the match opens again from the last ball, if you open the app from the same address. **Saved matches** lists every saved match, shows unfinished ones first with a red **LIVE** tag, and always has a **← Back to the match you were scoring** button at the top.

<img src="docs/screenshots/11-matches-list.png" alt="Saved matches, with the live match and the Back button" width="720">

| Menu item | What it does |
| --- | --- |
| **📤 Share report** | A readable text report to copy, download or send on WhatsApp, with **Download PDF** inside |
| **💾 Save this match file** | Downloads the match as a `cricket-scorer.<match>.json` file that you can open again in the app: a safety copy, or a way to move to another device |
| **📲 Hand over scoring to another phone** | Steps and a button to continue scoring on another phone |
| **📂 Load match from file** | Opens a saved match file. The app asks before it leaves the current match |
| **📋 Saved matches** | All matches in this browser, with a Back button and, on Chrome or Edge on a computer, **Save to a folder** |

Anything that would leave the current match asks for confirmation first: loading a file, switching to another saved match, starting a match from the list, and **New match**. If you decline, nothing changes.

Browser storage can be cleared by the browser (clearing site data, private mode, or an iPhone that has not opened the site for a long time), and it does not follow you to another phone. Use **💾 Save this match file** when a match matters.

### 12. Start another match

Tap the red **New match** button at the top of the main page. The app warns you before anything is cleared and lets you back up or share a copy first.

<img src="docs/screenshots/10-new-match-confirm.png" alt="New match confirmation" width="720">

Nothing is cleared until you press **Yes, clear this match and start new**.

---

## Demo match

The sample match (**World-11 v Talent-11**, 20 overs) is built into the app, so you can explore the summary, stats, wagon wheels and worm charts without scoring anything. The optional [`examples`](examples) folder holds an older 6-over demo file you can open with **Load match from file**.

> The scores in the demos are **made up for illustration**. Player names are used only as labels in a fictional example.

## Notes

- Everything runs in your browser. Match data stays on your device unless you back it up or share it.
- Matches saved by earlier versions still open. If they were set up with a fixed number of overs or players, they still end automatically.
- The par score is DLS style: it uses the ICC standard resource table and treats both teams as 11 players. It is a guide for friendly matches, not an official DLS result.
- The last batter cannot bat alone, because scoring needs two batters. If a team is all out bar one, tap **End innings**.
- Not included yet: retired batters, penalty runs, free hits and changing the bowler mid-over.
- It is a single HTML file with plain JavaScript and no dependencies, so it is easy to read, copy and change.

## Feedback

Found a bug or have an idea? Use **Report a bug** or **Request a feature** at the bottom of the app, or [open an issue](https://github.com/abhishekvcp/cricket-scorer/issues/new).

## Author

Built by **Abhishek VCP**

[GitHub](https://github.com/abhishekvcp) · [YouTube](https://www.youtube.com/@abhichelsea) · [Instagram](https://www.instagram.com/abhivcp1)
