# Token-Efficient OpenCode Commands

A set of four custom [OpenCode](https://opencode.ai/) commands for running AI coding sessions with durable project memory, strict context budgets, and low token spend.

Instead of letting the agent re-scan your codebase at the start of every chat — or carrying a massive, expensive conversation history across days of work — these commands keep project state in three small files (`AGENTS.md`, `STATE.md`, and `BACKLOG.md`) and load only what is needed for the active ticket.

## Commands at a glance

| Command | File | Purpose |
| --- | --- | --- |
| `/app-init` | `commands/app-init.md` | Bootstrap `AGENTS.md`, `STATE.md`, and `BACKLOG.md` from your existing code and run a baseline check. |
| `/resume` | `commands/resume.md` | Start or resume a single ticket using only `STATE.md` and that ticket's section of `BACKLOG.md`. |
| `/handoff` | `commands/handoff.md` | Run verification gates, bump the semantic version, record a compact handoff, and commit the ticket. |
| `/app-sec` | `commands/app-sec.md` | Run a read-only security audit using zero-token CLI scans plus a tightly bounded AI triage pass. |

**Typical workflow:** run `/app-init` once per repository, then repeat `/resume` → do the work → `/handoff` at the end of each session, starting a fresh chat between tickets. Run `/app-sec` whenever you want a security check.

---

## What each command does

### `/app-init` — Bootstrap project memory

Initialises `AGENTS.md`, `STATE.md`, and `BACKLOG.md` for the repository in your current working directory. It is tailored specifically to **Cloudflare Worker** projects (`wrangler.jsonc` or `wrangler.toml`).

```text
/app-init
/app-init A webhook relay for Stripe events   # optional one-sentence purpose override
```

- **Safety guard:** stops immediately if any of the three memory files already exists — it never overwrites or merges them.
- **Targeted discovery:** reads only the Wrangler config, `package.json`, the first 40 lines of `README.md`, the entry module, a depth-2 directory listing, and `.dev.vars.example` key names.
- **`AGENTS.md` (hard cap: 100 lines):** records the stack, bindings, scripts, real directory layout, code invariants, and strict rules for future agents.
- **`STATE.md` & `BACKLOG.md`:** records the current branch and version (from `package.json`), sets the project to idle, and seeds up to 8 tickets **only** from concrete signals (failing baseline gates, `TODO`/`FIXME` comments, unused bindings, or a missing test harness).
- **Baseline:** runs typecheck, `wrangler types --check`, Vitest, build, and a `wrangler deploy --dry-run`, then commits the memory files. It reports failures as tickets rather than fixing them on the spot.

### `/resume` — Load just enough to start a ticket

Starts a new ticket or resumes the active one without scanning the repo.

```text
/resume            # resumes STATE.md's Focus ticket, or the highest-priority todo
/resume FEAT-12    # explicitly starts/resumes a specific ticket ID
```

- Reads `STATE.md` first, checks that `BACKLOG.md` agrees with the active Focus, and stops to ask if they conflict.
- Checks `git status -s` and asks before stashing or committing a dirty working tree, then creates or checks out a `t/<ID>-<slug>` branch.
- Prints a 3-bullet summary (including the current `**Version:**`), the exact files it intends to read, and **waits for your go-ahead** before reading the ticket's `Touches:` files.

### `/handoff` — Verify, version, and close out cleanly

Finishes the active ticket, verifies the project's quality gates, and leaves a compact state for the next session.

- **Gates:** runs the checks defined by the repo (`tsc --noEmit`, `wrangler types --check` if Wrangler is present, `lint`, `vitest` / `npm test`, `knip`, `build`, and `wrangler deploy --dry-run`). If any gate is red, it records `blocked` with the exact error and skips the version bump.
- **Semantic versioning:** checks the base branch's `package.json` and applies a major, minor, or patch bump (skipping duplicate bumps on the same branch). It edits `package.json` directly rather than running `npm version` and syncs the `**Version:**` header across `AGENTS.md`, `STATE.md`, and `BACKLOG.md`.
- **Compact handoff:** ticks verified `Done when` boxes, writes a ≤15-line `### Handoff` block (`Done`, `Verified`, `Open`, `Next`), files up to 3 newly discovered follow-up tickets, updates `STATE.md`, and commits locally (no push).
- Ends by prompting you to **start a fresh session and run `/resume`**, keeping per-session context small.

### `/app-sec` — Bounded, read-only security audit

Audits the current app without modifying source code or committing anything, and without spinning up an expensive multi-agent swarm.

```text
/app-sec           # lightweight audit of the current app
/app-sec src/auth  # restrict code reads to a path (CLI scans still cover the repo)
/app-sec history   # also scan git history for committed secrets
```

- **Step 1 — Deterministic scans (0 LLM tokens):** checks git-tracked secret filenames, scans for secret patterns using `gitleaks` (if installed) or a redacted regex fallback, runs a filtered production dependency audit (`npm`, `pnpm`, `yarn`, or `pip-audit`), and runs a capped 40-line cross-app red-flag sweep (`rg`) for auth gaps, SQL interpolation, XSS/command sinks, and CORS/cookie flags.
- **Step 2 — Bounded AI verification:** a single agent reads at most **15 files total** (grep first, then ±40 lines around each hit), dynamically identifies your auth middleware, and traces `attacker input → code path → missing control → impact`.
- **Output:** writes `.security/REPORT.md` (automatically added to `.gitignore` and never committed) and prints a compact chat summary. Confirmed P1–P3 findings are automatically filed as `SEC-*` tickets in `BACKLOG.md` if one exists.

---

## How these commands save tokens

1. **File-based memory replaces chat history**
   `AGENTS.md`, `STATE.md`, and `BACKLOG.md` hold the durable facts about your app. Because `/handoff` leaves a clean, compact `STATE.md`, you can close a long session and open a fresh one for the next ticket without paying to re-send the entire conversation history.
2. **Strict read budgets and deny-lists**
   None of the commands read `node_modules/`, `dist/`, build output, lockfiles, or generated type files, and none read files over 400 lines to "get oriented." `/app-init` caps `AGENTS.md` at 100 lines so the context loaded in future sessions stays tiny.
3. **Just-in-time context loading**
   `/resume` reads one state file and one ticket section before touching any source files. Source reads happen only after you approve the plan, and only for the files named in `Touches:`.
4. **Deterministic checks before LLM reasoning**
   `/app-sec` lets CLI tools (`gitleaks`, `npm audit`, `rg`) do the broad searching for free. The LLM only verifies the flagged hits inside a hard 15-file budget, instead of reading the codebase or running a multi-agent audit swarm (~30k–50k tokens per audit).
5. **Compact tool output**
   The workflow uses `git diff --stat` before any full diff, dot-reporter test output (`vitest run --reporter=dot`), capped search results, and short structured reports so verbose logs don't flood the context window.

---

## Installation

Copy the files from `commands/` into either your global OpenCode commands folder or a single project's `.opencode/commands/` folder. Only `.md` files are discovered, and OpenCode reloads command changes automatically on save.

**Global (available in every project):**

```sh
mkdir -p ~/.config/opencode/commands
cp commands/*.md ~/.config/opencode/commands/
```

**Single project (from the root of your repo):**

```sh
mkdir -p .opencode/commands
cp /path/to/this/repo/commands/*.md .opencode/commands/
```

## Requirements & notes

- **Git:** all four commands expect to run inside a git repository; the workflow relies on a clean tree and commit-per-handoff.
- **Stack assumptions:** `/app-init` is built for Cloudflare Workers, and `/handoff`'s version sync expects a `package.json` with a SemVer version. `/app-sec` is stack-agnostic (JavaScript/TypeScript, Python, Go, etc.).
- **Optional tools:**
  - [`gitleaks`](https://github.com/gitleaks/gitleaks) (`brew install gitleaks`) — automatically used by `/app-sec` for redacted secret scanning; falls back to built-in regex if absent.
  - [`ripgrep`](https://github.com/BurntSushi/ripgrep) (`rg`) — used for the red-flag sweep; falls back to `grep -rnE`.
- **Optional skill:** `/app-init` mentions a `cloudflare-workers` skill for platform limits and runtime gotchas, but the command runs fine without it.
- **Safety:** `/handoff` commits locally but never pushes. `/app-sec` never edits application code, reads secret values, or commits its report.

/app-sec
- **Based On** this skill released by Cloudflare - https://github.com/cloudflare/security-audit-skill?cf_target_id=8DADAA1A4B463B6B2CE2BAE4F66045CB - and adopted but cut down so that it is suitable for home/low cost projects, where the cost can be kept to a minimum.
