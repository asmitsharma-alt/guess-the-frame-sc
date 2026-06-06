# Project Memory

Last updated: 2026-05-05

## Purpose

Browser-based party game where players guess movies or people from frames, dialogue, or eye crops. The project is intended for local group play, with hidden support for online rooms and live spectator viewing.

## Tech Stack

- Runtime/framework: Static HTML/CSS/JavaScript in the browser
- Languages: HTML, CSS, JavaScript
- Package manager: None detected
- Styling/design: Inline CSS in `index.html`, CSS variables, Google Fonts (`Inter`, `JetBrains Mono`)
- Database/storage: Supabase Realtime for optional online rooms/spectator sync; in-memory game state in browser JavaScript
- Testing: None detected
- Build/deploy: Open `index.html` directly or serve as static files

## How To Run

- Install: No install step detected
- Development: Open `index.html` in a browser, or serve the folder with any static file server
- Test: No automated test command detected
- Build: No build step detected
- Deploy: Deploy the folder as static assets

## Project Structure

| Path | Purpose |
| --- | --- |
| `index.html` | Complete game application: markup, styles, SVG icons, state, and all browser-side JavaScript |
| `guesstheframe/` | Movie frame image assets used by the Guess the Frame section and tie breaker |
| `guess the eyes/` | Cropped and reveal images for the Guess the Eye section |
| `avvtar/` | Player avatar image assets used by default players |
| `.agents/skills/caveman-commit/` | Local `caveman-commit` assistant skill installed from `juliusbrussee/caveman` |
| `.agents/skills/frontend-design/` | Local frontend-design skill files used by the assistant environment |
| `skills-lock.json` | Skill lockfile for the local assistant skill installation |
| `PROJECT.md` | Project handoff memory and change log |
| `REBUILD_PROMPT.md` | Prompt for recreating the website/game same-to-same from the current implementation |

## File Responsibilities

| File | Responsibility | Important Notes |
| --- | --- | --- |
| `index.html` | Owns the full app UI, game data, state machine, controls, sounds, admin panel, local game flow, online room flow, and spectator flow | Single large file with no external app modules; includes Supabase CDN script and Google Fonts |
| `guesstheframe/*` | Source images for movie frame rounds | Paths are referenced directly in `GS.sections` inside `index.html`; filenames include spaces and years |
| `guess the eyes/guess the eyes croped.jpg` | Cropped eye image shown during Guess the Eye round | Referenced by the `eye` frame entry in `GS.sections` |
| `guess the eyes/salman full.jpg` | Full reveal image for Guess the Eye round | Used as `revealContent` after the answer reveal |
| `avvtar/*.png` | Default player avatar images | Referenced by default `GS.players` entries |
| `.agents/skills/caveman-commit/SKILL.md` | Installed assistant skill instructions for caveman-style commits | Not part of app runtime |
| `skills-lock.json` | Records installed assistant skill metadata | Tracks `frontend-design` and `caveman-commit`; not part of app runtime |
| `REBUILD_PROMPT.md` | Documents a detailed rebuild prompt for the app | Covers layout, assets, screens, game state, admin panel, online/spectator support, sounds, and responsive rules |

## Features

| Feature | Files | Behavior |
| --- | --- | --- |
| Home screen | `index.html` | Shows cinematic neon/film-themed landing page with a visible `Play Locally` path and a hidden online-play button |
| How to play | `index.html` | Displays answer rules, scoring values, and tie-breaker rules before entering the player lobby |
| Local player lobby | `index.html`, `avvtar/` | Shows default players, supports removing players down to a 2-player minimum, preloads frames before enabling start |
| Cinematic intro | `index.html` | Plays countdown, particle/filmstrip animation, generated sound effects, and skip control before the game starts |
| Game rounds | `index.html`, `guesstheframe/`, `guess the eyes/` | Runs section and round flow with timers, frame/dialogue/eye display, answer reveal, scoring overlay, and skip/no-one-knows controls |
| Judge rotation | `index.html` | Selects judges, tracks judge service rounds, and awards judge bonus points according to settings |
| Leaderboards and winner podium | `index.html`, `avvtar/` | Shows live scores during play and a final podium/final standings screen at game end |
| Tie breaker | `index.html`, `guesstheframe/` | Starts sudden-death rounds for tied top players; only tied players can score and judge bonus is disabled |
| Hidden admin panel | `index.html` | Press Space 5 times on the home screen to open configuration tabs for sections, players, settings, and sounds |
| Sound system | `index.html` | Uses Web Audio generated effects by default; admin sound settings can define custom audio URLs per sound |
| Online room support | `index.html` | Uses Supabase Realtime channels for create/join room flows, player presence, host-controlled state sync, and shared game events; home online button is hidden in the current UI |
| Spectator support | `index.html` | Uses Supabase Realtime spectator channels to broadcast or view a live game; related UI panels are hidden in local lobby/game screens |

## Routes, Screens, And APIs

| Route/API/Screen | Files | Behavior |
| --- | --- | --- |
| `homeScreen` | `index.html` | Landing screen and hidden admin trigger |
| `howToPlayScreen` | `index.html` | Rule cards and scoring explanation |
| `playerLobbyScreen` | `index.html` | Local player selection and frame preloading |
| `roomOptionsScreen` | `index.html` | Hidden online create/join room form |
| `onlineRoomLobbyScreen` | `index.html` | Online lobby with room code, invite link, player loading status, and host start button |
| `cinematicIntroScreen` | `index.html` | Pre-game countdown and title sequence |
| `gameScreen` | `index.html` | Main gameplay screen with frame area, timer, controls, leaderboard, and scoring overlay |
| `winnerScreen` | `index.html` | Podium, final standings, credits, play-again/home controls |
| `adminModal` | `index.html` | Modal admin interface for sections, players, settings, and sound customization |
| URL query `?spectate=CODE` | `index.html` | Joins a spectator channel for the provided code when initialized |
| Supabase channel `room:{code}` | `index.html` | Online multiplayer presence and game event synchronization |
| Supabase channel `spectate:{code}` | `index.html` | Host-to-spectator event broadcasting and viewer presence |

