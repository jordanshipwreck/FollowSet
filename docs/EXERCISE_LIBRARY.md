# Exercise library: reviewed demos and reference videos

**Status:** spec only, not built. Backlog item from Jordan, 2026-12-06. Decisions L1–L6 answered 2026-12-06 (§8).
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

## 4. Candid notes (kept after the decisions, so the risks stay on record)

- **Generated form demos made today's errors.** The current media came from Grok (Jordan, 2026-12-06), and text-to-video produces plausible-looking clips with the wrong equipment, path, or joint action. Jordan chose fully generated demos (L3 = B), so the **review gate in §6.4 is mandatory**: no generated clip reaches users until Jordan approves it.
- **Prefer motion-driven generation over text prompts.** Even with no recorded footage, generating from an approved clip (image-to-video from an approved start frame, or a motion/character-animation model driven by an approved reference) holds form far better than a fresh text prompt. Approved clips become the 3 references for the next generation.
- **Cost is mostly rerolls and review time.** Cloud rates in Aug 2026 ran about $0.05–$0.70 per second of video. ~55 moves × 3 clips × 6 s ≈ 1,000 s, so about $50–$700 a pass, or roughly $150–$3,500 with 3–5 attempts per usable clip. Local generation (§7.1) is free per clip but slow.
- **Likeness without a license (L4 = A).** Jordan allows creator LoRAs now. The risk: with no signed license, a creator can dispute or revoke use of their face after their demos are live, and nothing says who holds the trained weights. A one-page consent form (use, term, who holds the weights, takedown) is cheap; §7 keeps a consent log either way.
- **Grok terms (secondhand, confirm on x.ai):** the user owns the outputs and may use them commercially; xAI gives no IP indemnity, and real people can't be depicted in misleading ways. Purely AI-generated video may not be copyrightable in the US, so others could reuse it.
- **Don't put more video in git.** 74 MB of GIFs already ships in the repo, and GIF is the heaviest format. Approved demos become short MP4/WebM loops. Reference clips and rejected drafts stay off-repo.

## 5. Phases

| # | Phase | Delivers | Jordan tests |
|---|---|---|---|
| 1 | **Review what we have** | Provenance and review fields in the catalog; a separate web review page; verdicts written into the catalog | Opens the review page on his phone, approves or flags all 54 demos |
| 2 | **Fix the wrong ones** | Regenerated demos for every flagged move (MP4 loops, matching stills), each passing the review gate | Re-reviews the replaced moves; nothing flagged remains |
| 3 | **Reference set** | 3 approved clips per move (front, side, 45°), stored off-repo, used to drive future generation | Spot-checks the references for 5 moves |
| 4 | **Creator demos** | A creator records a demo, or has one generated from their LoRA; both go through the same review gate | A test creator's program shows their own demos after approval |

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
  addedAt?: string;       // YYYY-MM-DD; drives the review gate (§6.4)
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

Backfill every existing entry with `source: "generated"`, `maker: "Grok"` for GIFs and stills (L6), `"illustration"` for SVGs, `license: "unknown"` until the xAI terms are confirmed, `status: "unreviewed"`. Seed `reviewNote` from §3 for the 14 wrong and 2 questionable moves, but leave status `unreviewed` so Jordan's call is the record.

### 6.2 Review page (web only, not in the app; L1 = B)

- A standalone page, not a screen inside FollowSet. Two ways to build it:
  - **Recommended:** Claude builds it as a private Claude page (artifact). It loads `exercises.json` and the media from the live site, and saves each verdict in the page's own store, so verdicts follow Jordan across devices. Claude then writes them into the catalog in a PR.
  - **If Antigravity builds it:** `review.html` at the repo root, its own Vite entry, deployed with Pages at `/FollowSet/review.html`. Verdicts in localStorage key `followset-review-v1` (**never** `fitty-v2`), with an **Export review.json** button; a PR merges the export into the catalog.
- One card per media slug (54 today; several catalog entries share one demo): the demo playing large, the still next to it, name, cues, current status and note.
- Buttons: **Approve**, **Flag** (requires a short reason; quick chips: wrong exercise, wrong equipment, bad form, still ≠ demo, other), **Skip**.
- Filters: unreviewed / flagged / approved / no video. Progress: "23 of 54 reviewed".
- Phone width first.

### 6.3 Tests

- Unit: every catalog entry's `demo.status` is a valid value; every `still` and `src` exists on disk; the review gate in §6.4 holds.
- If built in the repo: `tests/browser/review.js` flags one move with a reason, approves one, exports, and checks the JSON; `fitty-v2` is untouched.

### 6.4 Review gate (mandatory, because demos are generated)

