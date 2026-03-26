# Official Whale Play™ — Est. 2023

## Product Spec (Locked 2026-03-25)

### What It Is
Auto-updating leaderboard app for a 16-20 person friend group's weekly baseball stat competition. Created by Neal, who picks obscure stats, date ranges, and prizes (usually his mom's sweepstakes winnings). The app replaces Neal's manual Google Sheet updates with a fully automated, dramatically over-produced experience.

### Origin Story
"Whale Play" originated from a friend belly-flopping into a lake on a bachelor party while picking a "whale play" gambling pick. The whale is not majestic — it's a degenerate belly-flopper with a betting slip.

### Core Features
1. **Live Leaderboard** — Auto-updates daily from Baseball Savant. One active game at a time.
2. **Game Description** — Neal's write-up displayed as a broadcast intro card (key details prominent, flavor text as supporting copy).
3. **Prize Display** — Dramatic reveal when known, "PRIZE TBD" mystery box when not. Treats sweepstakes winnings like a $10M purse.
4. **Season Standings** — Cumulative normalized points across all games (1st = 100, last = floor, linear scale). Adjusts for different field sizes.
5. **Game History** — Archive of past Whale Plays with winners, stats, prizes.
6. **Portland Renderings** — Full site takeover easter egg. Neal triggers manually. Heff auto-wins. Nuclear animation (glitch, stadium rendering fades in, sirens, everyone else greyed out).
7. **Animations** — Dramatic page load, crown for new leader, whale dive for big drops, tight race banner, final podium, sinking ship for last place.
8. **Sound** — Tap-to-interact (air horn, whale sounds). Mute toggle. No auto-play.

### Data Architecture
- **Config Layer:** Google Sheet (Neal fills in)
  - Game name, stat description, Baseball Savant query params, date range, sort direction, status (Active/Final)
  - Player names (nicknames) + team assignments
  - Prize (optional — shown when present)
  - Portland Rendering trigger (boolean)
  - Draft order (auto-populated from previous game finish)
- **Data Source:** Baseball Savant CSV exports (primary), FanGraphs API (secondary for pre-aggregated stats)
- **Update Frequency:** Daily via Cloudflare Worker Cron Trigger
- **Storage:** Cloudflare KV (current standings JSON, game history)

### Current Game (Game 1)
- **Name:** Going...Going...Graza Sweepstakes
- **Stat:** Total team home runs
- **Date Range:** March 25 – April 5, 2026
- **Prize:** Graza gift bag (2 bottles olive oil, branded coasters, Graza bucket hat)
- **Draft Style:** First come first serve

### Players (Game 1)
| Nickname | Team |
|----------|------|
| POC | Dodgers |
| MVB | Yankees |
| Dubov | Phillies |
| Burton | Padres |
| Nate | Braves |
| Danny | Cubs |
| Keags | Mariners |
| Dundon | Blue Jays |
| Scott | Mets |
| Devin | Twins |
| Pugs | Astros |
| Heff | "Portland Renderings" (special rule) |
| Bubba | Orioles |
| Childs | Rays |
| Brolf | Oakland A's |
| Doty | TBD |

### Design Direction
- **Style:** 90s SportsCenter drama + old ballpark scoreboard (Fenway/Wrigley). Retro meets fake sponsor energy.
- **Tone:** Over-the-top fake legitimacy. Billion-dollar production for sweepstakes olive oil.
- **Branding:** "Official Whale Play™ — Est. 2023"
- **Mascot:** Belly-flopping whale with betting slip. Cartoonish, multiple poses (default, winner, loser, game over, waiting). Minor league baseball mascot energy.
- **Color:** 3 palette options TBD (dark mode + dark warm directions)
- **Mobile-first.** Link gets dropped in group chat — 95% phone opens.
- **Avatars:** Comical defaults assigned per player. Custom avatars later.

### Tech Stack
- **Frontend:** Static site (Cloudflare Pages)
- **Backend:** Cloudflare Workers (daily cron fetch + API endpoint)
- **Storage:** Cloudflare KV
- **Config:** Google Sheets API
- **Data:** Baseball Savant CSV / FanGraphs API
- **Domain:** `whaleplay.pages.dev` (dev), `officialwhaleplay.com` (future)
- **Mascot Generation:** Gemini API (Imagen)

### Scoring System
- Normalized: 1st place = 100 points, last place = floor (TBD, ~10), linear interpolation
- Adjusts automatically for different field sizes (14 players vs 18 players = same point spread)
- Season standings = cumulative normalized points across all games

### Game Lifecycle
1. Neal announces in group chat (stat, date range, draft style)
2. Guys claim teams in chat (first-come or draft-order based on previous finish)
3. Neal enters config into Google Sheet (game details + assignments)
4. App goes live, updates daily from Savant
5. Neal marks game "Final" in sheet when done
6. Game moves to history, season standings update, next draft order set

### Future Considerations
- Other sports (NFL, NBA, etc.) — architecture is sport-agnostic
- Custom player avatars
- Additional features mid-season as ideas come up
- Savant query library grows over time as obscure stats get added
- `officialwhaleplay.com` domain purchase

### Surprise Launch
Nobody knows this exists. First reveal = dropping the link cold in the group chat during Game 1.
