# GDG Session Arena

Track participation during a GDG AASTMT Cairo workshop. Give XP when someone predicts an outcome, explains an idea, or fixes a bug. The class can follow the live leaderboard in a projector window while you manage scores on your screen.

## Run locally

With Git and Node.js installed, run:

```sh
git clone https://github.com/MazenHERO/GDG-Session-Arena.git
cd GDG-Session-Arena
node server.mjs
```

Open **http://127.0.0.1:4173**. Keep the terminal running while using the app. Stop it with Ctrl+C. If you already have the project folder, run `node server.mjs` from there. `npm start` does the same thing. The app uses browser JavaScript modules and CSS, with no package installation, build step, account, or database required.

Use the same browser profile and address each time to keep accessing the same local data. A different address or port has separate browser storage. Export a JSON backup to transfer your data between the local and hosted versions, devices, browsers, or browser profiles.

## Try a two-person session

1. Start with an empty roster. Add **Salma** and press Enter, then add **Omar** the same way.
2. Salma predicts what a piece of code will print. Give her **Prediction** (+1). Omar explains why it prints that value. Give him **Explanation** (+2).
3. Open **Projector mode**. The leaderboard shows Omar first with 2 XP and Salma second with 1 XP.
4. Back in the instructor window, give Salma **Explanation** (+2). Watch her move into first place with 3 XP in the projector window.

## Teaching workflow

1. Add a name and press Enter, or paste several names, one per line.
2. Award +1 for a prediction, +2 for an explanation, or +3 for a bug and fix. Change these presets in Settings & backups.
3. Use **Remove XP** beside a participant to fix an accidental award. Enter a positive amount and an optional reason. Scores stop at zero, the leaderboard updates immediately, and Undo restores the previous score.
4. Select several names to award XP together. Custom XP supports positive awards and negative corrections. Scores never drop below zero.
5. Use Undo on the latest notification or Undo last action. Bulk awards and score resets each undo in one action. The activity log keeps the original action and its undo.
6. Open Projector mode and move that browser window to the classroom display. Use its fullscreen button. It synchronizes across windows of the same browser profile and origin. No cross-device synchronization is provided.
7. Click **End session & celebrate** at the top, or **Celebrate the session** at the bottom of the leaderboard. The champion gets a full-screen reveal with GDG-colored confetti and a thank-you to the whole room. Ties recognize every joint champion. A zero-point session celebrates everyone's participation without naming a winner.
8. The celebration appears automatically in the projector window. It respects reduced-motion preferences and stays visible until you choose to continue. Final scores stay fixed. **Back to final leaderboard** lets you replay the celebration or **Resume session** for corrections. **Start next session** archives the final results and starts a zero-point session, with names kept by default. Settings also has a score-only reset for a live session.

## Backups and history

Settings & backups exports the full workspace as JSON, including the active session, roster, presets, history, and current undo stack. A restore validates the full file and shows a summary before replacing current data. Export a backup regularly. Browser storage can be removed by clearing site data or using private browsing.

Session history preserves the names, final scores, and activity as they were at completion. Renaming/removing participants later does not change the archived snapshot. Each live or historical leaderboard can be exported as CSV.

Tied scores use competition ranking (1, 2, 2, 4), with stable roster order within a tie. Zero-point participants receive no podium highlighting. The total XP summary shows current points in play after corrections and resets.

The empty workspace has no example names. Try a demo is optional. Data remains in the browser and no analytics or external font services are used.

## Source and tests

- `dist/index.html`: document shell
- `dist/styles.css`: responsive GDG-inspired UI
- `dist/app.js`: screen rendering, interactions, persistence, cross-window synchronization
- `dist/core.js`: state transitions, ranking, backup validation and CSV export
- `dist/finale-view.js` and `dist/finale.css`: champion reveal, group celebration and confetti
- `server.mjs`: dependency-free local server

Run the domain tests:

```sh
node --test tests/*.test.mjs
```

The app supports up to 500 participants per session, 500 completed sessions, and 20,000 actions in an active session. The undo stack retains the latest 30 reversible actions within the current session. Storage-quota failures leave the previous saved state intact and display an error.
