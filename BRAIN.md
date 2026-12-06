# FollowSet Brain

**The single source of truth for FollowSet.** Every agent and every tool (Claude Code, Google Antigravity / Gemini, Cursor, Copilot, a human) reads this file before doing any work, and updates it in the same commit or PR as any significant change. `CLAUDE.md`, `AGENTS.md`, and `GEMINI.md` exist only to point here.

If this file and the code disagree, the code is what ships. Fix this file in your PR.

Last updated: 2026-12-06

---

## 1. Rules that are never broken

| # | Rule | Why |
|---|---|---|
| R1 | **Never push or commit straight to `main`.** Work on a branch, open a pull request, merge only with Jordan's OK. | A push to `main` runs `.github/workflows/pages.yml`, which tests, builds, and **deploys the live app** to https://jordanshipwreck.github.io/FollowSet/. |
| R2 | **Never change the localStorage key `fitty-v2`** or break the v2 data shape. Add optional fields only. | Phones already hold real workout history under that key. A new key or a breaking migration loses it. |
| R3 | **Update this file in the same PR** as any significant change (see §9 Update protocol). | Different tools build this app. This file is how they stay in sync. |
| R4 | **Never commit secrets.** The Supabase anon key and URL are repo *variables*; the Anthropic key is a Supabase *secret*. | The repo is public. |
| R5 | **Don't call something done until it's verified.** `npm test` and `npm run build` pass; screens are checked in a browser. Mocked things say MOCKED in code and in §6. | Compiling is not working. |
| R6 | **One driver per file set.** If another agent or thread is working on files, don't edit them; coordinate first. | Concurrent edits from different tools collide. |

## 2. What FollowSet is

A workout PWA and creator marketplace. Follow a program (the Followset Original or one a creator built in Studio), run it on the gym floor with demos, rest timers, and the creator talking mid-set, log sets, grade each muscle (Gains Grade), and ask the AI coach about training, food, recovery, and labs. Works on phone, tablet, and desktop, offline-first.

- **Live app:** https://jordanshipwreck.github.io/FollowSet/
- **Owner:** Jordan (`jordanshipwreck`)
- **Repo:** https://github.com/jordanshipwreck/FollowSet

## 3. Where the details live

This file is the hub. Deeper docs own their own topics; don't copy their content here, link to them.

| Topic | File | Owns |
|---|---|---|
| Current state, rules, workflow, decisions index, change log | `BRAIN.md` (this file) | Everything an agent needs before starting |
| How it works and how to run, fix, maintain it | [`docs/SOP.md`](docs/SOP.md) | Workflow, data model, business rules, procedures, troubleshooting, known limitations |
| Full decision rationale | [`docs/DECISIONS.md`](docs/DECISIONS.md) | Options considered and why, per decision |
| Exercise library and demo videos | [`docs/EXERCISE_LIBRARY.md`](docs/EXERCISE_LIBRARY.md) | Demo audit, review workflow, reference videos, generated vs recorded demos (spec, not built) |
| Visual design | [`docs/DESIGN.md`](docs/DESIGN.md) | Tokens, type, color, motion, layout rules |
| Cloud (Supabase) | [`docs/CLOUD.md`](docs/CLOUD.md) | Setup steps, honest status per piece, smoke test |
| Phases and needs from Jordan | [`docs/ROADMAP.md`](docs/ROADMAP.md) | Phases 1–5, integrations, inputs only Jordan can provide |
| Browser and backend checks | [`tests/browser/README.md`](tests/browser/README.md) | Manual Playwright checks, RLS probe |
| Code layout | [`README.md`](README.md) | Folder-by-folder map |

## 4. Architecture and stack

