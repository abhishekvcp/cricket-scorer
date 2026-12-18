# 🏏 Cricket Scorer

**Want to score a cricket match without installing anything? Open a link and start scoring.** No app store, no download, no account, no sign-up.

Score a whole match on your phone, even with no signal. Pass the scoring to a friend's phone in one WhatsApp message. Fix any name at any time. See exactly where every run was scored on a wagon wheel.

It is one HTML file, and nothing is uploaded.

**Try it now:** <https://abhishekvcp.github.io/cricket-scorer/cricket-scorer.html>

<img src="docs/screenshots/03-scoring-screen.png" alt="Scoring screen" width="820">

## Why use this instead of your old scoring app?

Most scoring apps want you to sign in, enter the full squad before the first ball, and stay online. A real club or street match does not work like that: someone turns up late, the ground has no signal, and you only learn a player's name in the 4th over. This app is built for that.

| In a real match | Typical scoring app | Cricket Scorer |
| --- | --- | --- |
| You want to start scoring right now | Find it in the app store, download it, make an account, allow permissions | **Nothing to install.** Open one link in your browser and score the first ball in seconds |
| No signal at the ground | Cannot save or sync | **Download the file once, then score anywhere**: the Amazon forest, the Sahara desert, even Mars. No internet needed while you score |
| You got a name wrong, or learnt it later | Fix it ball by ball, or live with it | **Rename once, and it changes everywhere** |
| You want to see where the runs came from | A scorecard of numbers | **A wagon wheel for each team and each top batter** |
| You do not know the team list yet | Cannot start | **Start with just two team names**, add players as they arrive |
| You want a record afterwards | Screenshots | **One-tap PDF** of the whole match |

## The four things you will love

### 1. Hand over the match to another phone with one text message

Battery low? A friend wants to score the second innings? Tap **☰ Manage matches → 📲 Hand over scoring to another phone**, then **Share match data code via WhatsApp**. The other person opens the app, taps **📥 Take over a match**, pastes the message, and scores on from the same ball.

- The whole match is packed into one short block of text, a **match code** that starts with `abhivcp1:`. A full 20-over match is roughly 10,000 characters, far below WhatsApp's limit of 65,536 for one message.
- It works over any chat app, email or notes. No Google account, no cloud, no file to find.
- A damaged or half-copied code is detected and rejected, so it can never load a wrong match.

<img src="docs/screenshots/14-hand-over-mobile.png" alt="Hand over scoring to another phone: share or copy the match code" width="360">

### 2. No internet needed while you score

Everything runs inside your browser. There is no server to reach, no login and no loading spinner between balls. Every ball is saved on your phone as you score, so closing the page or restarting the phone loses nothing.

- Open the app once, or download `cricket-scorer.html` to your phone or computer, and you can score with no signal at all.
- Your match data stays on your device unless you choose to share it.

### 3. Rename players and teams any time

Start the match knowing only the two team names. Choose **Name later** for a batter you do not know yet, then tap **✎ Rename** when you find out. The new name changes everywhere: the scorecard, ball by ball, wicket details, stats and the undo history.

<img src="docs/screenshots/12-rename.png" alt="Renaming a player" width="720">

### 4. A wagon wheel that shows where the runs were scored

Tap the runs, then tap **the area of the field** where the ball went. That is all the scoring takes, and the app builds a wagon wheel from it for each team and for each top batter: a cyan line for every four, a dotted red arc for every six and thin black lines for singles, twos and threes, with the strongest scoring areas marked. The field is drawn the way a scorer sees it from behind the bowler: the batter at the top, the bowler at the bottom, third man at the top.

<img src="docs/screenshots/09-wagon-wheels.png" alt="Wagon wheels" width="820">

## More reasons to switch

