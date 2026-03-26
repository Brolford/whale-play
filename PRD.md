# Whale Play — Product Requirements Document

## Problem Statement

A group of 16-20 friends run a recurring baseball stat competition called "Whale Play" in their group chat. Each game, the organizer (Neal) picks an MLB stat, a date range, and each player claims a team. Currently, Neal manually tracks scores in text messages and occasionally a Google Sheet, which is tedious, error-prone, and lacks the dramatic presentation the game deserves. There's no persistent record of past games, season standings, or cumulative rankings. The absurd comedy of the game (sweepstakes prizes, obscure stats, a "Portland Renderings" auto-win rule) has no visual home.

## Solution

A mobile-first web app that automatically fetches MLB stats from Baseball Savant, ranks players in real time, and presents results on a dramatically over-produced leaderboard — treating a contest for olive oil and bucket hats like a billion-dollar sports broadcast. The app auto-updates daily, tracks multi-game season standings with normalized scoring, and includes comedic animations, sound effects, and a nuclear "Portland Renderings" takeover easter egg. Neal configures each game via a simple Google Sheet; everything else is automated.

## User Stories

1. As a player, I want to tap a link in the group chat and instantly see the current leaderboard on my phone, so that I can check my ranking without asking Neal.
2. As a player, I want to see my rank, my team, and my stat value on the leaderboard, so that I know exactly where I stand.
3. As a player, I want to see who moved up or down since the last update, so that I can trash-talk accordingly.
4. As a player, I want to see a dramatic entrance animation when the page loads, so that opening the app feels like an event.
5. As a player, I want to see a crown animation on the current leader, so that first place feels earned.
6. As a player, I want to see a whale diving animation when someone drops 3+ spots, so that their suffering is entertaining.
7. As a player, I want to see a "tight race" indicator when the top 2 are close, so that the tension is visible.
8. As a player, I want to see a last-place shame treatment (dunce cap, glow, label), so that last place hurts.
9. As a player, I want to see Neal's game description displayed like a broadcast intro, so that his writing gets the presentation it deserves.
10. As a player, I want to see the prize displayed dramatically when it's known, so that the absurdity of the stakes is front and center.
11. As a player, I want to see a "PRIZE TBD" mystery box when the prize isn't announced yet, so that there's anticipation.
12. As a player, I want to see season standings across all Whale Plays, so that I know who's winning overall.
13. As a player, I want the season standings to use normalized points (1st = 100, scaled linearly), so that games with different player counts are weighted fairly.
14. As a player, I want to see a history of past Whale Plays with winners and prizes, so that we have a permanent record.
15. As a player, I want to tap for sound effects (air horn on leader, whale sound on last place), so that the experience is interactive without auto-playing audio.
16. As a player, I want a mute toggle for sound, so that I can control the audio.
17. As a player, I want the leaderboard to update daily without anyone doing anything, so that scores are always current.
18. As a player, I want to see a comical default avatar next to my name, so that the leaderboard has personality.
19. As Neal (organizer), I want to configure a new game by filling in a Google Sheet (game name, stat, date range, player-team assignments, prize), so that I don't need to touch code.
20. As Neal, I want to mark a game as "Final" in the sheet to close it, so that I control when a game ends (not just the date range).
21. As Neal, I want to trigger the "Portland Renderings" takeover via a toggle in the sheet, so that Heff auto-wins with a nuclear animation whenever a Portland stadium rendering appears.
22. As Neal, I want the draft order for the next game to be auto-populated from the previous game's finish, so that I don't have to calculate it.
23. As a player, I want the Portland Renderings takeover to feel like the entire site breaks — glitch effects, a stadium rendering fading in, sirens, Heff's row exploding to #1, everyone else greyed out — so that it's the funniest moment in the app.
24. As a player, I want the page to load fast on mobile (under 2 seconds), so that I don't bounce when tapping the link mid-conversation.
25. As a player, I want the app to work without logging in or creating an account, so that there's zero friction.
26. As a player on a phone, I want the leaderboard to be vertically oriented with large text and tap targets, so that it's easy to read and interact with.
27. As a player, I want the background to have subtle texture and glow effects (not flat color), so that the app feels premium and broadcast-quality.
28. As a player, I want to see the mascot (belly-flopping whale with betting slip) on the page, so that the brand is present and fun.