| Layer | What |
|---|---|
| App | React 19 + TypeScript 5.9, built by Vite 7 into static files. No server needed. |
| Hosting | GitHub Pages, deployed by GitHub Actions (`.github/workflows/pages.yml`). |
| Offline | Service worker `public/sw.js`. App shell cache is stamped per build; media cache is `followset-media-v3` (bump it when replacing a media file at an existing path). |
| Local data | `localStorage` (`fitty-v2`, `followset-market-v1`, `followset-health-v1`, `followset-coach-v1`) and IndexedDB (`fitty-photos`, `followset-media`). Full shapes: `docs/SOP.md` → System structure. |
| Backup | Optional Google Drive backup (`drive.file` scope), JSON export/import. |
| Cloud (optional) | Supabase: Postgres + RLS, email-code auth, storage, edge functions (`coach`, `mcp`, `mcp-key`, `checkout`). Plain `fetch`, no supabase-js. Code in `supabase/` and `src/lib/cloud*.ts`. |
| AI coach | Built-in rules coach offline; Claude via the `coach` edge function when the cloud is on and the user is signed in. Any failure falls back to the built-in coach. |
| Outside assistants | One MCP server with a revocable connector key (Claude, ChatGPT, Grok). |
| Runtime | Node 22, npm (`package-lock.json`). |

## 5. Deploy, data, cloud, testing

**Deploy.** Merging a PR into `main` = shipping live. The workflow runs `npm ci` → `npm test` → `npm run build` → publish `dist/`. Pull requests run the same test and build without deploying, so a green PR check means the deploy will build.

**Data model.** `localStorage["fitty-v2"]` holds `AppState { version: 2, sessions[], settings }`. This is the same v2 format the earliest build wrote. Old phones keep their history with no migration step. Add optional fields only (R2). Full schema: `docs/SOP.md` → System structure.

**Cloud.** Off until the repo variables `SUPABASE_URL` and `SUPABASE_ANON_KEY` are set (Settings → Secrets and variables → Actions → Variables). Without them the build is local-only and everything still works. Setup and smoke test: `docs/CLOUD.md`.

**Testing.**

| Check | Command | Notes |
|---|---|---|
| Unit tests | `npm test` (vitest) | Runs in CI on every PR and push. |
| Type check + build | `npm run build` | `tsc` runs first; type errors block deploys. |
| Browser checks | `tests/browser/*` (Playwright) | Manual, before releases. See `tests/browser/README.md`. |

**Known test issues:** none open. The browser scripts are ES modules and pin the browser clock to 2026-10-27 09:00, so they run on any day (fixed 2026-12-06, see §10).

## 6. Current state

As of 2026-12-06.

