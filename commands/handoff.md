---
description: Verify gates, bump semantic version, record handoff state, and commit the active ticket
agent: build
subagent: false
---

1. Guard: STATE.md must have a Focus, else refuse. Note the active ticket's ID and type (BUG / FEAT / CHORE / SPIKE).
2. Run git status -s and git diff --stat (not git diff). Identify the base branch (master or main).
3. Gates: run the project's own checks — npx tsc --noEmit (or the typecheck script), npx wrangler types --check (if wrangler config exists), npm run lint (only if a lint script exists), npx vitest run --reporter=dot (or npm test), npm run knip (only if a knip script exists), npm run build (if present, to refresh SPA assets), and npx wrangler deploy --dry-run --outdir .wrangler/dry-run (never --outdir dist, which may hold the SPA build). Never fix anything here. Record pass/fail; if red, status becomes blocked with the exact error — skip the version bump until gates are green.
4. Version bump (only if all gates pass):
   - Check the base branch's package.json version (git show <base>:package.json). If this branch already bumped the version and the ticket's ### Handoff block already records that bump, do not bump again.
   - Otherwise apply a logical semantic-version bump for every shipped fix, chore, or feature:
     - Major (X.0.0): breaking or incompatible changes (API contract, incompatible schema migration, removed routes).
     - Minor (X.Y.0): backward-compatible features (FEAT-*).
     - Patch (X.Y.Z): bug fixes, chores, docs, or read-only spikes (BUG-*, CHORE-*, DOCS-*, SPIKE-*).
   - Edit package.json version directly (do not run npm version) and sync the version fields in package-lock.json if present.
   - Sync the **Version:** header in AGENTS.md, STATE.md, and BACKLOG.md, and record the new version on the ticket's BACKLOG.md Done entry.
5. Tick only the Done when boxes that are verified.
6. Replace the ticket's ### Handoff block (≤15 lines, fixed fields: Done, Verified, Open, Next). Include a Version line (old → new, bump type) when bumped.
7. File up to 3 newly discovered follow-ups as new BUG-/FEAT- tickets in BACKLOG.md.
8. Flip status: review / blocked / done (in both the ticket body and the BACKLOG.md Queue row).
9. Overwrite STATE.md (update **Version:** to match; clear Focus to — (no active ticket) and Status: idle if done; keep Focus if review or blocked).
10. Commit type(ID): summary on the ticket branch, staging package.json and lockfile if bumped. No push.
11. Print 4 lines + "start a fresh session and run /resume".
