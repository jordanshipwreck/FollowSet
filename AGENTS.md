# Agent instructions (any tool)

**Read [`BRAIN.md`](BRAIN.md) before doing any work.** It is FollowSet's single source of truth: rules, current state, architecture, workflow, decisions, and change log.

**Update `BRAIN.md` in the same commit or PR as any significant change** (its §9 says what counts and what to update).

Three rules that can't wait until you've read it:

1. Never push or commit to `main`. A push to `main` deploys the live app. Use a branch and a pull request.
2. Never change the localStorage key `fitty-v2` or break its data shape.
3. Never commit secrets.

Don't add project facts to this file. They go in `BRAIN.md`, so every tool reads the same thing.
