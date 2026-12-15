# Game Tracker — Live Roller Derby Stat Sheet

A single-file, offline-friendly web app for tracking **WFTDA roller derby** games in real time.
One person scorekeeps on their device while coaches watch live stats on theirs.

No build step, no server, no dependencies to install — it's one HTML file you can open
directly or host anywhere static (e.g. GitHub Pages).

> Main app: **[`derby-live-stats.html`](derby-live-stats.html)**

---

## Features

**Fast one-person input (Live Jam tab)**
- One combined lineup per team: tap skaters onto the track (up to 5), then tap **★** for the
  jammer and the circle-with-bar icon for the pivot. Lineups start empty each jam. Only skaters still in the penalty box carry into the next jam, in the same role.
- Big **+ / −** point buttons (plus a typeable total) that stay visible at the bottom of the
  screen on phones; on wide screens they sit in the sticky jam-controls card.
- One-tap penalties with the whistle: adds 1 to the skater's game penalty count (shown on the Insights tab) and starts 30 seconds in the box, counted on the jam clock. The skater is released automatically (or tap to release early); a skater can have at most 7 penalties; long-press / right-click removes a penalty added by mistake (from this jam first, then the most recent jam that has one).
- Jam clock with start/stop/resume. Press **Lead assessed** to lock the time-to-lead, then pick
  the team (or type the seconds manually).
- **Star pass** tracking.
- Tap the track to mark **where each jammer broke the pack**; a jammer line and pivot line
  are drawn on the home straightaway for reference.
- **Edit any recorded jam** (including the last one) if points arrive late.
- Period 1 / Period 2 selector. Game options (**Swap sides**, **Clear game**, **End game**) sit together in the top bar. **Swap sides** flips the left/right layout to match
  the official scoreboard without changing which team is tracked. **Clear game** saves the
  game to the Game Archive (same as End game), then resets scores, jams, team names, colors and rosters.
- Optional short team names for at-a-glance areas.

**Coaching insights (Insights tab), updating live**
- Scoreboard summary, penalty tracker.
- Jammer exit heat maps for both teams.
- Jammer effectiveness (Lead %, avg time-to-lead, star passes, net/jam).
- Blocker effectiveness and best blocker pairings.
- Most effective packs, your packs vs. their packs, your jammers vs. their packs, and
  their packs vs. your jammers.
- Lead battle & timing, and star-pass impact.

**Setup**
- Team names, rosters, and team colors (standard swatches plus a custom color picker). The last 8 rosters are kept in one shared list and can be loaded from a drop-down as either your team or the opponent.
- **Scheduled games** (Setup tab): schedule a game from the current teams and get a scorekeeper code (K...) and a viewer code (V...). A K code opens the game as scorekeeper on any device; a V code watches live. When it is over, tap **End game** on Live Jam (or **Complete game** on Setup): the game is saved to the Archive and removed from the list. Scheduling moves the setup into the scheduled game and clears the Setup tab for the next one; the codes are checked online when you schedule. Links only work for others when the app is opened from a hosted address (such as GitHub Pages), not from a local file.
- **How to use** tab: step-by-step directions for each tab plus a key for every icon and button.
- **Penalty box tracking**: a skater still in the box when the jam ends carries into the next jam with the box time that is left. Each jam records who started it in the box (jammer, pivot, blockers) and the pack size on the track. Insights shows how those starts affect lead.
- **Live Jam colors** are fixed and do not follow team colors: blue = on the track, gold = jammer, black = pivot, red = in the box.
- **Pods**: save named groups of 2 to 10 skaters per team on Setup. On Live Jam, tap a pod name to highlight everyone in it, deselect the skaters who are not in that jam (5 max), then pick the jammer and pivot. The app also spots trends (blockers who keep skating together this game) and offers them as buttons and as pods to save.
- **Skater order**: alphabetical by name by default; switch to by number in Setup.
- **Game title** from a scheduled game shows at the top of the screen while you are connected as scorekeeper or viewer. on Setup and Live Jam reverses the last single action (history is kept for the current session only).
- **CSV roster import** per team (see format below) so you don't hand-enter 20 skaters.
- Export a full JSON backup or a jam-by-jam CSV; import a JSON backup.

