# Fun Cricket — RedmondFunCricket.com

A ball-by-ball cricket scoring app built exclusively for the Redmond Fun Cricket group: live scoring anyone can watch, a registered player pool with career stats across every match, and no fixed teams — sides are picked per game and stats follow the player.

**Live site:** https://redmondfuncricket.com
**Register as a player:** https://redmondfuncricket.com/?register=1
**Live match link pattern:** https://redmondfuncricket.com/live.html?m=<matchId>
**Testing (PPE):** https://redmondfuncricket.com/?env=ppe

> Created for the love of cricket — and the bragging rights that follow.

## Features

- Ball-by-ball ICC scoring: runs, wides, no-balls + free hits, byes/leg-byes, all dismissal types, strike rotation, swap strike, undo
- Spinning-coin toss with captain's call, bat/field choice
- Next-bowler prompts with max-overs and no-consecutive-overs enforcement
- Retire batsman (hurt/out) or bowler mid-over, penalty runs, overthrow scoring (3+4=7)
- Mid-game overs changes and DLS with revised target and live par score
- Wagon wheel and pitch map capture, win-probability bar, AI-style commentary
- Live public scoreboard per match: commentary, FOUR/SIX/WICKET effects, milestones, wagon wheel, pitch map, worm graph, Man of the Match
- Player registry: register once, names suggested while scoring (type 3+ letters), unknown names auto-register; scorers need no admin rights to add a player mid-game
- Career stats and leaderboard per player across all matches
- Transfer scoring to another phone (link or QR), one scorer at a time with hand-back
- End/delete match, PDF scorecard with Man of the Match panel
- One shared admin PIN for admin activities (adding/editing/removing players, deleting a match, altering an ended match); shared offline by the group admin
- Installable PWA: home-screen icon named "Fun Cricket", works offline after first load, Safari + Android install instructions in the menu

## Technology

Simple, sturdy, zero-server-cost stack:

- **Frontend:** HTML/CSS/JavaScript single-page app (`index.html` scorer, `live.html` viewer), no framework, no build step
- **PWA:** `manifest.json` + service worker (`sw.js`) for offline use, home-screen install, splash screens and icons
- **Hosting:** GitHub Pages with custom domain `redmondfuncricket.com` (registered at Porkbun, DNS A/CNAME to GitHub Pages, HTTPS enforced)
- **Database:** Google Sheets — one tab per match, plus tabs for the player registry, match directory, archives and admins
- **Backend bridge:** Google Apps Script web app that receives score updates and writes them to the sheet; separate Live and PPE spreadsheets (`?env=ppe` switches everything to the test sheet, shown by a small PPE ribbon)
- **Reads:** Google Visualization (gviz) JSONP from the sheet, so the live page polls without a server
- **On-phone storage:** browser local storage — scoring survives refresh, app close and going offline; export/import backup included

### Sheet data format

Match JSON is split into 40,000-character chunks written down column A (A1, A2, A3, ...) and rejoined on read. This avoids Google Sheets' 50,000-character single-cell limit, which once froze live updates in a long match. Readers accept the old single-cell format too.

## Environments

- **Live:** https://redmondfuncricket.com — real matches and stats
- **PPE (test):** https://redmondfuncricket.com/?env=ppe — separate test sheet and on-device storage, small gold PPE ribbon beside the menu / Live pill; tap it to switch back to Live

## Contributing

Friends are welcome to contribute:

1. Fork this repository
2. Make your change (the app is plain HTML/CSS/JS — test with `index.html?env=ppe` or the PPE link, and confirm the PPE ribbon is showing before scoring; never test-score on Live, a local copy without `?env=ppe` writes to Live data)
3. Open a Pull Request for review

Merges to `main` deploy automatically to redmondfuncricket.com via GitHub Pages, so please keep changes tested — game day depends on it.

Please bump the version in the app footer (and the service-worker cache in `sw.js`) with each release so scorers can tell which version they are running.

## Privacy

Scores, player names and stats are stored in the group's Google Sheet and in the scorer's browser, and are visible to anyone with the site or a live-match link. No advertising or analytics cookies. See the Privacy notice in the site footer.

## Code and business logic guide

Everything is in two self-contained files. There is no build step and no framework; open the file, find the section, edit, test in PPE.

### `index.html` — the scorer