| Area | State |
|---|---|
| Workout app (Today, Runner, Summary, Progress, Library, You) | **Live.** |
| Marketplace, Studio, AI coach, health/food/labs | **Live, local-only.** PR #7 squash-merged 2026-12-04 (`f52f386`); Pages deploy succeeded. |
| Supabase cloud | **Code merged, cloud off.** Schema/RLS tested on Postgres; app cloud code tested against a mock. Never run on a real Supabase project. Needs the repo variables (§5). |
| Payments (Stripe) | **MOCKED.** Subscribe runs in test mode and charges nothing. `checkout` returns 501. |
| Exercise demos | **14 of 38 demo GIFs show the wrong exercise or form** (Claude frame audit, 2026-12-06; list in `docs/EXERCISE_LIBRARY.md` §3). Stills and GIFs usually show different people. Made with Grok (Jordan's recollection); rights unconfirmed. Not yet reviewed by Jordan. |
| Exercise library (web review page, 3 reference videos per move, generated demos behind a review gate) | **Spec only, not built.** `docs/EXERCISE_LIBRARY.md`. Decisions #33–38 made 2026-12-06. |
| Native iPhone app | Not started. |
| Redesign | **10 decisions pending** from Jordan on the decisions page: https://claude.ai/artifact/AyLgaBoUrbCL3evxSQGuYb. Topics: merge, nav, publish, fee, prices, model, cap, suggest, connector, cloud. Check the page for current picks before redesign work. |

**Open work / next steps**

1. Jordan picks the 10 redesign decisions; record them in §8 and `docs/DECISIONS.md`.
2. Turn the cloud on: create the Supabase project, set the repo variables, run the `docs/CLOUD.md` smoke test.
3. Exercise library phase 1: build the web review page (`docs/EXERCISE_LIBRARY.md` §6), Jordan reviews all 54 demos, then regenerate the flagged ones through the review gate.
4. Known limitations to fix before the cloud goes public: `docs/SOP.md` → Known limitations.

**Needs from Jordan:** Supabase project URL + anon key, Anthropic API key, Stripe account, Apple Developer account, the platform fee, who can publish. Details: `docs/ROADMAP.md` → Needs from you.

## 7. How work gets done

| Who | Does |
|---|---|
| Jordan | Owner. Decides. Writes code in Google Antigravity (Gemini). Approves every merge to `main`. |
| Antigravity / Gemini | Primary coding tool. Works on a branch, opens a PR. |
| Claude | Coordinates and reviews: reviews PRs and branches, runs tests, keeps this file, the SOP, decisions, and change log current. Codes only when Jordan asks. |
| Any other tool | Same rules: read this file, branch, PR, update this file. |

**Every task, any tool:**

1. Read this file. Then read the docs in §3 that touch your task.
2. Check open PRs and branches so you don't collide with work in progress (R6).
3. Branch from `main`. Name it after the work (`feature/…`, `fix/…`, or your tool's convention).
4. Make the change. Keep `fitty-v2` intact (R2).
5. Run `npm test` and `npm run build`. For screen changes, check it in a browser at phone width.
6. Update this file per §9, plus any doc in §3 your change affects.
7. Open a PR with what changed and how it was checked. Don't merge it yourself; Jordan merges.

## 8. Decision log

One line per decision. Full options and rationale live in `docs/DECISIONS.md`; add the full row there and one line here.

| # | Date | Decision |
|---|---|---|
| 1 | 2026-10-27 | Rewrite from source in this repo (no more hand-editing minified output). |
| 2 | 2026-10-27 | React + Vite + TypeScript. |
| 3 | 2026-10-27 | Keep the v2 data format plus optional fields; no migration. |
| 4 | 2026-10-27 | Program repeats weekly; history keyed by date. |
| 5 | 2026-10-27 | Drive merge: per-session last-writer-wins. |
| 6 | 2026-10-27 | Floating 5-tab pill nav, full-screen runner. |
| 7 | 2026-10-27 | Visual direction: Rondesign reference (light glass, dark runner). |
| 8 | 2026-10-27 | Weight entry: steppers plus editable field. |
| 9 | 2026-10-27 | Light/Dark/Auto themes (pink accent half superseded by #10). |
| 10 | 2026-10-27 | Accent: lime `#d9f34a`. |
| 11 | 2026-10-27 | Prefill last weight; progression is a one-tap "Use X". |
| 12 | 2026-10-27 | Motion: CSS springs plus small JS. |
| 13 | 2026-10-27 | Web app now (phone, tablet, desktop); native iPhone later. |
| 14 | 2026-10-27 | First build: Studio + marketplace and the AI coach with health data. |
| 15 | 2026-10-27 | Mid-set talk: creator video/voice/text plus Ask Coach. |
| 16 | 2026-10-27 | Monthly per-program subscriptions; test mode until Stripe. |
| 17 | 2026-10-27 | Backend: Supabase. |
| 18 | 2026-10-27 | Plain `fetch` instead of supabase-js. |
| 19 | 2026-10-27 | One MCP server with a revocable connector key. |
| 20 | 2026-10-27 | Coach: built-in rules offline, Claude when signed in. |
| 21 | 2026-10-27 | Health: Health Auto Export import, own food log, manual labs. |
| 22 | 2026-12-05 | `BRAIN.md` is the single source of truth every tool reads first and updates per change; `CLAUDE.md` / `AGENTS.md` / `GEMINI.md` only point to it. |
| 33 | 2026-12-06 | Exercise demos are reviewed on a separate web page, not inside the app. |
| 34 | 2026-12-06 | Reference clips and drafts stay off-repo; Supabase storage once the cloud is on. Only approved MP4s ship in `public/media`. |
| 35 | 2026-12-06 | Demos are generated end to end (not recorded), behind a mandatory review gate. |
| 36 | 2026-12-06 | Creator likeness models (LoRA) allowed now, without requiring a signed license; consent log kept. |
| 37 | 2026-12-06 | Fix the Followset Original's demos first; creator demos in the marketplace later. |
| 38 | 2026-12-06 | Today's demo media is recorded as made with Grok. |
| 39 | 2026-12-06 | NSFW content is intended, but only as a separate adult product, working name "Follow Set X", with its own repo, hosting, payments, age verification, and verified signed likeness consent. A separate app under the same parent company, with separate accounts everywhere (a separate LLC is suggested). FollowSet stays SFW. |
| — | pending | 10 redesign decisions (§6). |

## 9. Update protocol

**What counts as significant** (update this file in the same PR):

- A feature added, removed, or changed in a way a user would notice.
- A data, storage, schema, or API change.
- A dependency, build, deploy, or CI change.
- A decision made (by Jordan, or a tradeoff you chose).
- Something found broken, mocked, or limited.
- A PR merged (update §6 and §10).

Typo fixes, refactors with no behavior change, and test-only tweaks don't need an entry.

**What to update:**

| Changed | Update here | Also update |
|---|---|---|
| Anything shipped | §10 Change log (one row, newest first) and §6 Current state | `docs/SOP.md` if procedures, rules, or the data model changed |
| A decision | §8 (one line) | `docs/DECISIONS.md` (full row) |
| Stack, hosting, storage | §4 or §5 | `README.md` layout if folders moved |
| Something broken or mocked | §6 and §5 known issues | `docs/SOP.md` → Known limitations |
| Look and feel | §10 | `docs/DESIGN.md` |
| Cloud | §6 | `docs/CLOUD.md` status table |

**How:** keep it short and factual. Write the date as YYYY-MM-DD. Say which tool made the change. Update "Last updated" at the top. Don't paste content from the docs in §3; link to them.

## 10. Change log

Newest first. One row per significant change. Entries before 2026-12-05 came from `docs/SOP.md`, which now points here.

| Date | Tool | Change |
|---|---|---|
| 2026-12-06 | Claude | Decision #39: NSFW only as a separate adult product; FollowSet stays SFW. Requirements in `docs/EXERCISE_LIBRARY.md` §7.3. |
| 2026-12-06 | Claude | Exercise library spec: tool recommendation (motion control: Kling 2.6, or Wan 2.2 Animate locally) and a content moderation policy with an automated NSFW check before review (`docs/EXERCISE_LIBRARY.md` §7.2–7.3). L7 pending. |
| 2026-12-06 | Claude | Recorded Jordan's exercise library picks (#33–38): web review page, fully generated demos behind a mandatory review gate, LoRA allowed now, media made with Grok. Added the local Mac Studio generation assessment (`docs/EXERCISE_LIBRARY.md` §7.1). |
| 2026-12-06 | Claude | Added the exercise library spec (`docs/EXERCISE_LIBRARY.md`): audit of current demos (14 of 38 GIFs wrong), a phone review screen with JSON export, 3 recorded reference videos per move, creator-recorded or reference-driven generated demos with likeness consent. Spec only. Decisions L1–L6 pending. |
| 2026-12-06 | Antigravity (Gemini 4 Carbon), reviewed by Claude | Fixed the browser checks: `tests/browser/*.js` converted from CommonJS to ES modules, and every page pins its clock with `page.clock.install` at 2026-10-27 09:00 so `e2e.js` and `market.js` pass on any day. `tests/browser/README.md` now says to install Playwright locally. All five scripts pass (e2e 18, market 15, motion 6, theme, toggle). |
| 2026-12-05 | Claude | Added `BRAIN.md` as the single source of truth, plus `CLAUDE.md`, `AGENTS.md`, `GEMINI.md` pointers so every tool loads it. Moved the change log here from `docs/SOP.md`. Decision #22. |
| 2026-12-04 | Claude | **Marketplace live (PR #7, `f52f386`).** Creator marketplace, Studio, AI coach, and Supabase cloud code merged and deployed. Cloud stays off until the repo variables are set. |
| 2026-10-27 | Claude | **v4: marketplace, Studio, coach.** New tabs Today / Discover / Coach / Progress / You (History moved under Progress, the Library is now the Exercise vault under Discover). Discover lists programs (free/paid/following filters, program sheet, follow, test-mode subscribe, remix). Studio builds programs from the vault or custom moves with creator video, voice notes, and talk lines, then publishes. Today and the runner follow the chosen program; rest days supported. Runner plays creator media/talk and has an Ask Coach sheet. Coach tab: chat (built-in rules coach, Claude when signed in), food log with macro goals, Health Auto Export import, lab entry with range flags, "Use your own AI" MCP connector. Tablet and desktop layouts (side rail, split workout screen). Supabase cloud written (schema + RLS tested on Postgres; MCP logic tested with the official MCP client; functions not yet deployed). Fixed: Coach page scrolled sideways on phones, desktop rail pill stuck on Today, "1 days"/"1 markers" copy. |
| 2026-10-27 | Claude | **v3 rebuild from source.** Vite + React + TypeScript replaces the 4 MB minified single file (now ~90 KB gzipped plus fonts). New UI: dark canvas, lime/lilac/peach bento cards, pill nav, full-screen runner with steppers and a ring rest timer. Program repeats weekly instead of ending Nov 1. Added: week navigation, last-time and progression hints, weekly volume chart, per-muscle sparklines, JSON import, Drive sign-out, step jump list, minimize-while-running bar, midnight rollover. Fixed: Drive sign-in timed out after 2 s (consent popup could never finish), Drive merge never applied edits from another device, catalog pointed the incline walk at a missing GIF, offline launch needed precached assets, photo zip names collided for repeat shots. Dropped: v1 `fitty-workout-log` import and the one-time Oct 26 "repair" that could overwrite a hand-logged Oct 26. |
| 2026-10-27 | Claude | **Motion + prefill.** Spring press feedback on every tappable item, sliding selection pills (tab bar, week strip), staggered screen entrances, step and rest transitions, stepper number roll, dial sweep, swipe-down-to-close sheets, Android tap haptic (`docs/DESIGN.md` → Motion). The weight now prefills with last time's weight; the progression suggestion is a one-tap "Use X" button instead of being prefilled. |
| 2026-10-27 | Claude | **Back to lime, themes kept.** Jordan rejected the pink. Accent is neon lime again (#d9f34a) in both Light and Dark; the Auto/Light/Dark setting stays. Dark theme is neutral near-black. Illustrations back to lime; media cache bumped to `followset-media-v3`. |
| 2026-10-27 | Claude | **Hot pink + light/dark themes.** Accent changed from lime to neon hot pink (#ff3d9a, dark text on pink fills). Added Dark theme and an Auto/Light/Dark setting (You → Appearance, stored as `settings.theme`). Warm-up/stretch illustrations recolored pink; media cache bumped to `followset-media-v2`. |
| 2026-10-27 | Claude | **Restyle to the Rondesign reference** (`docs/DESIGN.md`). Light warm canvas with blurred glows, white frosted cards, thin Outfit numerals, Doto dot-matrix timers, knob-pill Start/Log buttons, tick rings and tick charts, black ↗ buttons, black-pill tabs. The workout screen is dark mauve glass over the blurred demo frame. Fonts: Inter Tight replaced by Outfit + Doto. |
| 2026-10-26 | Cursor | v2 single-file build: End/Discard, Oct 26 Push seed, exercise catalog, demo GIFs, Drive sync, Settings gear. |