## Data Models And State

| Model/State | Location | Fields/Behavior |
| --- | --- | --- |
| `GS` | `index.html` JavaScript | Central in-memory state object for phases, sections, players, judge state, scoring, tie breaker, settings, image cache, and preload status |
| `GS.sections` | `index.html` JavaScript | Section list with `id`, `name`, `icon`, `collapsed`, and `frames`; frame types include `image`, `dialogue`, and `eye` |
| `GS.players` | `index.html` JavaScript | Default players with `name`, `score`, `avatar`, and `avatarImg` |
| `GS.settings` | `index.html` JavaScript | Timer duration, judge phase duration, reveal duration, answer points, judge bonus, and creator message |
| `GS.tieBreaker` | `index.html` JavaScript | Tie-breaker active state, tied player keys, used frames, and fallback tie-breaker frame list |
| `SoundManager.soundConfig` | `index.html` JavaScript | Per-sound enabled/pitch/speed/style/custom-audio configuration in memory |
| `RoomLobby` | `index.html` JavaScript | Supabase client/channel, room code, host/client state, player load state, heartbeats, online broadcasts |
| `Spectator` | `index.html` JavaScript | Supabase spectator channel, spectator code, viewer state, broadcast/receive handlers |

## Design System

| Item | Value/Location | Notes |
| --- | --- | --- |
| Colors | `:root` in `index.html` | `--bg-dark #0f0f1a`, `--bg-light #1c1c2b`, `--neon-pink #ff2e92`, `--neon-blue #00d4ff`, `--neon-purple #b347ea`, `--gold #ffd700`, `--white #ffffff`, `--gray #b3b3b3`, `--success #4ade80`, `--warning #fbbf24`, `--danger #ef4444`, `--teal #14b8a6` |
| Typography | `index.html` head and CSS | Uses Google Fonts `Inter` for UI and `JetBrains Mono` for code/room-code style text |
| Spacing/layout | `index.html` CSS | Full-screen app with absolute `.screen` panels, flex layouts, glass panels, rounded cards, responsive media queries at `900px`, `768px`, `500px`, and `480px` |
| Motion | `index.html` CSS and JS | Heavy use of CSS animations/transitions for cinematic intro, overlays, particles, filmstrips, podium, and round transitions |
| Components | `index.html` CSS/HTML | Screen panels, buttons, lobby cards, timer circle, frame display, overlays, leaderboard rows, podium, modal tabs, sound controls |
| Accessibility | `index.html` | Basic viewport/meta setup and some `aria-hidden` decoration markers; no comprehensive accessibility system detected |

## Configuration

| File/Setting | Purpose | Notes |
| --- | --- | --- |
| `index.html` `GS.settings` | Runtime game configuration | Defaults can be changed through the hidden admin panel during a browser session |
| `index.html` `GS.sections` | Built-in game content | Add/remove frames here or through admin UI if preserving changes manually |
| `index.html` `GS.players` | Default player list | Uses images in `avvtar/` |
| `index.html` `RoomLobby.init()` | Supabase Realtime configuration | Contains Supabase project URL and anon key inline; do not document secret values here |
| `skills-lock.json` | Assistant skill lock | Includes `frontend-design` and `caveman-commit`; not required for app runtime |

## External Services

| Service | Purpose | Config |
| --- | --- | --- |
| Google Fonts | Loads `Inter` and `JetBrains Mono` | Linked in `index.html` head |
| jsDelivr CDN | Loads `@supabase/supabase-js@2` | Script tag in `index.html` |
| Supabase Realtime | Online room and spectator event/presence sync | Configured in `RoomLobby.init()` with inline project URL and anon key |

## Important Decisions

| Date | Decision | Reason |
| --- | --- | --- |
| 2026-05-05 | Documented current project as a single-file static browser game | The app has no package metadata or module structure; `index.html` is the source of truth |
| 2026-05-05 | Do not include Supabase credential values in `PROJECT.md` | Project memory should not record secrets or private credentials |
| 2026-05-05 | Installed `caveman-commit` as a local assistant skill | User requested `npx skills add https://github.com/juliusbrussee/caveman --skill caveman-commit` |

## Change Log

| Date | Change | Files |
| --- | --- | --- |
| 2026-05-05 | Created project memory documenting structure, runtime behavior, screens, state, design system, configuration, and handoff notes | `PROJECT.md` |
| 2026-05-05 | Installed `caveman-commit` skill and updated skill lock metadata | `.agents/skills/caveman-commit/SKILL.md`, `skills-lock.json`, `PROJECT.md` |
| 2026-05-05 | Added same-to-same rebuild prompt for recreating the static game website | `REBUILD_PROMPT.md`, `PROJECT.md` |

## Handoff Notes For AI/IDE

- Read this file first before editing.
- Preserve documented structure and design rules unless the user asks to change them.
- Update this file after meaningful project changes.
- This project is not a git repository at the project directory level.
- Be careful with paths containing spaces, especially the project folder name and image filenames.
- `index.html` is large and owns all runtime code; prefer minimal targeted edits and verify line-level context before changing behavior.
- Do not expose or copy inline Supabase credential values into documentation, logs, or user-facing summaries.
