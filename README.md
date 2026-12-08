# Nebula Pinball — Make the best pinball game

An original cosmic pinball game for the make.fun bounty
`best-pinball-game-20261208-1600` ($175 pot + fees, 50 places paid,
top 1 ~$35–$37, deadline 2026-12-11 16:00 UTC / 23:00 WIB).
0 submissions at build time (2026-12-08 20:39 WIB).

## How to play

Serve `game/` with any static server and open it in a desktop browser.
No network requests, no libraries, no build step.

```bash
# from this folder, e.g.:
python3 -m http.server 8080 --directory game
# then open http://localhost:8080
```

- **Z / Left Arrow** — left flipper
- **/ / Right Arrow** — right flipper
- **Space** — hold to charge the launch, release to launch;
  in play, Space nudges the table (3 quick nudges = TILT, flippers dead 1.5s)
- **Mouse click** — click to start / launch; click left/right half of the
  table to fire that flipper
- **R** — restart (3 balls per game)

## What is in the game

- A complete neon/cosmic table: 3 pop bumpers (+100), 2 slingshots (+50),
  3 rollovers spelling **N-E-B** (completing them raises the multiplier
  to x5, +1000), 2 ramps (+500 each), **5 standup targets (+250)**,
  a **spinner in the centre lane (+100 per spin)**, **3 lit lanes
  (left orbit, centre, right orbit — +150 each)**, a drain
- **SUPERNOVA mode**: lighting all three lanes (L + C + R) triggers
  30 seconds of x2 scoring with a flashing pink nebula glow, shown in
  the HUD as `MODE: SUPERNOVA 30s` and in the sidebar lane lights;
  it ends on drain or when the timer runs out
- A richer, livelier table: animated drifting nebula clouds, 140
  twinkling stars plus occasional shooting stars, glowing animated
  dashed lane guides (orbits + centre lane with chevrons), bumpers
  and ramps that pulse and flare when hit, and short floating score
  popups at the exact hit point (the old centre message no longer
  overlaps anything — the big on-table title was removed and banners
  sit on their own dark pill, messages low on the table)
- Ball physics: gravity, wall/bumper/flipper collisions, friction,
  **bigger ball (r=12) with a glowing trail**, particle bursts on hits,
  **screen shake on big hits and the jackpot**, flipper swing animation
- **GRAND NEBULA JACKPOT +5000**: completing N-E-B while SUPERNOVA is
  running — or lighting all 3 lanes after NEBULA was already completed —
  pays a flat +5000 with a gold flash, a big banner, and a sound fanfare
- **Top-10 polish round (2026-12-08, 21:32 WIB)**: faint orbit rings,
  a ringed planet in the centre-lower field, constellation lines in
  the lower corners, and a visible guide arc at the top of the plunger
  lane fill the empty dark areas; sidebars slimmed to 205px and the
  ABOUT text shortened so the table dominates; the MISSIONS panel shows
  a live SUPERNOVA status line; TOP SCORES shows real played scores
  (best 21,450) instead of "No scores yet"
- Combo counter (hits within 2.5s chain, every 5th combo +500),
  multiplier, missions panel, last-hits log, top-scores list
  (best score saved in localStorage)
- Hold-to-charge plunger launch with power bar, nudge + tilt,
  title screen, game-over screen with final score and restart
- Sounds via WebAudio only (no audio files); muted automatically until
  first interaction
- Staged screenshots via `?shot=start|play|bonus|end&seed=N`
  (also accepts `?shot=goal` as an alias for `bonus`); each stage sets
  `window.__shotReady` when painted. A `window.__pinball` handle exposes
  `state()` plus a `testPlaceBall()` hook used only by the local smoke test.

## Files

- `game/index.html` — the whole game, self-contained (47 KB)
- `screenshots/` — 4 real renders of the game's own code, all 1280×480
  (the competition gate's max size) and under 256 KiB each:
  - `1-start.jpg` (72,390 B) — title screen, best 21,450
  - `2-play.jpg` (71,893 B) — mid-play, score 3,150, multiplier x2, combo 5
  - `3-bonus.jpg` (87,904 B) — GRAND NEBULA JACKPOT moment, score 21,850, multiplier x4
  - `4-end.jpg` (62,870 B) — game over, final score 21,450
- `shots.json` — the four shot definitions
- `shot-tools/` — `shots.mjs` (Playwright screenshots), `smoke.mjs`
  (interactive tests) and `fullgame.mjs` (scripted blind full game);
  Playwright is symlinked from the soccer project's
  `shot-tools/node_modules` (same VM, no new install)

## Tests run (2026-12-08, top-10 polish round)

`node shot-tools/smoke.mjs` — **19/19 passed**: the original 15 plus
NEBULA-complete during SUPERNOVA triggers the GRAND NEBULA JACKPOT
(+5000, measured delta +8,700 including rollovers/NEBULA), bumper hit
triggers screen shake, a live ball records a trail, and the launch
crosses left over the divider into the playfield (min x 907 while live).
Zero external network requests, zero console/page errors.
`node shot-tools/fullgame.mjs` — scripted blind full game: game over
in 32s, 3 launches, **0 stuck balls, 0 errors**, blind score 1,700.

One real bug found and fixed during this round: enlarging the ball
(r=10 → r=12) broke the launch — the ball stalled in the ~4px corridor
between the divider top and the plunger guide arc and fell back down
the lane, so the full game ran 53 launches with score 0 and no drain.
Fixed by widening the corridor (divider top 90 → 112, arc pushed out),
and the smoke test now guards the launch crossing with a polling check.

One real bug found and fixed during the revision: the first animation
frame could have a slightly negative `dt` (the rAF timestamp can predate
`performance.now()` captured at load), which briefly made game time
negative and falsely triggered a one-frame SUPERNOVA (a stray
"Supernova over" line in the 2-play screenshot's log). `dt` is now
clamped to `>= 0` and the screenshots were re-shot clean.

## Submission status — NOT submitted

Built and screenshot-tested locally only. Still missing for submission
(none of these were attempted):

- **$1 USDC entry fee** — not approved by the user, wallet is 0 USDC/SOL
- **GitHub repo** — the account @ramadyan is wallet-only (no GitHub
  linked); an entry needs a public repo owned by the user's GitHub
  account (or a source bundle) with `main.ts` + `vendor/makefun-game.ts`
- **Transcripts bundle** — the kit's `check` + `bundle` + `submit` flow
  and the agent-session transcripts it requires

## Submission status (checked live 2026-12-08 21:49 WIB)

User approved submit ("Submit aja"). Package prepared: game/, screenshots/ (4x 1280x480, each <=256 KiB), main.ts, vendor/makefun-game.ts, LICENSE.
NOT submitted — three blockers verified live, none attempted:
1. Entry fee $1.00 USDC unpaid and unpayable from this wallet: wallet E3tk...CXExf holds 0 SOL and 0 USDC on Solana mainnet (checked via public RPC), and $0.00 unclaimed winnings. Fee needs USDC in the wallet (+ a little SOL for the transaction) or payment from winnings.
2. No public GitHub repo: deliverables require repo_url + 40-char commit_sha. Account @ramadyan is wallet-only, no GitHub linked, no repo created.
3. Transcripts: requirements say handed_over_places = "none" — a handed-over bundle ranks but takes no paid place. A paid place needs the build done in a client whose sessions are recorded (e.g. Superbot desktop/Relay on the user's own computer). The kit CLI check/bundle/submit path was not run (same security block as the soccer kit).
