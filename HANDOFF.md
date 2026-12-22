# HANDOFF — ScoreBox (read this first)

The entry point for a Claude session or account with no context. Rule: `CLAUDE.md`, "Cut-off handoff rule".

This file does not repeat the live state, because a hand-written copy goes stale. The live state is
**`CHECKPOINT.md`**, rewritten by `bash tools/ckpt.sh` at every step (the request, what was found, what is left).

## Where things stand (2026-12-20)
- **Done:** checkpoint 55 (each team keeps its own score and odds) is on `main` (commit `d2a8e57`) and released as v3.0.48 (2026-11-27).
- **Speed profile (Tj asked 2026-12-22 for all his apps):** measured, no difference (the app's own compiled code is 14 KB; the
  pages run in the WebView), so nothing was built.
- **In progress / next:** see `CHECKPOINT.md` "Remaining".

## How to resume
1. `git fetch origin main && git merge origin/main` on your session branch; `git log --oneline HEAD..origin/main` must print nothing.
2. Tests before landing: `bash tools/test_syntax.sh && bash tools/e2e/run.sh`.
3. Push your session branch after every finished step; land on `main` only when validated, because every push to
   `main` builds and publishes a release (see `CLAUDE.md`).