- The app never shows a demo whose status is `flagged` or `rejected`: `mediaFor()` returns the text card instead.
- A new or replaced demo merges only with `status: "approved"` and a `reviewedAt` date. A unit test fails the build if any demo with `source: "generated"` and `addedAt` on or after 2026-12-06 is not approved. (Add `addedAt?: string` to `DemoRecord`.)
- A generated demo also needs `moderation.passed === true` (§7.3).
- Approval comes from Jordan on the review page, never from the tool that generated the clip.

### 6.5 Done means

Jordan has reviewed all 54 moves on his phone, the verdicts are merged into the catalog in a PR, flagged demos fall back to the text card, and `BRAIN.md` §6 shows the counts. Rendering the page is not done.

## 7. Phase 2–4 notes (spec later)

- **Format:** MP4 (H.264) + WebM loops, ≤ 6 s, ≤ 720p, muted, `playsinline loop`, still = first frame. Bump the media cache in `public/sw.js` when paths change.
- **Generation pipeline (L3 = B):** approved reference (start frame or clip) + identity (house look or a creator's LoRA) → generate → review page → approved demo. Record model, seed, and reference used in `DemoRecord.maker`. Plain text-to-video only when no approved reference exists yet, and expect more rerolls.
- **Consent log** (kept even without a signed license, L4 = A): `docs/TALENT.md` (no personal contact details in the public repo): talent id, what they consented to, date, expiry, revocation steps. A revoked talent's demos are pulled from the catalog in the next release.
- **Creator recording in Studio** already exists per program item (`Item.videoRef`). Phase 4 extends it so a creator's approved demo can attach to the catalog move, not just one program.

### 7.1 Local generation on the Mac Studio (128 GB)

Asked by Jordan 2026-12-06. Short answer: **yes, it runs, but it's slow and lower quality than cloud models.** Use it for overnight batches of drafts, not for the first fix.

| | Local (Mac Studio) | Cloud (Veo, Kling, Grok, etc.) |
|---|---|---|
| Models | Wan 2.2 (5B and 14B), LTX-2.x, HunyuanVideo 1.5, via ComfyUI (PyTorch MPS) or MLX ports | Current frontier models |
| Speed | Minutes per second of video. Measured on an M5 MacBook Pro (48 GB), Wan 2.2 14B: 3 s clip at 832×480 in ~10 min; 5 s in ~25 min. An Ultra chip is faster, maybe 2×; unmeasured | Seconds to a couple of minutes per clip |
| Resolution | ~480p reliable; 720p tight | 720p–4K |
| Cost | Electricity | ~$0.05–$0.70 per second |
| LoRA | Wan and LTX have LoRA workflows; running one on a Mac works, training one is much easier on an NVIDIA GPU or a cloud trainer | Platform identity features, or a hosted LoRA |
| Fit | Free rerolls overnight: ~55 moves × 3 clips × 4 tries ≈ 660 clips × ~5–10 min ≈ 55–110 hours | Fast first pass |

Recommendation: fix the 14 wrong demos with a cloud model first (days, not weeks), and trial Wan 2.2 locally on 3 moves before committing to it. Nothing about the review gate changes.

### 7.2 Which tool (Jordan is open to any, 2026-12-06)

The best fit is **motion control** (motion transfer), not text-to-video. You give it a character image (the house model, or a frame from a creator's LoRA) and a reference video of the move, and it puts that character into exactly that motion. The motion comes from a real person doing the move correctly, so form errors mostly disappear. The output is still fully generated (L3 = B).

| Rank | Tool | Why |
|---|---|---|
| 1 | **Kling 2.6 Motion Control** (cloud; also through Higgsfield, which Jordan has connected, ComfyUI partner nodes, and several APIs) | Built for this: character image + motion video → clip. Hosted content filters. |
| 2 | **Wan 2.2 Animate** (open weights, runs locally on the Mac Studio) | Same idea, free per clip, no filters (see §7.3), slow (§7.1). |
| 3 | Text/image-to-video (Grok, Veo, Kling standard) | What made today's errors. Use only for a move with no reference yet. |

**Where the reference motion comes from:** any short phone clip of a person doing the move correctly, including Jordan, a trainer, or one of the 22 demos that already look right. Nobody's face in the reference needs to appear in the output. This cuts the 3–5 rerolls per clip the cost estimate assumed.

### 7.3 Content moderation (NSFW)

Jordan flagged that NSFW video might get generated, and on 2026-12-06 chose **intended, as a separate adult product** (L7 = B, decision #39). That splits the work in two:

**FollowSet itself stays SFW.** Everything below applies to FollowSet with no exceptions:

- **Policy:** no nudity, sexual content, or sexualized framing in any demo, reference, or creator media, ever. Fitness clothing is fine. That holds for every creator, LoRA or not.
- **Why it's a hard line for this app:** App Store rule 1.1.4 bars overtly sexual material (blocks the native iPhone app); Stripe's prohibited-business list covers adult content (blocks payments); and GitHub's and Supabase's terms restrict sexually explicit content (blocks hosting). Explicit content made from a real person's likeness without clear written consent can also be a crime in the US (TAKE IT DOWN Act, 2025) and many states. With LoRAs allowed and no license (L4 = A), this is the highest-risk combination in the project.
- **Moderation step, before the review page:** every generated clip runs through an automated nudity/sexual-content check (sampled frames through a classifier or a moderation API). Anything that trips it is rejected automatically and never shown on the review page, never stored with approved media. Jordan's review is the second check, not the first.
- **Tool settings:** hosted tools keep their content filters on. Local models (Wan) have no filter, so the automated check is mandatory for local output.
- **LoRA guardrail:** a creator's LoRA is used only for demo clips in their own programs, with prompts and settings fixed by the pipeline, not free text from the creator.
- **Record:** `DemoRecord.moderation?: { checkedAt: string; tool: string; passed: boolean }`. The review gate (§6.4) also requires `moderation.passed === true` for generated demos.

**The adult product (working name "Follow Set X") is separate, and out of scope for this repo.** Before any work on it starts, it needs:

- **Its own everything:** private repo, hosting, storage, domain, and payment processor that allow adult content. Nothing in FollowSet's public repo, GitHub Pages, Supabase project, Stripe account, or iPhone app. No shared accounts, so one can't get FollowSet's accounts banned.
- **Verified, signed, written consent for every real person's likeness**, specific to sexual content, revocable, with ID and age (18+) verification and records kept. This overrides decision #36 for adult content: a FollowSet creator's fitness LoRA is never reused for adult output without that separate consent. Explicit content from someone's likeness without it is illegal in the US (TAKE IT DOWN Act, 2025) and many states. Claude won't help build that pipeline without it.
- **Age verification for viewers**, which many US states and countries now require by law for adult sites.
- **Generation tools that permit it:** the hosted tools in §7.2 ban explicit output and can close accounts, so the adult product needs its own tools and accounts, separate from FollowSet's.
- **Legal review** before launch (consent records, age verification, payment processor rules, jurisdictions). US: 18 U.S.C. 2257 record-keeping (performer ID, age, and records custodian) for sexually explicit depictions of real people, and federal and state laws against non-consensual intimate imagery, including AI-made imagery.

**Two generation backends (Jordan, 2026-12-06): yes, but as two separate systems, not one backend with a switch.**

| | Standard (FollowSet) | Adult (separate product) |
|---|---|---|
| Code | This repo | Its own private repo; no shared packages that touch media |
| Generation accounts | Hosted tools with filters on (§7.2) | Its own tools and accounts |
| Storage and CDN | FollowSet storage | Separate provider and bucket; no cross-access keys |
| Identities (LoRAs) | Fitness consent (log, #36) | Verified adult, signed sexual-content consent, 2257 records; never reuses a FollowSet LoRA automatically |
| Output gate | Automated NSFW check rejects explicit → review | Consent and age check on every identity before generation → review |
| Viewers | Anyone | Age-verified adults only |
| Payments | Stripe | An adult-permitted processor |

**Company and accounts (Jordan, 2026-12-06):** a separate app under the same parent company, with separate accounts everywhere (developer, cloud, generation, payments, email, domains). Caveat: payment processors and banks underwrite the legal entity, so an adult app under the same company can still get FollowSet's merchant account, bank account, or Apple developer account reviewed or closed. Option to weigh with an accountant or lawyer: a separate LLC or subsidiary for the adult app, with its own bank account and EIN.

Hard rule: no code path, queue, bucket, key, or account is shared, so nothing adult can reach FollowSet even by mistake. A switch flag on one backend fails the moment someone flips it wrong.

**Recommendation: defer the adult product** until FollowSet's library ships (phase 2) and the cloud and payments are live. It's a second company's worth of compliance; starting it now splits attention from the app that's live today.


## 8. Decisions (answered by Jordan 2026-12-06)

| # | Question | Pick | Note |
|---|---|---|---|
| L1 | Where the review happens | **B: separate web page only** | Not in the app. §6.2 |
| L2 | Where reference clips and new demos are stored | **A: off-repo now, Supabase storage when the cloud is on** | Only approved MP4s go in `public/media` |
| L3 | How replacements and references are made | **B: generated end to end** | Claude recommended recorded references; the review gate (§6.4) is mandatory |
| L4 | Creator likeness (LoRA) | **A: allowed now** | Risk noted in §4; consent log kept |
| L5 | Marketplace scope | **A: fix the Followset Original first, creator demos later** | |
| L7 | NSFW: a risk to block, or intended content? | **B: intended, as a separate adult product** | FollowSet stays SFW; the adult product needs its own stack and verified consent (§7.3) |
| L6 | Where today's media came from | **Grok** (Jordan's recollection) | Record `maker: "Grok"`, `license: "owned (xAI terms)"` after confirming the terms |
