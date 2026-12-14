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
2. Make your change (the app is plain HTML/CSS/JS — open `index.html` in a browser to test; use the PPE link for data-safe testing)
3. Open a Pull Request for review

Merges to `main` deploy automatically to redmondfuncricket.com via GitHub Pages, so please keep changes tested — game day depends on it.

Please bump the version in the app footer (and the service-worker cache in `sw.js`) with each release so scorers can tell which version they are running.

## Privacy

Scores, player names and stats are stored in the group's Google Sheet and in the scorer's browser, and are visible to anyone with the site or a live-match link. No advertising or analytics cookies. See the Privacy notice in the site footer.