**Game Archive (Archive tab)**
- Choose a **game type** on Setup (scrimmage, regulation, sanctioned).
- **End game** moves the finished game to the archive, with every jam and roster, then clears the sheet but keeps team names and rosters. Export CSV / JSON from the Archive tab.
- Filter the archive by game type, reopen any game's full **Insights**, export its CSV/JSON, or delete it.
- The archive is stored in the browser you used, so export a JSON backup if you switch devices.

**Multi-device live sync** — one scorekeeper broadcasts, any number of viewers watch read-only.

**Accessibility** — light grey background with a high-contrast blue and grey-scale palette.

---

## Quick start

**Option A — just open it.** Download `derby-live-stats.html` and open it in any modern
browser. Everything is saved automatically in that browser (via `localStorage`).

**Option B — host it (recommended for multi-device use).** Publish with GitHub Pages
(steps below), then open the hosted URL on each device. Hosting is what makes the
sync **invite link** work directly.

---

## CSV roster import format

On the Setup tab, each team has an **⬆ Import CSV** button. Provide two columns —
**name** and **number**. A header row is optional and the column order is auto-detected.

```csv
name,number
Bolt,7
Havoc,13
"Quakes, Jr.",22
```

`number,name` order also works, as do quoted names containing commas.

---

## Multi-device live sync

On the Setup tab, open **Connect a second device**:

1. **Scorekeeper:** tap *Generate* for a room code, then *Host (scorekeeper)*.
2. Share the **room code** (or the *Copy invite link* if you're hosting the page online).
3. **Viewers:** open the page, enter the code, tap *Join as viewer*. They see everything
   update live, read-only.

**How it works / limitations — please read:**
- Sync relays through a **free public MQTT broker** (`broker.emqx.io`) over WebSockets.
  No account or API key is required.
- **Internet is required on every device.** A venue with no Wi‑Fi/cell won't sync, and
  same‑building LAN‑only won't work either.
- **Each device needs the page open.** The invite *link* only resolves on another device
  if the app is hosted at a shared URL (e.g. GitHub Pages). If you're opening the local
  file, share the **room code** instead and open the file on each device.
- Because it's a public broker, **anyone who knows your room code could read the feed.**
  Codes are random to make guessing unlikely — fine for game stats, not for anything
  sensitive.

If you want a private relay and working invite links, host the page and/or switch the
sync backend to your own free Firebase/Supabase project.

---

## Data & privacy

- All game data lives in your browser's `localStorage`. Nothing is uploaded unless you
  turn on live sync (which relays game state through the public broker described above).
- Use **Export JSON** for a backup before switching devices or clearing browser data.

---

## Repository contents

| File | Description |
| --- | --- |
| `derby-live-stats.html` | The live stat-tracking app (this project). |
| `derby-tournament-planner.html` | A separate static tournament-planning page. |
| `index.html` | A small unrelated static page. |

---

## Deploy to GitHub Pages

1. Create a new repository on GitHub and push these files (see below).
2. In the repo, go to **Settings → Pages**.
3. Under **Build and deployment**, set **Source** to *Deploy from a branch*, choose your
   default branch (e.g. `main`) and the `/root` folder, then **Save**.
4. After it publishes, the app will be at:
   `https://<your-username>.github.io/<your-repo>/derby-live-stats.html`

> The repo's root URL will serve `index.html`. If you'd rather have the derby app load at
> the root, rename/replace `index.html` with the derby app (or set up a redirect) — but
> that will replace the current `index.html` page.

### Pushing for the first time

```bash
git init
git add .
git commit -m "Add Jam Tracker live derby stats app"
git branch -M main
git remote add origin https://github.com/<your-username>/<your-repo>.git
git push -u origin main
```

---

## License

Released under the [MIT License](LICENSE). Update the copyright holder in `LICENSE` to your name.