- **Choose the overs at the start** (20 by default, any number such as 5, 7 or 13). It is a plan, not a limit: change it during the first innings, or end the innings whenever you decide. Each innings ends by itself when the planned overs are bowled.
- **Par score in the second innings** (DLS style): a **Par** pill in the score box shows the par score for this ball and wickets, and how far ahead or behind you are. If play stops early, choose **Decide by par score** to get a result.
- **Any number of players.** Six against seven? Someone joins halfway? No problem.
- **Built for scoring with one hand.** On a phone the run buttons and the field sit together, so you can score a ball without scrolling.
- **Live score box with the last 12 balls**, run rate, target and runs still needed.
- **Match report as a PDF** with the summary, scorecard, ball by ball and charts, plus a Man of the Match points table, partnership bars and worm charts.
- **Safe by design.** Anything that would leave the current match asks first, and you can delete old matches to free browser space.

## Quick start

> **All you need is `cricket-scorer.html`.**

1. Open the [live app](https://abhishekvcp.github.io/cricket-scorer/cricket-scorer.html), or download `cricket-scorer.html` and open it (Chrome, Edge, Safari and Firefox all work).
2. Type the two team names, choose the overs and tap **Start match**.
3. Start scoring.

On first visit the app opens a **sample match** (a 20-over game with a full summary) so you can see what the finished reports look like. Tap **Start my own match** when you are ready. You can reopen the sample any time from **☰ Manage matches → Saved matches → View sample match**.

Want a friend to try it? Tap **🔗 Copy URL** at the top of the app and send them the link.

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

#### How to add a dot ball

Tap **0**. The ball is saved at once, the **0** button flashes green so you know it counted, and a **•** appears in the last 12 balls. No area is needed.

| Tap **0** | The ball is added |
| --- | --- |
| <img src="docs/screenshots/howto-dot-1-tap.png" alt="Tap 0 for a dot ball" width="380"> | <img src="docs/screenshots/howto-dot-3-result.png" alt="A dot ball in the last 12 balls" width="380"> |

#### How to add 1 to 6 runs

1. Tap the runs: **1, 2, 3, 4, 5 or 6**.
2. Tap **the area of the field** where the ball went. The ball is saved, the strike changes after odd runs, and the shot appears on the wagon wheel.

You can also tap the area first and then the runs.

| Tap **4**, then the area | The four is added |
| --- | --- |
| <img src="docs/screenshots/howto-runs-1-tap-runs.png" alt="Tap 4, then tap the area" width="380"> | <img src="docs/screenshots/howto-runs-2-four-result.png" alt="A four in the last 12 balls" width="380"> |

The same two taps score a six (tap **6**, then the area). Boundaries show as green balls in the last 12.

<img src="docs/screenshots/howto-runs-3-six-result.png" alt="A six, a four and other runs in the last 12 balls" width="380">

#### How to add a wide

1. Tap **Wide**.
2. Tap **0** for a plain wide. The ball is saved, one run is added to the team and the over does not count the ball.
3. If the batters also ran, tap the extra runs and then the area instead.

| Tap **Wide**, then **0** | The wide is added |
| --- | --- |
| <img src="docs/screenshots/howto-wide-1-tap.png" alt="Tap Wide" width="380"> | <img src="docs/screenshots/howto-wide-2-result.png" alt="A wide in the last 12 balls" width="380"> |

#### How to add a no ball

1. Tap **No ball**.
2. Tap the runs the batter scored off the ball (**0** if none). The no-ball run is added for you.
3. Tap the area if the batter scored runs.

| Tap **No ball**, the runs, then the area | The no ball is added |
| --- | --- |
| <img src="docs/screenshots/howto-noball-1-tap.png" alt="Tap No ball, then 2, then the area" width="380"> | <img src="docs/screenshots/howto-noball-2-result.png" alt="A no ball in the last 12 balls" width="380"> |

#### How to add a wicket (including run outs)

Tap **Wicket**, choose how the batter was out, and tap **Out**. The dialog asks only for what that kind of wicket needs.

**Bowled, LBW, stumped, hit wicket:** choose it and tap **Out**.

**Caught:** choose the catcher, and say whether the catcher was the wicket-keeper.

| Bowled | Caught |
| --- | --- |
| <img src="docs/screenshots/howto-wicket-1-bowled.png" alt="Bowled" width="380"> | <img src="docs/screenshots/howto-wicket-2-caught.png" alt="Caught" width="380"> |

**Run out:** this is the one with runs.

1. Choose **Run out** and which batter is out.
2. Choose **Runs completed before the run out** (0 to 4). If the batters ran 2 and were out going for the third, choose **2**.
3. Choose **Where did the ball go?** so the 2 runs show on the wagon wheel. Choose "Don't know" if you are not sure.
4. Choose the fielder who broke the wicket, and the thrower if it was not a direct hit, then tap **Out**.

The runs are added to the batter and the team, the wicket is added to the same ball, and the scorecard reads "run out · 2 runs". You can also tap the runs first and then **Wicket**: the dialog opens with those runs already filled in.

| Run out after 2 runs | The result |
| --- | --- |
| <img src="docs/screenshots/howto-wicket-3-runout.png" alt="Run out dialog with runs completed and area" width="380"> | <img src="docs/screenshots/howto-wicket-4-result.png" alt="Wickets and the 2W ball in the last 12" width="380"> |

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

- Cyan straight line: a **four**
- Dotted red curved line: a **six**
- Thin black line ending in a dot: **1, 2 or 3 runs**

<img src="docs/screenshots/09-wagon-wheels.png" alt="Wagon wheels" width="820">

**Worm charts:** the runs of each innings over by over, with every wicket marked: the batter out, their score and the bowler.

<img src="docs/screenshots/09b-worm-charts.png" alt="Worm charts" width="820">

### 9. Download the match report as a PDF

All the match actions are in one place: tap **☰ Manage matches** at the top. The menu has a **✕ Close** button and a **← Back to scoring** button, so nothing changes by accident.

<img src="docs/screenshots/18b-manage-menu-mobile.png" alt="Manage matches menu" width="360">

**📤 Share report** has one job: **📄 Download PDF**. The PDF has every tab: summary, scorecard, ball by ball for both innings, and stats with the charts. The app shows the steps for your device (Chrome and Edge, Android, iPhone and iPad, Mac Safari). In short, tap **Open print dialog**, then choose **Save as PDF**.

<img src="docs/screenshots/15-share-report.png" alt="Share report" width="720">

<img src="docs/screenshots/16-pdf-help.png" alt="PDF instructions" width="720">

<img src="docs/screenshots/17-pdf-report.png" alt="Pages of the PDF report" width="900">

### 10. Hand over scoring to another phone

Need someone else to take over, or your battery is low? Tap **☰ Manage matches → 📲 Hand over scoring to another phone**.

1. On the first phone, finish the current ball and tap **Share match data code via WhatsApp** (or **Copy match data code to clipboard** and paste it into any chat, email or note). **Download .txt** saves the code as a file.
2. On the second phone, open the app (**🔗 Copy app URL to clipboard** on the hand-over screen copies the link to send), then tap **☰ Manage matches → 📥 Take over a match**. On the home page the same button is there.
3. Paste the message or the code and tap **Load match**. You can also choose a downloaded `.txt` or `.json` file instead.
4. Carry on scoring from the same ball. Score on the new phone only; the first phone does not update from it.

<img src="docs/screenshots/21-take-over.png" alt="Take over a match: the WhatsApp message pasted in the box" width="360">

The **Take over a match** box accepts a match code (the whole WhatsApp message is fine), pasted match JSON, or a file. If the text is damaged, cut off or from a newer version of the app, you get a clear message and nothing changes. SMS can split or drop long messages, so use a chat app.

### 11. Save, resume and keep your matches

Every ball is saved automatically in your browser. Close the page or restart the phone and the match opens again from the last ball, if you open the app from the same address. **Saved matches** lists every saved match, shows unfinished ones first with a red **LIVE** tag, and always has a **← Back to the match you were scoring** button at the top.

<img src="docs/screenshots/11-matches-list.png" alt="Saved matches, with the live match and the Back button" width="720">

| Menu item | What it does |
| --- | --- |
| **📤 Share report** | **Download PDF** of the whole match |
| **📲 Hand over scoring to another phone** | Share or copy the match code, copy the app link, or download the code as a `.txt` file |
| **📥 Take over a match** | Paste a match code or match JSON, or choose a file. The app asks before it leaves the current match |
| **💾 Save match backup file** | Downloads the match as a `.json` file for your records or a computer. Older backup files still open |
| **📋 Saved matches** | All matches in this browser, with a Back button, delete buttons and, on Chrome or Edge on a computer, **Save to a folder** |

Anything that would leave the current match asks for confirmation first: taking over a match, switching to another saved match, starting a match from the list, and **New match**. If you decline, nothing changes.

**Delete matches you no longer need.** In **Saved matches**, tap **🗑 Delete** next to a match, or **Delete all saved matches…**. The app lists what will go, offers **Save backup first**, and only deletes after you confirm. It frees the space straight away. The match you are scoring cannot be deleted from this list.

<img src="docs/screenshots/22-delete-confirm.png" alt="Delete confirmation" width="720">

Browser storage can be cleared by the browser (clearing site data, private mode, or an iPhone that has not opened the site for a long time), and it does not follow you to another phone. Use the hand-over code or **💾 Save match backup file** when a match matters.

### 12. Start another match

Tap the red **New match** button at the top of the main page. The app warns you before anything is cleared and lets you back up or share a copy first.

<img src="docs/screenshots/10-new-match-confirm.png" alt="New match confirmation" width="720">

Nothing is cleared until you press **Yes, clear this match and start new**.

---

## The match in the screenshots

Every screenshot in this README comes from one made-up 20-over game, scored ball by ball in the app: **VCP Stars XI** (Abhishek VCP opening with Sachin Tendulkar, Brett Lee opening the bowling for **World Legends XI**) won by 21 runs, and Abhishek VCP was Man of the Match with 85 off 38 balls and 3 wickets. The scores are invented and the famous names are used only as labels in a fictional example.

## Demo match

The sample match (**World-11 v Talent-11**, 20 overs) is built into the app, so you can explore the summary, stats, wagon wheels and worm charts without scoring anything. The optional [`examples`](examples) folder holds an older 6-over demo file you can open with **Take over a match**.

> The scores in the demos are **made up for illustration**. Player names are used only as labels in a fictional example.

## Notes

- Everything runs in your browser. Match data stays on your device unless you back it up or share it. The app does not need the internet to score, but a browser must have the page open (or the file saved) to start it.
- Matches saved by earlier versions still open (as JSON files, with **Take over a match**). If they were set up with a fixed number of overs or players, they still end automatically.
- The par score is DLS style: it uses the ICC standard resource table and treats both teams as 11 players. It is a guide for friendly matches, not an official DLS result.
- The last batter cannot bat alone, because scoring needs two batters. If a team is all out bar one, tap **End innings**.
- Not included yet: retired batters, penalty runs, free hits and changing the bowler mid-over.
- It is a single HTML file with plain JavaScript and no dependencies, so it is easy to read, copy and change.

## Feedback

Found a bug or have an idea? Use **Report a bug** or **Request a feature** at the bottom of the app, or [open an issue](https://github.com/abhishekvcp/cricket-scorer/issues/new).

## Author

Built by **Abhishek VCP**

[GitHub](https://github.com/abhishekvcp) · [YouTube](https://www.youtube.com/@abhichelsea) · [Instagram](https://www.instagram.com/abhivcp1)
