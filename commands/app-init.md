---
description: Bootstrap AGENTS.md, STATE.md and BACKLOG.md for a Cloudflare Worker app
agent: build
---

Initialise project memory for the Worker in the current directory.

`$ARGUMENTS` is an optional one-sentence purpose override. If it is empty, derive
the purpose from the code. Do not treat it as a path — the working directory is
always the target.

## Guard — stop before touching anything

If `AGENTS.md`, `STATE.md`, or `BACKLOG.md` already exists, stop immediately.
Report which file exists and say you will not overwrite it. Do not merge, do not
"improve" it. The user will delete it if they want a rebuild.

If there is more than one `wrangler.jsonc`/`.toml` in the tree, stop and ask which
Worker this is for.

## 1. Root and branch check

Run these and keep the output:

```
pwd
git rev-parse --show-toplevel
git branch --show-current
git status -s
git log --oneline -5
ls -a
```

Report in one line: repo root, branch, clean or dirty, and whether this is a fresh
scaffold or an app with history. If the directory is not a git repo, say so and
stop — this workflow depends on commit-per-handoff.

Check `package.json` for a valid SemVer `version` (`X.Y.Z`). If it is missing, set
it to `1.0.0` before writing any files. If it is malformed (e.g. `2.1`), normalize
it to strict SemVer (`2.1.0`) and note the normalization in the report. This
version is the single source of truth stamped into `AGENTS.md`, `STATE.md`, and
`BACKLOG.md`.

## 2. Read the app, not the repo

Read at most these, and stop as soon as you can answer step 3:

- `wrangler.jsonc` (or `.toml`) — name, main, compatibility_date,
  compatibility_flags, bindings, env blocks, routes
- `package.json` — name, description, scripts, runtime dependencies
- `README.md` — first 40 lines, for purpose only
- the entry module named by `main` — routes and exported handlers
- `ls -R src test` — names only, depth 2
- `.dev.vars.example` — secret **names** only

Never read: `node_modules/`, `dist/`, `.wrangler/`, `worker-configuration.d.ts`,
`.dev.vars`, lockfiles, or any single file over 400 lines.

Do not run `grep -r` across the repo. If you need one symbol, grep for that symbol.

## 3. Derive these facts

| Field                       | Source                                                                          |
| --------------------------- | ------------------------------------------------------------------------------- |
| Purpose                     | README, package description, or the route table — one sentence                  |
| Worker name, account, envs  | wrangler config                                                                 |
| Bindings + what each is for | wrangler config + one grep of the binding name in `src/`                        |
| Framework                   | `package.json` deps — Hono, itty-router, or raw fetch                           |
| Scripts                     | `package.json` scripts, verbatim                                                |
| Layout                      | the real `src/` and `test/` tree, not a template                                |
| Invariants                  | auth middleware, shared repo/query module, error envelope, response conventions |
| Secrets                     | `.dev.vars.example` keys                                                        |

If you cannot state the purpose in one sentence from the code, ask. Do not invent one.
If a binding exists in config but is never referenced in `src/`, list it as unused in
the report rather than inventing a purpose for it.

## 4. Write AGENTS.md

Fill this, then delete every line you could not justify from the code. An empty
Invariants section is better than a guessed one. Leave no `<...>` placeholders.

````markdown
# <worker-name>

<one-sentence purpose>

**Version:** <x.y.z>

## Stack

- Cloudflare Worker · <TypeScript/JS> · <framework or "raw fetch"> · `wrangler.jsonc`
- Tests: <vitest-plugin, or "not configured">
- Deployed: `<worker-name>`<, envs and account if known>

## Bindings

- `<BINDING>` (<type>) — <what the code actually uses it for>
- <or: "None — stateless request/response Worker.">

Secrets live in `.dev.vars` (names only): <keys, or "none">

## Commands

<the package.json scripts, compacted to one line>

## Layout

```
<the real tree, annotated, max 8 lines>
```

## Invariants

- <only what an agent would otherwise get wrong here>

## Rules

