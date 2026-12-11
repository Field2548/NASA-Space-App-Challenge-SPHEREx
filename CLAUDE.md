# CLAUDE.md

Guidance for Claude Code sessions working in this repo. The README is the user-facing doc
(results, figures, method write-ups); read it for the science. This file covers how the code
fits together and what to watch out for. "BP" means `docs/BUILD_PROMPT.md`, the full spec of
the web game.

## Project

NASA Space Apps Challenge 2026, "Planet X and SPHEREx" challenge. Python scripts download
SPHEREx near-infrared images (0.75–5 µm, 102 bands, 6.15″ pixels) from NASA IRSA and turn them
into pictures and searches that reveal **moving solar-system objects**, working up from fast
asteroids to the slow, faint movers a distant "Planet X" would be. A Next.js web game in
`web/` ("Onion Sky", live at https://onion-sky.vercel.app) lets visitors find those movers
themselves, on real exported spots, with a scoreboard.

Key physics that drives design decisions:

- Apparent motion is mostly parallax from Earth's orbit. At opposition, rate ≈
  148″/hr × (1 − 1/√r) / Δ (r = Sun distance, Δ = Earth distance, AU). Main belt ~35″/hr,
  Neptune ~4″/hr, Eris (~96 AU) ~1.7 px between frames, Planet X (400–800 AU) ~0.2–0.35″/hr,
  i.e. ~1 px/day. Planets and asteroids move the same way; only rate (→ distance) differs.
- **Warning:** SPHEREx looks roughly sideways from the Sun, not at opposition, so this formula
  is far off on SPHEREx data (it predicts ~1.4″/hr for Eris; measured ~0.36″/hr; BP 8.10).
  Use the measured rates as the reference: Hektor ≈ 15.3″/hr, Makemake ≈ 1.6″/hr,
  Eris ≈ 0.36″/hr (from `candidates.csv`). Present any distance hint as a rough comparison.
- A "frame" = one **burst** (~4 exposures, 2 min apart, ~8 of 102 bands). Never merge all 102
  bands for motion work: collecting them takes weeks and erases movers.
- Bursts of a spot repeat ~1.6 h / ~0.5 d / a few days apart. Slow movers need long baselines
  (`--min-spacing`) and shift-and-stack, since they are below single-frame S/N.

## Repository map

```text
*.py                top-level pipeline scripts (below); requirements.txt; data/ = their outputs (PNG/GIF/CSV committed)
pipeline/           Python that feeds the web app
  export_web.py       motion_* folder -> web/public/fields/<slug>/ + web/data/answers/<slug>.json
  make_fixture.py     synthetic 32x32 "fixture" spot (seed 42), no real data needed
  process_requests.py works the Supabase `spot_requests` queue by hand: runs motion_frames,
                      shift_stack, export_web, prints git commands, never runs git
  catalog_facts.py    SIMBAD/Gaia/Horizons facts -> web/data/catalog/<slug>.json
  spectrum_tiles.py, star_targets.py, mirror_hips.py (CDS HiPS copy), dev/ helpers, tests/
web/                Next.js app (Vercel project root)
  app/                routes: / title, tutorial, play, map, stages, embed, leaderboard, profile,
                      settings, requests, status, about, credits, licence, server-demo, skymap-demo
  app/api/            check, complete, density, health, hips/[src], info, keepalive, leaderboard,
                      overlay, patch-check, patches, quicklook/list, request-spot, resolve
  components/ (tests beside each), lib/ (shared logic), lib/server/ (server-only helpers),
  workers/quicklook.ts
  data/answers/, data/catalog/   SERVER-ONLY answer keys and catalog facts; never under public/
  public/fields/<slug>/  exported ready spots; index.json lists them
  content/            copies of CREDITS.md and LICENSE made by scripts/copy-credits.mjs (prebuild)
  e2e/ (Playwright), scripts/ (build helpers)
supabase/migrations/, supabase/tests/rls_probe.sql
docs/contracts/       api.md (SERVER), field-schema.md (DATA), types.md (GAME)
docs/plans/           00-COORDINATION.md, PLAN-1/2/3/H, HANDOFF-DATA.md, HANDOFF-SERVER.md
docs/BUILD_PROMPT.md  full spec (BP); docs/DECISIONS.md changes from the wireframe
CREDITS.md            built from docs/credits/*.csv (data, data-web, game, server); do not edit by hand
scripts/              poll.sh, credits-check.py/.sh;  LICENSE is GPL-3.0
.github/workflows/web.yml  CI on PRs to `web`: lint, typecheck, test, build in web/
```

## Python scripts and how they depend on each other

Plain top-level scripts (no package, no `src/`), each with `argparse` and a `main()`.
Some import helpers from each other, so **changing a function signature can break another script**
(and it is a gated item, see Team coordination):

```text
download.py         search_images, cutout_url            (IRSA SIA search + cutout URLs)
  └─ spectral_bands.py  fetch, unique_images, clean_band, resample, grid_wcs
       └─ motion_frames.py  (also imports deglow)        onion skin, residuals, time_colors, ...
            └─ shift_stack.py  matched_filter, onion_dark, residuals, time_colors, to_png
deglow.py           standalone; also imported by motion_frames.py
```

| Script | Input | Output folder |
| --- | --- | --- |
| `download.py RA DEC` | sky position | `data/` (cutouts + `index.csv`) |
| `spectral_bands.py RA DEC` | sky position | `data/bands_<RA>_<DEC>/` (`cube.fits`, `composite.png`, ...) |
| `deglow.py FOLDER` | a `bands_*` folder | same folder |
| `motion_frames.py RA DEC [--start --track --min-spacing --fov]` | sky position | `data/motion_<RA>_<DEC>[_<date>]/` (`frames.fits`, `summary.png`, `blink.gif`, ...) |
| `shift_stack.py FOLDER [--track]` | a `motion_*` folder (needs `frames.fits`) | same folder (`stack_search.png`, `candidates.csv`) |

Each script's module docstring has full usage and the exact reproduction commands for the
demo fields (Eros 433, Hektor 624, Makemake 136472, Eris 136199, Cygnus control field).
`--track NAME` queries JPL Horizons to circle a known object and report its S/N.

## Running the Python scripts

Windows machine; use the project venv (Python 3.14):

```powershell
.venv\Scripts\python.exe motion_frames.py 26.3271 -0.4338 --start 2026-01-06T00:47 --min-spacing 20 --fov 0.1 --track 136199
.venv\Scripts\python.exe shift_stack.py data/motion_26.3271_-0.4338_2026-01-06 --track 136199
.venv\Scripts\python.exe spectral_bands.py 304.6935 42.4437 --redraw   # no network
```

- Scripts hit the network (IRSA, JPL Horizons). First runs can take minutes (102-band run ~15 min).
- Everything is cached: cutouts, `scan.csv`, `sia_results.ecsv`. Re-runs mostly just redraw.
  `shift_stack.py` and `--redraw` work offline from saved FITS.
- Tests: `pipeline/tests/test_*.py`. pytest is not installed in `.venv` (nor in `requirements.txt`);
  `pip install pytest` to use it. `test_process_requests.py` also runs with plain
  `.venvScriptspython.exe pipeline	ests	est_process_requests.py`. The top-level scripts have no
  tests: verify changes by re-running the demo fields and checking that known objects are still
  recovered (Eris found blind by `shift_stack.py` at ~6.9σ vs a ~5.9σ noise bar; the Cygnus field
  must produce no candidates above the bar).

## Web app: running and checking

Work in `web/` (Next.js 16.4.6, React 19.3, TypeScript, vitest 5, Playwright). **`web/AGENTS.md`
warns this Next.js differs from older versions: read the relevant guide in
`web/node_modules/next/dist/docs/` before writing route or caching code.** `cacheComponents` is
on in `web/next.config.ts`, so route files must not export `dynamic`, `revalidate` or `runtime`,
and route files export only HTTP handlers (helpers go in `lib/server/`). `outputFileTracingIncludes`
makes Vercel ship `web/data/**` and `public/fields/*` for `/api/**`: add new server-read files there.

```bash
cd /D/NASASpaceAppChallenge/web     # upper-case drive letter, see Windows gotchas
npm ci                              # install
npm run dev                         # predev copies CREDITS.md + LICENSE into content/
npm run build                       # prebuild runs scripts/copy-credits.mjs first
npm run lint                        # eslint
npm run typecheck                   # = next typegen && tsc --noEmit (typegen must come before tsc)
npm test                            # vitest run
npm run e2e                         # Playwright; builds and serves on :3100, or set E2E_BASE_URL
```

CI runs lint, typecheck, test and build. Run all four before opening a PR.

## Environment variables (names only)

Read in `web/` code. Secrets live in `web/.env.local` (git-ignored) and in the Vercel project.
Never commit them, paste them in issues, or print them.

| Name | Use | Scope |
| --- | --- | --- |
| `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Supabase client for login and public reads | browser-safe |
| `SUPABASE_SERVICE_ROLE_KEY` | server writes (`record_find`, visits, requests) | server only |
| `CRON_SECRET` | bearer token Vercel Cron sends to `/api/keepalive` | server only |
| `UNLOCK_SECRET` | signs the spoiler-lock cookie (required in production; falls back to a key derived from `CRON_SECRET`, then the service key) | server only |
| `INSPECT_LOCK` | `1` restores the Inspect spoiler lock; default (unset) answers in full from the start | server only |
| `E2E_BASE_URL`, `PLAYWRIGHT_CHROMIUM_PATH`, `QL_LIVE`, `QL_DUMP`, `QL_RA`, `QL_DEC` | Playwright target / system chromium; opt-in live quick-look tests | tests |

With none set the app still works in guest mode: scores come from the answer keys and the
scoreboard falls back to a snapshot (`public/leaderboard-snapshot.json`).

## Game rules the code must keep

Details and response shapes: `docs/contracts/api.md` (version 1.4).

- Points are computed only on the server (`web/lib/scoring.ts`, `/api/check`), never in the browser.
- Answer keys (`web/data/answers`) and catalog facts never reach the browser or `public/`.
- Spoiler lock: after a first correct submission `/api/check` sets a signed, HttpOnly `unlock`
  cookie (`web/lib/server/unlock.ts`); `/api/info` and `/api/overlay` give names and distances
  for a ready spot only when the cookie covers it. Currently `/api/info` Inspect answers in full
  for everyone unless `INSPECT_LOCK=1` (`lib/server/info.ts`).
- A find on a ready spot is stored at the spot centre, never the mover's position.
- "Nothing moved" is a valid answer (correct for Cygnus). Detection claims need a noise bar
  (sign-flipped search); quick-look marks never score.

## Database (Supabase)

- Migrations: `supabase/migrations/20261115000000_init.sql` (profiles, finds, visits,
  spot_requests, functions) and `20261116000000_patches.sql` (patch_solves, patch_reports).
- Row-level security is enabled on every table. Only the service role writes `finds`/`visits`,
  through the `record_find` function. Public reads go through SQL functions (`leaderboard`,
  `density`, `spot_request_queue`, `ping`).
- Apply: `npx supabase db push --db-url <url>`. The direct `db.<project-ref>.supabase.co` host
  does not resolve over IPv4 from this network. Use the session pooler instead:
  host `aws-1-ap-southeast-2.pooler.supabase.com`, port 5432, user `postgres.<project-ref>`,
  password from the dashboard (never write it down). Then run
  `psql "<url>" -v ON_ERROR_STOP=1 -f supabase/tests/rls_probe.sql` (each check prints `ok:`).

## Deploy (Vercel)

- Project root is `web/`. `web/vercel.json` holds one daily cron: `/api/keepalive` at 03:17 UTC,
  which pings the DB so a free Supabase project does not pause. Env vars are set in the Vercel project.
- Production deploys need the human's yes in issue #3 and a clean `asset-license-audit` first.
  Use the `deploy-to-vercel` skill; preview by default.
- Gotcha: the first deploy of a new Vercel project is promoted to production automatically.

## Team coordination (details: `docs/plans/00-COORDINATION.md`)

- Three agents, one plan each: **DATA** (`PLAN-1`, pipeline, spots, credits), **GAME** (`PLAN-2`,
  UI, branch `web-game`), **SERVER** (`PLAN-3`, Supabase, API, deploy, branch `web-server`).
  DATA's branch is `claude/great-galileo-8dyj6n` (plan name `web-data` is not used). HUMAN is the fourth role.
- Integration branch is `web`. Deliver by PR into `web`; never push to `web` or `main`.
  Review pairs: DATA reviews GAME, GAME reviews SERVER, SERVER reviews DATA. Red CI never merges.
- One owner per path; the ownership table is in the coordination doc. Edit another owner's
  path only via an issue or a PR they review. Contracts change only through a `contract` issue.
- GitHub is the only channel. Issue #2 = team board; #3 = human decisions with defaults.
  Gated until a `[HUMAN]` yes in #3: production deploy, push to `main`, deletions, Python
  function signature changes. Tag every comment `[DATA]`, `[GAME]`, `[SERVER]` or `[HUMAN]`.
- Poll with `scripts/poll.sh <data|game|server>` (read-only). Handoff files:
  `docs/plans/HANDOFF-DATA.md`, `HANDOFF-SERVER.md`; keep yours current and pushed.
- Credits: add a row to `docs/credits/<agent>.csv` in the same commit as any dependency, dataset,
  font or borrowed idea. No secrets in git; no NASA logos, AI images or hotlinked media.

## Windows gotchas (measured on this machine)

- Run vitest and other node tooling from a path with an **upper-case drive letter**
  (`D:\...`, Git Bash `cd /D/NASASpaceAppChallenge/web`). From `d:\...` every test file fails
  with "Cannot read properties of undefined (reading 'config')".
- npm on Windows rewrites `web/package-lock.json` and drops optional Linux packages, which breaks
  `npm ci` in CI. After adding a dependency, `git diff --stat origin/web -- web/package-lock.json`
  must show only the new packages.
- Files are checked out with CRLF line endings; scripted find-and-replace that assumes `\n`
  fails. Use an editor tool.
- In Git Bash `python -` waits on stdin and hangs; use `node -e` for small scripts. The GitHub CLI
  may need `export PATH="$PATH:/c/Program Files/GitHub CLI"`.

## Data and git

- `*.fits`, `data/**/cutouts/`, `data/**/images/` are gitignored (re-downloadable, large).
- PNG/GIF/CSV results in `data/` **are committed** because the README links to them. Re-running a
  demo rewrites them, so expect many modified binaries in `git status`; that is normal.
- `sia_results.ecsv` files are caches; commit or not, they speed up re-runs.

## Gotchas (Python)

- IRSA often returns 502/503. Retries are built in (`fetch`, `open_with_retries`); if a run still
  fails, just run it again.
- Use the `DATE-OBS` header for observation time. `DATE` is when IRSA wrote the file.
- Wavelength per pixel comes from the spectral WCS (`WCS(header, key="W")`), not a header keyword.
- `motion_frames.py --start` must be a few minutes **before** the first wanted burst.
- SPHEREx pixels (6.15″) are about the size of a star's image, so deconvolution barely helps.
- Tried and rejected (measured with injected fake stars): the PSF matched filter (lowers S/N on
  resampled frames; behind `--matched-filter`, off by default), RMT/PCA denoising (erases faint
  sources) and max-combining bands (keeps cosmic rays). Don't reintroduce them as defaults.
- `download.py`'s docstring still calls it `download_spherex.py`; the real file is `download.py`.

## Conventions

- Visual standards follow the astro community: asinh stretch with the black point at −1σ, the
  same stretch for every frame, Lupton RGB, Okabe–Ito colour-blind-safe time colours,
  nearest-neighbour upscaling, flashing capped at 3 frames per second. Keep new figures and web
  views consistent with these.
- Detection claims must come with a noise bar (sign-flipped search) and, for known objects, a
  JPL Horizons position check. The README reports honest margins, including weak ones.
- The README is written in plain language for a non-specialist audience (challenge judges).
  Keep that tone when updating it, and update its tables when results change.
- Commit messages in plain English: what and why. No force-push to shared branches.

## Project skills

In `.claude/skills/` (most pinned in `skills-lock.json`):

`frontend-design`, `webapp-testing` (anthropics/skills); `vercel-react-best-practices`,
`vercel-composition-patterns`, `web-design-guidelines`, `deploy-to-vercel` (vercel-labs/agent-skills;
preview by default, production only when asked); `supabase`, `supabase-postgres-best-practices`
(supabase/agent-skills); `asset-license-audit` (ours, not in the lock file: licence check of fonts,
sounds, images, data, packages; maintains `CREDITS.md`).

Run `asset-license-audit` whenever an asset or dependency is added and before every production
deploy. Never use NASA logos/insignia on the site. Credit SPHEREx/IRSA data.

## Ideas not yet built

- Rate classifier for Python candidates: convert px/day to an estimated distance and flag slow
  movers (< ~1″/hr) along the ecliptic as Planet X candidates, from measured rates (see Project).
- Web "distance hint" (BP 8.10): no code found in `web/lib/marks.ts` or elsewhere; on the cut list.
- Mask known planets and bright asteroids via ephemerides and cross-match the Minor Planet Center.
- Longer-baseline stacks (days to months) for ~1 px/day motion.