## Implementation Decisions

### Architecture
- **Cloudflare Pages** for static frontend hosting
- **Cloudflare Workers** for API endpoints and daily cron data fetching
- **Cloudflare KV** for data storage (current standings, game history, season standings)
- **Google Sheets API** for game configuration (read-only from the app's perspective)
- **Baseball Savant CSV exports** as primary data source
- **FanGraphs API** as secondary/fallback data source for pre-aggregated team stats

### Module Design

#### Config Reader
- Reads active game configuration from a Google Sheet via Sheets API
- Sheet structure: game name, stat description, Savant query parameters, date range, sort direction, status (Active/Final), Portland Rendering trigger, prize (optional), player nickname-team pairs
- Returns structured GameConfig objects
- Caches config in KV to reduce Sheets API calls (refreshes on cron run)

#### Data Fetcher
- Cloudflare Worker with Cron Trigger (runs daily)
- Builds Baseball Savant CSV export URL from game config parameters
- Parses CSV response, filters by date range and teams in the current game
- Aggregates raw pitch/batted-ball data to team-level stats (sum, avg, max depending on game config)
- Falls back to FanGraphs API for stats available in their pre-aggregated team leaderboard
- Stat mapping library translates human-readable stat names to Savant/FanGraphs query parameters
- Writes parsed results to KV

#### Scoring Engine
- Takes raw team stats + game config, outputs ranked leaderboard
- Handles sort direction (highest wins vs lowest wins)
- Normalized season scoring: 1st place = 100 points, last place = floor (~10), linear interpolation between based on field size
- Tie handling: tied players share the higher rank's points
- Portland Renderings override: when triggered, Heff moves to #1 regardless of stats, other players shift down
- Season standings: cumulative normalized points across all completed games

#### API Layer (Cloudflare Worker)
- `GET /api/leaderboard` — current game rankings with movement indicators (vs previous day)
- `GET /api/game` — active game metadata (name, stat, prize, Neal's write-up, date range, status)
- `GET /api/history` — completed games with final standings and winners
- `GET /api/standings` — cumulative season standings
- All endpoints return JSON, CORS-enabled

#### Frontend
- Static HTML/CSS/JS (no framework — keeps it simple, fast, and dependency-free)
- Mobile-first responsive design
- Neon Stadium color palette: #06060F primary bg, #FFE019 neon gold, #00E5FF hot cyan, #39FF14 radioactive green, #FF1744 hot red, #FF6D00 fire orange
- Background treatments by section: noise grain + neon glow (hero), CRT scanlines + cyan bleed (leaderboard), gold spotlight (prize), dot matrix (standings), noise grain (history)
- Animation system: dramatic page load entrance, crown on #1, whale dive on 3+ spot drops, tight race pulsing banner, last place shame treatment, game-over podium
- Portland Renderings takeover: full-screen glitch, stadium rendering fade-in, sirens, Heff auto-promoted, all other rows greyed, all background effects cranked to max
- Sound system: tap-to-play (air horn on leader tap, whale sound on last place), mute toggle, no auto-play
- Mascot image displayed in hero section
- Fetches from API endpoints on page load, caches in localStorage for instant re-renders

#### Storage (Cloudflare KV)
- `active-game-config` — cached game config from Google Sheet
- `active-game-rankings` — latest fetched and ranked leaderboard data (includes previous day for movement calc)
- `game-history` — JSON array of completed games with final standings
- `season-standings` — cumulative normalized points per player

### Design Direction
- 90s SportsCenter broadcast drama meets classic ballpark scoreboard
- Over-the-top fake legitimacy — billion-dollar production for sweepstakes olive oil
- Branding: "Official Whale Play™ — Est. 2023"
- Mascot: belly-flopping teal whale, red backwards cap, betting slip with BET/$$$, gold "WHALE PLAY" banner (MASCOT-FINAL.png)
- Retro block typography, bold weights, all-caps headers
- Neon glow text shadows on key stats and headers
- Comical default avatars per player (assigned, not generic)

### Google Sheet Structure
| Column | Example |
|--------|---------|
| Game Name | Going...Going...Graza Sweepstakes |
| Stat | Total Team Home Runs |
| Savant Query | stat_type=HR&aggregate=sum |
| Start Date | 2026-03-25 |
| End Date | 2026-04-05 |
| Sort | desc (highest wins) |
| Status | Active / Final |
| Prize | Graza gift bag: 2 bottles olive oil, coasters, bucket hat |
| Neal's Write-Up | (full text of his announcement) |
| Portland Rendering | FALSE |
| Player 1 Name | POC |
| Player 1 Team | LAD |
| ... | ... |

## Testing Decisions

### What makes a good test
- Test external behavior and outputs, not internal implementation
- Test edge cases that would be embarrassing to get wrong in front of 16 trash-talking friends
- Tests should be fast and runnable locally

### Modules to test

#### Scoring Engine (highest priority)
- Normalization math: verify 1st = 100, last = floor, linear interpolation
- Different field sizes produce correctly scaled points
- Tie handling: tied players share higher rank's points
- Season standings accumulation across multiple games
- Portland Renderings override: Heff goes to #1, others shift correctly
- Sort direction: highest-wins vs lowest-wins games rank correctly

#### Data Fetcher
- CSV parsing: correctly extracts team stats from Baseball Savant CSV format
- Aggregation: sum, avg, max produce correct team-level values
- Date range filtering works correctly
- Handles empty/malformed CSV responses gracefully
- FanGraphs fallback triggers when Savant query fails

### Modules NOT tested
- Config Reader — thin wrapper around Google Sheets API, tested via integration
- API Layer — thin pass-through from KV to JSON response
- Frontend — tested manually (visual/animation correctness is subjective)

## Out of Scope

- User accounts, authentication, or login
- In-app draft/team selection (happens in the group chat)
- Real-time updates (daily is sufficient)
- Custom player avatars (future feature — defaults only for v1)
- Multi-sport support (architecture is sport-agnostic but v1 is baseball only)
- Push notifications or alerts
- Domain purchase (officialwhaleplay.com — future, using .pages.dev for now)
- Native mobile app (web app only)
- Admin UI for Neal (Google Sheet is the admin interface)
- Social sharing features
- Public-facing marketing or SEO

## Further Notes

### Surprise Launch
Nobody in the group chat knows this app exists. The first reveal will be dropping the link cold during Game 1 (March 25 – April 5, 2026, Total Team HRs). The reveal moment is part of the product — the app needs to be fully functional and visually impressive for the first impression.

### Game 1 Player Roster
| Nickname | Team | Notes |
|----------|------|-------|
| POC | Dodgers | |
| MVB | Yankees | |
| Dubov | Phillies | |
| Burton | Padres | |
| Nate | Braves | |
| Danny | Cubs | |
| Keags | Mariners | |
| Dundon | Blue Jays | |
| Scott | Mets | |
| Devin | Twins | |
| Pugs | Astros | |
| Heff | N/A | Portland Renderings special rule |
| Bubba | Orioles | |
| Childs | Rays | |
| Brolf | Oakland A's | |
| Doty | TBD | |

### Portland Renderings Rule
If a rendering of a potential Portland MLB stadium appears during an active game week, Neal triggers a toggle in the Google Sheet. The app enters "takeover mode" — full-screen glitch animation, stadium rendering fades in, Heff is automatically moved to #1, all other players are greyed out. This is the single funniest feature in the app and should feel like the entire site breaks. Neal is the only one who can trigger it.

### Stat Library Growth
The stat mapping library will start with common stats (HR, AVG, SB, W, ERA, SV, K, BB, OBP, SLG, OPS, exit velocity, barrel rate, hard hit %, launch angle). As Neal picks increasingly obscure stats, new mappings get added. The architecture should make adding a new stat a 5-minute job — define the Savant query params and aggregation function.

### Future Expansion Ideas
- Motion content: cinemagraph backgrounds using AI video tools
- Custom avatars per player
- Other sports (NFL, NBA, NHL) with equivalent stat APIs
- "Whale Play Hall of Fame" for multi-season tracking
- Notification system (email/text when standings change significantly)