1. **Start with `/resume`. End with `/handoff`.** One ticket per session. Work state lives in `BACKLOG.md` and `STATE.md`.
2. Read `STATE.md` first, then only the files named in the active ticket's `Touches:`. Do not scan the repo to "get oriented".
3. **Never read** `dist/`, `node_modules/`, `.wrangler/`, or `worker-configuration.d.ts`. Grep them if you must; never read them.
4. Locate with `grep`, then read ±40 lines around the hit. Do not read whole files to find one function.
5. `worker-configuration.d.ts` is generated. Run `npx wrangler types` after changing `wrangler.jsonc`. Never hand-edit it.
6. Do not add `nodejs_compat` unless a dependency needs Node built-ins.
7. Cap command output: `vitest run --reporter=dot`, `git diff --stat` before `git diff`.
8. Never claim a gate passed that you did not run. Never write secret values into a ticket, `STATE.md`, or a commit message.
9. **Version every ship.** `/handoff` bumps `package.json` (patch: fixes/chores/docs; minor: features; major: breaking changes) and syncs the **Version:** header in `AGENTS.md`, `STATE.md`, and `BACKLOG.md` on every green handoff.

## Definition of done

- **bug** — a regression test that fails before the fix and passes after
- **feat** — a route test plus at least one error-path test
- **chore** — no behaviour change; gates green
- **spike** — the decision is written into the ticket; no code merged

## Not here

The verification ladder, runtime limits, and Workers gotchas live in the
`cloudflare-workers` skill. Do not duplicate them here.
````

Hard cap: 100 lines. If you exceed it, cut Invariants first, then Layout detail.

## 5. Write STATE.md

```
# State

**Version:** <x.y.z>
**Focus:** — (no active ticket)
**Status:** idle
**Branch:** <current branch>
**Last done:** — (bootstrap)
**Next action:** run `/resume` to start a ticket, or file one in `BACKLOG.md`.
**Uncommitted:** none
**Blocker:** —
**Note:** memory files generated by /app-init on <date> from commit <short sha>.
```

One short block. Do not add a history section.

## 6. Write BACKLOG.md

```
# Backlog

**Version:** <x.y.z>

## Queue

| ID | St | Pri | Title |
|----|----|-----|-------|
| — | — | — | empty — no tickets filed yet |

## Done

- [x] CHORE-1 · Project memory files (/app-init, v<x.y.z>) · <date>
```

Then seed tickets **only** from concrete signals, in this order, max 8 total:

1. A failing gate from step 7 → `BUG-nn`, with the exact error in `Symptom:`.
2. A `TODO` or `FIXME` in `src/` → one ticket per distinct one, `Touches:` set to
   the file. Quote the comment in `Notes:`.
3. A binding configured but unused → `CHORE-nn` to remove or wire it up.
4. No test files at all → `CHORE-nn` to add the harness.

Do not invent features, do not file "add tests" for routes that already have them,
and do not file anything you cannot point at a line of code or command output for.
If nothing qualifies, leave the queue empty. An empty backlog on day one is a
correct outcome, not a failure.

Every ticket body uses the same shape:

```
## <ID> · <title>

**Status:** todo · **Pri:** P1|P2|P3
**Touches:** <files>
**Symptom:** <or Want: for feat/chore>
**Repro:** <or Done when: checklist>
**Notes:** <the thing that is not obvious>
```

## 7. Housekeeping and baseline

1. Confirm `.gitignore` covers `.dev.vars`, `.wrangler/`, `dist/`, and
   `worker-startup.cpuprofile`. Add any that are missing.
2. Run the fast gates, capturing pass/fail and nothing else:
   `npx tsc --noEmit`, `npx wrangler types --check`, `npx vitest run --reporter=dot`,
   `npm run build` (if defined, so static assets are fresh), and
   `npx wrangler deploy --dry-run --outdir .wrangler/dry-run` (never `--outdir dist`,
   which may overwrite the SPA build)
3. Do not fix anything you find. Record it, ticket it if it is real, move on.
4. `git add AGENTS.md STATE.md BACKLOG.md .gitignore package.json` (plus the
   lockfile if you normalized the version) and commit:
   `chore: add project memory files`

## 8. Report

```
## Initialised
- AGENTS.md — <n> lines
- STATE.md — idle, no focus
- BACKLOG.md — <n> open tickets
- Commit: <short sha>

## This app
<one sentence>

## Baseline
| Gate | Result | Evidence |
| --- | --- | --- |
| ... | ... | ... |

## Seeded tickets
| ID | Type | Title | Signal |
| --- | --- | --- | --- |

## Needs your answer
- <only real ambiguities, max 3>
```

## Hard rules

- Never leave a placeholder in any file you write.
- Never invent a purpose, a binding's role, or an invariant.
- Never file a ticket without a concrete signal.
- Never read the generated types file, lockfiles, or build output.
- Never run `wrangler deploy`, `wrangler versions deploy`, or `wrangler delete`.
- If a gate fails, that is a finding, not a task. Ticket it and stop.
