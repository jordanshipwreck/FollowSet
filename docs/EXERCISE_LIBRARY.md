# Exercise library: reviewed demos and reference videos

**Status:** spec only, not built. Backlog item from Jordan, 2026-12-06. Open decisions: `BRAIN.md` §6 and the end of this file.
**Paste into Antigravity:** this whole file. Build phase 1 first, open a PR per phase, and keep `fitty-v2` untouched (R2).

## 1. Problem

The app's exercise demos come from `public/media/<slug>/` (38 GIFs, 39 stills, 16 SVG illustrations, ~74 MB in git). Jordan reports some are wrong. A frame-by-frame pass (6 frames per GIF, Claude, 2026-12-06) agrees: **14 of 38 GIFs show the wrong exercise or the wrong form.** The media is AI-generated, and that's where most of the errors come from.

There's no record of where each file came from, who is in it, whether anyone reviewed it, or whether we're allowed to use it. The still (`01.jpg`) and the GIF for the same move usually show **different people**, so the thumbnail doesn't match the demo.

## 2. Goal

1. A **reviewable exercise database**: every move has one approved demo, a review status, and a provenance record. Jordan can look at each demo on his phone, approve it, or flag it with a reason.
2. **Three reference videos per move**, so new demos (a new creator, angle, or look) can be produced from them instead of starting from a text prompt.
3. **Two ways to make a demo:** the creator records it, or it's generated from the reference motion using the creator's own trained likeness (a LoRA or similar identity model), with written consent.

## 3. Audit of the current demos (seed for the first review)

Source: 6 evenly spaced frames per GIF. It's a first pass, so Jordan's review overrides it.