- **State model:** one `state` object holds the whole match (setup, toss, innings, balls, players, settings). Every ball appends an event; scores, strike, overs, run rates, win probability and stats are derived from the ball-by-ball record, so Undo is simply removing the last event and re-deriving.
- **Scoring rules:** wides/no-balls don't count as legal balls; free hit follows a no-ball; strike rotates on odd runs and at over end; byes/leg-byes credit the team, not the batsman; penalty runs credit the team total only (shown separately in extras, never to batsman/bowler, not a legal ball); overthrow boundary adds completed runs + 4 to the striker (3+4=7).
- **Bowler rules:** max overs per bowler (default ICC-style ceil(overs/5), editable), no consecutive overs; the next-bowler popup suggests returning bowlers and marks the likely next bowler. A bowler can be retired mid-over and replaced.
- **Batsman rules:** retire hurt (can resume) or retire out (counts as a wicket). Names are saved per team for the whole match; suggestions only ever come from the correct side (batsman prompts show batting team, bowler/fielder prompts show fielding team) and only after 3 letters are typed.
- **Player registry:** one pool, no fixed teams. Registering (form, or typing a new name while scoring) adds to the pool with case-insensitive de-duplication and canonical spelling. Career stats aggregate every finished match archive per player: matches, wins/losses, runs, average, strike rate, high score, 50s/100s, wickets, economy, best figures, catches, Man of the Match.
- **Man of the Match:** points model over batting, bowling and fielding contributions in the match; highest points wins, shown in the result, PDF and live page.
- **Win probability:** first innings compares projected total vs par; chase uses runs needed, balls and wickets remaining. Recomputed every ball; history feeds the worm graph.
- **DLS:** Standard Edition resource table; reducing overs records an interruption at the current score/wickets and computes revised target and live par score. The scorer's published DLS values are authoritative for the live page.
- **Wagon wheel / pitch map:** optional tap after each ball. Convention: batsman at top, bowler at bottom, off side left, leg side right (right-hander); shot lines start at the striker's crease. Stored per ball, removed on Undo, carried in transfer/backup/live payload.
- **Timing:** over duration from first to last ball tap; batsman time at crease excludes innings break and retired-hurt stints.
- **Persistence:** autosaves to local storage on every ball (and on hide/close), so refresh restores the exact screen. PPE uses separate storage keys so test and live never mix on one phone.
- **Publishing:** after each change, a compact live JSON is POSTed to the Apps Script bridge (debounced, retry queue, read-back verification; failure shows a retrying warning instead of pretending to be live). Each match has a 6-character `matchId`; its live URL and sheet tab never change, even after transfer.
- **Transfer scoring:** a link/QR carries the full match state; opening it claims the scorer lock for that phone. The original phone mirrors the score live and cannot score until hand-back or a confirmed take-over after the lock goes stale.
- **Admin:** one shared PIN (salted hash stored in the sheet, never the PIN itself). Unlocking enables player management, match deletion and altering/reopening ended matches for that session. Normal scoring and adding players never need the PIN.
- **End/delete:** ending a match finalizes the result, archives it for career stats and publishes the final score. Deleting (admin only) tombstones the directory/archive entries so other phones sync the removal.

### `live.html` — the public scoreboard

- Read-only viewer; polls the match's sheet tab every ~10 seconds (gviz JSONP), joins the column-A chunks, validates the payload's `matchId` against the tab, and renders Live / Scorecard / Teams / Players / Analysis tabs.
- Commentary feed, FOUR/SIX/WICKET and milestone effects, optional crowd/commentator sounds behind one "Enable sound" tap (browsers require a tap before audio).
- Analysis: wagon wheel per batsman, pitch map per bowler, cumulative worm + Manhattan runs-by-over graph with wicket markers, win-probability history.

### Data flow

```
Scorer phone --POST--> Apps Script bridge --writes chunks--> Google Sheet (tab per match)
Live viewers --gviz JSONP poll--> Google Sheet
Registry / directory / archives / admins sync through the same bridge and sheet
```

- Sheet tabs: one per `matchId`, plus `players` (registry), `matches`/`index` (directory), `arc<matchId>` (finished-match archives), `admins` (PIN hash). Note the bridge strips underscores/hyphens from tab names.
- Live and PPE are separate spreadsheets; `env` in the POST and `?env=ppe` in URLs select PPE. Cross-environment transfer links are refused.

### Conventions for contributors

- Keep the scorer usable one-handed in portrait: keypad pinned, no scrolling to score a ball, 44px+ tap targets, popups fit above the keyboard.
- Layout must work folded and unfolded (foldable phones), tablet and desktop; tables scroll inside their cards, never the page sideways.
- Bump the footer version and the `sw.js` cache name on every release; tell scorers to refresh if they see the old version.
- Test scoring changes in PPE first, including a long match, transfer hand-back, and the live page.
- Never commit secrets. The bridge token in the client is a spam deterrent, not access control — treat admin/PIN changes carefully and discuss server-side changes with the maintainer.

## Scoring safety: backups, stale phones and takeovers (v3.10–v3.11)

Lesson from 28 Dec 2026 (match `ye7vfg`, SunnyTeam vs Funcricket): scoring shifted across three phones. After 2 overs of the second innings the proper scorer got a "someone took over" popup — a stale copy still holding start-of-match state had claimed scoring and overwrote the single live record to 0/0. The first innings (206/5) survived only in a manual snapshot; the second innings had no second copy. The match was deleted. These rules exist so that cannot silently happen again:

