# Spec: apply the 10 redesign decisions

Status: **ready to build in order below**. Jordan answered open calls 1–3 on 2026-12-06 (see "Open calls").
Source: Jordan's picks on the decisions page (https://claude.ai/artifact/AyLgaBoUrbCL3evxSQGuYb), saved 2026-12-06.
Recorded as decisions #23–#32 in `BRAIN.md` §8 and `docs/DECISIONS.md`.

> **For Antigravity / any coding tool:** read `BRAIN.md` first. Work one package per branch and PR.
> Never commit to `main` (R1). Never change the `fitty-v2` key or break its shape (R2). Run `npm test`
> and `npm run build`; check screens at phone width. Update `BRAIN.md` §6 and §10 in the same PR (R3).
> Don't merge; Jordan merges.

## The picks

| # | Decision | Pick | Jordan's note | Work needed |
|---|---|---|---|---|
| 1 | Ship the marketplace build | A: merge, test live | — | **None.** PR #7 merged 2026-12-04. Jordan tests on the live app. |
| 2 | Tab bar | A: keep five tabs | "History should live in Progress" | **None.** Already built that way. |
| 3 | Who can publish | B: invite-only creators | — | WP3 + WP4 |
| 4 | Platform cut | C: 30% base, tiered by creator revenue | "X revenue 30%, XX 20%, XXX 10%. More rev they bring, less I make. Build it in the admin center." | WP4 + WP5 |
| 5 | Studio prices | A: keep four tiers | "Allow custom too" (read as: a custom price option next to the tiers) | WP2 |
| 6 | Coach model | B: Sonnet 5.5 | "Would another model, not Claude, be best?" | WP1 |
| 7 | Coach cap | B: 60/day | — | **None.** Already the default (`COACH_DAILY_LIMIT`). |
| 8 | AI-built programs | A: land as a Studio draft | — | **None.** Already how `suggest_program` works. |
| 9 | Outside AI sign-in | **B: build OAuth now** (overrode the recommendation) | — | WP6 |
| 10 | Turn on the cloud | **B: walk me through it live** | — | Live session, not code. Prerequisite for testing WP3–WP6. |

## Build order