| Verdict | Count | Moves |
|---|---|---|
| **Wrong** | 14 | `band-lying-leg-curl` (push-up position, no band) · `cable-woodchop` (low-to-mid, program says high-to-low) · `chest-supported-db-row` (one-arm bench row, no chest support) · `face-pull` (straight-arm pull, single handle, no rope to the face) · `hollow-hold` (crunches with hands behind the head) · `incline-db-curl` (upright seat, no incline) · `neutral-grip-lat-pulldown` (pressing a straight bar overhead) · `reverse-crunch` (sits up into a tabletop) · `rope-pushdown` (single ring handle, no rope) · `seated-cable-row` (bar comes from above, so it's a pulldown) · `seated-calf-raise` (leg kicks, no weight on the knees) · `seated-leg-curl` (a leg extension machine) · `single-arm-cable-row` (straight-arm swing from a high pulley) · `standing-db-calf-raise` (hopping) |
| **Questionable** | 2 | `overhead-rope-triceps-extension` (bar, not rope) · `seated-cable-chest-press` (plate machine, not cable) |
| **Looks right** | 22 | barbell-box-squat, cable-curl, cable-fly-high-to-low, cable-lateral-raise, cable-pull-through, db-curl, db-romanian-deadlift, db-skull-crusher, dead-bug, flat-db-press, front-plank, hammer-curl, hip-thrust, incline-db-press, kneeling-cable-crunch, lat-pulldown, leg-extension, pallof-press, reverse-cable-fly, seated-db-shoulder-press, side-plank, triceps-pushdown |
| **No video** | 17 | 16 warm-ups and stretches (SVG illustration) and `incline-treadmill-walk` (still only) |

Catalog mapping issues to check at the same time: "Reverse crunch on bench" uses the floor reverse-crunch demo, and "Seated calf raise, DB on knees" uses the machine-style slug.

## 4. Candid notes before building

- **Generated form demos are the problem, not the fix.** Today's errors are typical of text-to-video: the model produces something plausible-looking with the wrong equipment, path, or joint action. Generation only works if (a) it's driven by a **real reference motion** (video-to-video / motion transfer), not a text prompt, and (b) **every output passes human review** before users see it. No auto-publish, ever.
- **Cost is mostly rerolls and review time, not the per-second price.** Official rates in Aug 2026 ran about $0.05–$0.70 per second of video depending on model and resolution. ~55 moves × 3 clips × 6 s ≈ 1,000 s, so about $50–$700 a pass. With 3–5 attempts per usable clip that becomes roughly $150–$3,500 (Veo 3.1 Lite low end, top-tier 1080p high end), plus Jordan's review time on every clip. Recording a creator for a day is often cheaper and always more accurate.
- **The three references should be real footage.** If they're generated, errors compound. Recommendation: the three references are recorded (front, side, 45°) by a qualified person; generated demos are derived from them.
- **A likeness model is a legal asset.** An influencer's LoRA needs a signed consent and license: what it can be used for, for how long, who holds the weights, takedown on revocation, and no use outside their own programs. Without that, don't train one.
- **Don't put more video in git.** 74 MB of GIFs already ships in the repo, and GIF is the heaviest format there is. Approved demos should be short MP4/WebM loops (a fraction of the size). Reference clips are production inputs and never ship in the app bundle.

## 5. Phases

| # | Phase | Delivers | Jordan tests |
|---|---|---|---|
| 1 | **Review what we have** | Provenance and review fields in the catalog; a Review screen; flags saved and exported | Opens Review on his phone, approves or flags all 38 demos, exports the result |
| 2 | **Fix the wrong ones** | Replacement demos for every flagged move, MP4 loops, matching stills | Re-reviews the replaced moves; nothing flagged remains |
| 3 | **Reference set** | 3 recorded reference clips per move, stored outside the app bundle | Spot-checks the references for 5 moves |
| 4 | **Creator demos** | In Studio, a creator records a demo per move, or (later) requests a generated one from their consented likeness; both go through review | A test creator's program shows their own demos after approval |

Phase 4 depends on the cloud being on (`docs/CLOUD.md`) and on the likeness consent terms.

## 6. Phase 1 spec (build this first)

### 6.1 Data: `public/exercises.json` and `catalog/exercises.csv`

Add **optional** fields to each entry. Nothing else in the app changes shape. This is the catalog, not `fitty-v2`.

```ts
interface DemoRecord {
  src: string;            // "media/<slug>/demo.gif" (later .mp4)
  still: string;          // thumbnail; must show the same person and move as src
  source: "generated" | "recorded" | "stock" | "illustration" | "unknown";
  maker?: string;         // tool/model or person who made it, e.g. "Kling 3.0", "Jordan (iPhone)"
  talentId?: string;      // whose likeness, if a real person; see consent log
  license?: string;       // "owned" | "licensed:<terms>" | "unknown"
  status: "unreviewed" | "approved" | "flagged" | "rejected";
  reviewNote?: string;    // why it was flagged
  reviewedAt?: string;    // YYYY-MM-DD
}

interface ReferenceClip {
  angle: "front" | "side" | "45";
  uri: string;            // storage location, never inside public/
  source: "recorded" | "generated";
  talentId?: string;
}

// VaultEntry gains:
demo?: DemoRecord;
references?: ReferenceClip[];   // target: 3, one per angle
```

Backfill every existing entry with `source: "generated"` for GIFs (the stills/GIF mismatch suggests a generator; confirm with Jordan), `"illustration"` for SVGs, `license: "unknown"`, `status: "unreviewed"`. Seed `reviewNote` from §3 for the 14 wrong and 2 questionable moves, but leave status `unreviewed` so Jordan's call is the record.

### 6.2 Review screen

- Route: You → **Exercise review** (hidden unless the URL has `?review=1`, which sets `localStorage["followset-review-on"] = "1"` so it stays on). Not visible to normal users.
- One card per media slug (54 today; several catalog entries share one demo): the demo playing large, the still next to it, name, cues, current status and note.
- Buttons: **Approve**, **Flag** (requires a short reason; quick chips: wrong exercise, wrong equipment, bad form, still ≠ demo, other), **Skip**.
- Filters: unreviewed / flagged / approved / no video. Progress: "23 of 54 reviewed".
- Storage: new key `followset-review-v1` in localStorage, `{ [slug]: { status, note, reviewedAt } }`. **Never** `fitty-v2`.
- **Export:** a button that downloads `review.json`. A maintainer (or Antigravity) merges it into `public/exercises.json` in a PR. No in-app write to the catalog.
- Phone width first; works offline.

### 6.3 Tests

- Unit: every catalog entry's `demo.status` is a valid value; every `still` and `src` exists on disk; review state round-trips; `fitty-v2` is untouched by review actions.
- Browser: add `tests/browser/review.js`: open with `?review=1`, flag one move with a reason, approve one, export, and check the JSON.

### 6.4 Done means

Jordan has reviewed all 54 moves on his phone, the export is merged into the catalog in a PR, and `BRAIN.md` §6 shows the counts. Rendering the screen is not done.

## 7. Phase 2–4 notes (spec later)

- **Format:** MP4 (H.264) + WebM loops, ≤ 6 s, ≤ 720p, muted, `playsinline loop`, still = first frame. Bump the media cache in `public/sw.js` when paths change.
- **Generation pipeline (if chosen):** reference clip → motion transfer onto an approved identity → review queue → approved demo. Record model, seed, and reference used in `DemoRecord.maker`. Never text-to-video for form demos.
- **Consent log:** `docs/TALENT.md` (no personal contact details in the public repo): talent id, what they consented to, date, expiry, revocation steps. A revoked talent's demos are pulled from the catalog in the next release.
- **Creator recording in Studio** already exists per program item (`Item.videoRef`). Phase 4 extends it so a creator's approved demo can attach to the catalog move, not just one program.

## 8. Open decisions (asked 2026-12-06)

| # | Question | Recommendation |
|---|---|---|
| L1 | Where the review happens | In-app hidden Review screen with JSON export |
| L2 | Where reference clips and new demos are stored | Supabase storage once the cloud is on; until then a private folder/drive outside the repo, with only approved MP4s in `public/media` |
| L3 | How replacements and references are made | Recorded references; generated demos only via motion transfer from them, always reviewed |
| L4 | Creator likeness (LoRA) | Later, and only with a signed license; not in the first build |
| L5 | Marketplace scope | Internal first (fix the Followset Original), creator demos in phase 4 |
| L6 | Where today's media came from | Jordan to confirm the tool/source and that we have the rights |