- **Per-ball backup (v3.10):** every ball — legal, wide, no-ball, wicket — plus undo/redo, innings break/start and finish writes a full-state checkpoint (`bak-<matchId>-<seq>-<fingerprint>`) and a backup index (`bakidx-<matchId>`). Fire-and-forget queue with retry, so scoring never waits. Undo is a new checkpoint; the pre-undo checkpoint stays restorable.
- **Separate backup sheet:** checkpoints live in their own Google Sheet ("Fun Cricket Backups"), not the main Live/PPE sheets — the main sheet stays clean (players, matches, archives), hundreds of checkpoint tabs never slow it, weekly cleanup is isolated, and backups survive if the main sheet corrupts.
- **Monotonic protection:** a checkpoint for a given sequence is never overwritten by fewer-balls state; a stale/diverged copy writes a different fingerprint tab; the index only gains entries. Stale copies cannot overwrite or delete backups.
- **Admin restore:** Restore from backup (match screen / scorecard bottom, admin PIN) lists checkpoints (seq, score, balls, kind, time), snapshots current state first, restores exact score/batsmen/bowlers/commentary, republishes live and re-archives if finished. Opening a match whose backup is far ahead of the live score auto-offers recovery.
- **Weekly cleanup:** admin "Clean old backups" plus an automatic at-most-weekly check on app open. Only checkpoints older than 7 days for finished + archived matches are removed (tombstone blanking — the bridge cannot delete tabs). Live/in-progress backups and archives/stats are never touched.
- **Server check before scoring (v3.11):** before any claim/takeover/resume/continue, transfer-link open, reopened tab or first publish, the phone fetches the live payload and latest backup and compares innings/balls/runs/sequence with local state. Server/backup ahead → load latest score first, never score from stale state. Behind by >2 balls or an earlier innings with nothing loadable → view-only, close/refresh notice. Offline → takeover blocked unless local sequence matches last known server sequence. The takeover popup only fires after this check passes. Stale is judged by progress markers (innings, total balls, score/wickets, backup sequence); ≤2 balls difference is a normal undo/correction.
- **Match ID + PIN (v3.11):** scorer view only — Match ID shown plainly with copy, scorer PIN masked •••• with tap-to-reveal (auto re-mask) and copy. Never in the live view, live payload, share image, PDF or commentary.
- **Old-version phones:** a stale phone starting a *new* match gets a new match ID and cannot overwrite the ongoing match score, but it has no per-ball backup or server check, and its stale players/matches list can flip the registry/directory back. Scorers must refresh until the footer shows the current version before scoring.
- **Live viewer guard (v1.47):** discards payloads materially behind the furthest progress seen, and boundary/wicket popups fire only for genuinely new events — no replay on stale flips or reconnects.
- **Match log:** the backup sheet also captures a log of every match (`MatchLog` tab: match ID, teams, date, score, balls, result, last checkpoint time), updated as balls are backed up, so every match is accounted for in one place even if its live record is later deleted.
- **Always latest before scoring (v3.13):** scorer checks `version.json` before starting a new match, takeover, transfer or resume; if a newer version exists, scoring is blocked until refresh (view-only allowed). Never force-refresh mid-match — update prompt waits for innings break/match end/next match. Offline: a match already started on that phone may continue; new match/takeover blocked until version + server checks pass. Publish `version.json` with every release alongside `index.html`/`sw.js`.
- **API version gate (v3.14):** every API call carries `appVersion`. Both bridges (Cricket Live Bridge, Fun Cricket Backup Bridge, hosted on Google Apps Script servers) fetch `https://redmondfuncricket.com/version.json` (cached 1 minute) to know the latest version. Missing or older `appVersion` = old client: API rejects the write, returns `outdated_client` with "Close and reopen the app to load the latest version before scoring", and writes nothing. If version.json cannot be fetched, API fails open so an outage never breaks scoring. Old phones cannot display the API message, but their writes never reach the server. Architecture: client (phone browser) → Apps Script API (Google servers) → Google Sheets (Live / PPE / Fun Cricket Backups); reads go client → sheet via gviz.
- **Action logs (v3.18):** every scoring action (ball/wide/no-ball/wicket, undo/redo as new rows, batsman/bowler change, retire, innings break/start, finish, takeover, restore) appends one NEW row to `log-<matchId>` in the backup sheet: seq | timestamp | matchId | appVersion | innings | over | ball | action | detail | score | wickets | state1 | state2 | ... Full state JSON split into ≤30,000-char chunks across columns; backup checkpoint/index data likewise column-chunked, no cell over limit, old column-A format still readable. Logs cannot be erased for at least 30 days from game date (cleanup and bridge tombstone refuse younger logs). Admin Restore lists log rows; picking any row restores the entire game from that log. Unsent logs persist on phone and catch up on reopen.