1. **WP1** and **WP2**: local, testable today without the cloud.
2. **Cloud walkthrough (#10)** with Jordan, following `docs/CLOUD.md` → One-time setup and the smoke test.
3. **WP3 + WP4** (one PR): creator invites and the admin center.
4. **WP5**: fee tiers (inside the admin center).
5. **WP6**: OAuth for the connector.

---

## WP1: Coach defaults to Sonnet 5.5

- `supabase/functions/coach/index.ts`: default `MODEL` becomes `"claude-sonnet-5-5"`. `COACH_MODEL` still overrides it.
- `docs/CLOUD.md` → Costs to expect: rewrite for Sonnet 5.5 (about half the Opus cost per question; check current pricing at https://www.anthropic.com/pricing before writing numbers).
- `docs/SOP.md` and `BRAIN.md` §4 if they name the model.

**Done when:** `npm test` and `npm run build` pass; no other file mentions Opus as the default.

## WP2: Custom price in Studio

- `src/screens/Studio.tsx`: keep the `PRICES` segment (Free, $4.99, $9.99, $19.99) and add a fifth **Custom** button. Tapping it shows a dollar input under the segment.
- Rules: $0.99 to $99.99, two decimals max, monthly. Invalid input shows an inline message and isn't saved. A saved price that isn't one of the tiers shows Custom as selected with the value filled in.
- `Program.price` stays a number in USD. No data-shape change. `priceLabel` already handles any value.
- Cloud: `price_cents` check already allows up to $1,000. No migration.
- Discover's free/paid filters keep working unchanged.

**Done when:** unit test for the validation; browser check at phone width that a custom price saves, shows in Studio, and shows on the Discover card and program sheet.

## WP3: Invite-only publishing (cloud)

Anyone can still sign in, browse, follow, and subscribe. Only invited creators can **publish** to the cloud.

- New migration `supabase/migrations/<date>_creators_admin.sql`:
  - `app_admins (user_id uuid primary key references auth.users)`: seeded by hand in SQL with Jordan's user id after the walkthrough (document the insert in `docs/CLOUD.md`; seed a `creators` row for Jordan too). No client writes.
  - `creator_invites (email text primary key, invited_by uuid, created_at, accepted_at)`.
  - `creators (user_id uuid primary key references auth.users, invited_email text, created_at)`.
  - Function `claim_creator_invite()` (security definer): if the signed-in user's email has an open invite, insert a `creators` row and set `accepted_at`. Called by the app after sign-in.
  - Function `is_creator(uid)` and `is_admin(uid)`.
  - Replace the programs insert/update policies so a row with `published = true` also needs `is_creator(auth.uid())`. Drafts (`published = false`) stay allowed for anyone, so Studio still works.
  - RLS: admins read/write `creator_invites` and read `creators`; users read only their own `creators` row.
- App (`src/lib/cloudAuth.ts`, `src/screens/Studio.tsx`):
  - After sign-in, call `claim_creator_invite`, then read whether the user is a creator.
  - Cloud on, signed in, not a creator: the Publish button reads "Creator access is invite-only" and is disabled. Local-only mode is unchanged.
- Extend the RLS probe (`tests/browser/README.md` → RLS probe): non-creator publish is refused, creator publish works, invite tables are closed to non-admins.

## WP4: Admin center (cloud, admins only)

- New screen `src/screens/Admin.tsx`, reached from **You → Admin**. The entry shows only when `is_admin` is true.
- **Creators** section: invite by email, list open invites (with revoke) and current creators (with remove).
- **Fee tiers** section: see WP5.
- Follow `docs/DESIGN.md` (glass cards, lime accent, Outfit). Check at phone and desktop width.

## WP5: Tiered platform fee

Jordan's rule: the more revenue a creator brings, the smaller Followset's cut. Base is 30%. The tiers are edited in the admin center, not hard-coded.

- Migration: `fee_tiers (min_revenue_cents integer primary key, fee_bps integer check (fee_bps between 0 and 10000))`. Seed placeholders, all editable: `$0 → 30%`, `$1,000 → 20%`, `$10,000 → 10%` (monthly gross). Admin-only RLS.
- Function `creator_fee_bps(creator uuid)`: picks the tier from the creator's gross subscription revenue in the **last calendar month** (open call 1A), and applies that **one rate to all of the creator's revenue** (open call 2A, no brackets). The tier is recalculated on the 1st of each month; a new creator starts at the base tier.
- Admin center: edit, add, and remove tiers; show each creator's current tier and cut.
- Studio (creator view): "Followset's cut: 30%. Earn $1,000/mo to drop to 20%."
- Stripe is still MOCKED, so revenue comes from test-mode `subscriptions`. Label it MOCKED in the UI and in `BRAIN.md` §6. When Stripe Connect lands, `checkout` reads `creator_fee_bps` for the application fee.
- `BRAIN.md` "Needs from Jordan": the platform fee is no longer pending, but the real thresholds still are.

## WP6: OAuth for outside AIs (Claude, ChatGPT, Grok)

Replaces the private key link with a proper "Sign in to Followset" screen. Pick B overrode the recommendation, so it is built now. It can only be tested once the cloud is on.

- Use **Supabase Auth's OAuth 2.1 server** (built-in support for MCP authentication, dynamic client registration, PKCE): https://supabase.com/docs/guides/auth/oauth-server/mcp-authentication. Don't hand-roll an authorization server.
- Enable it in the Supabase dashboard during or after the walkthrough. Add the consent page the server redirects to: a new route in the app (`#/oauth/consent`) that shows the requesting app's name and what it can do (read your training data, suggest programs as Studio drafts) with Allow and Deny.
- `supabase/functions/mcp/index.ts`: accept an OAuth access token (verify the Supabase JWT and use its `sub` as the user). Serve the protected-resource metadata the MCP spec requires so clients find the auth server.
- Scopes stay the same as today's key: read own data plus `suggest_program`. Still nothing writes to the user's plan.
- Coach tab → "Use your own AI": show the plain MCP URL plus "Your AI will ask you to sign in".
- **Remove the private key link in the same PR that ships OAuth** (open call 3B): drop the key-link UI, the `mcp-key` function, and key auth in `mcp`; add a migration that revokes every row in `mcp_keys` (keep the table until a later cleanup). Existing key links stop working on deploy, so anyone using one reconnects through sign-in.
- Test with the official MCP TypeScript client and with at least one of Claude, ChatGPT, or Grok against the live project. Update `docs/CLOUD.md` status honestly.

---

## Open calls

Answered by Jordan 2026-12-06:

1. **Fee tier window:** A. Last calendar month's revenue.
2. **How the tier applies:** A. One rate on all of the creator's revenue.
3. **Key link once OAuth ships:** B. Remove it as soon as OAuth ships.

Still open (neither blocks the build):

4. **Real fee thresholds**: placeholders are $1,000 and $10,000 per month. Jordan can change them in the admin center at any time.
5. **Custom price range**: default $0.99–$99.99 unless Jordan says otherwise.

## Answer to the model question (#6)

Stay on Claude Sonnet 5.5 for now. The coach function, its prompt, and its fallback are written for Anthropic's API. Another vendor means rewriting that function and keeping a second API key and bill, with no clear gain for training, food, and lab questions. Revisit after a week of real usage and cost in the Anthropic Console. Switching between Claude models is one setting (`COACH_MODEL`).
