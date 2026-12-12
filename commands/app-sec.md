---
description: Read-only security audit (secret leaks, vulnerable deps, auth/injection sinks) with bounded AI triage
agent: build
---

<!--
SETUP & MAINTENANCE NOTES (/app-sec)
- Usage: /app-sec [optional folder/file] [history]
- How it works:
  1. Guards: verifies git root, reads AGENTS.md if present, adds .security/ to .gitignore.
  2. Deterministic scans (0 LLM tokens): secret filenames/patterns, prod dependency
     audit (npm/pnpm/yarn/pip-audit), and a cross-app rg red-flag sweep.
  3. Bounded AI triage (1 agent): reads max 15 files (grep first, ±40 lines) to
     verify scanner hits and trace attacker input -> missing control -> impact.
  4. Report: writes .security/REPORT.md (gitignored) + chat summary; files all
     confirmed findings as SEC-* tickets in BACKLOG.md (when present) without
     asking. Never edits app code or commits.
- Estimated cost: ~$0.05–$0.25 per run (~30k–50k tokens, 2–4 min).
- Optional upgrade — stronger secret scanning:
    brew install gitleaks
  Step 1a auto-detects `gitleaks` on PATH and uses `gitleaks dir --redact=100`
  instead of the built-in regex fallback. No command edits needed.
- Reference: inspired by Cloudflare's security-audit-skill (diff/unit review rules),
  stripped of the multi-agent swarm to keep token spend low.
-->

Run a lightweight, read-only security audit of whichever app is in the current
working directory. Borrow Cloudflare's audit principles — trace attacker input to
sink, report only concrete missing controls, verify before reporting — without
the multi-agent swarm. Nothing is tied to a specific repo, framework, or layout.

`$ARGUMENTS` is an optional scope path or flag:
- Empty (default): full lightweight audit of the current app.
- A directory or file: restrict step 2–3 reads to that scope; step 1 scans still
  run repo-wide.
- `history`: also scan git history for committed secrets (otherwise working tree only).

## Hard rules

- **Read-only on app code.** Never edit application source, never run deploy or
  publish commands (`wrangler deploy`, `vercel deploy`, `npm publish`, etc.), and
  never commit anything.
- **Never read secret values.** Never read `.dev.vars`, `.env*`, private keys,
  credential files, or lockfiles into context. Check filenames with `git ls-files`,
  and scan for patterns with redaction. Never write a full secret value into
  chat, a report, or a ticket.
- **Never read** `node_modules/`, `vendor/`, `dist/`, `build/`, `.next/`,
  `.wrangler/`, generated type files, minified bundles, or any file over 400 lines.
- **Bounded reading:** grep first, then read ±40 lines around the hit. Do not read
  whole files to find one function. Read at most 15 files total across steps 2–3.
- **No checklist noise.** Do not report missing headers, lack of rate limiting, or
  generic best-practice gaps unless you can show a concrete attack path in this
  code. If a control in the code already blocks the attack, drop the finding.
- **Never claim a check ran that you did not run.** Record skipped checks and
  their reason in the report.
- Exit code 1 from `grep`, `rg`, or `git grep` means zero matches — that is a
  clean result, not a command failure.

## 0. Guards and setup

Run these and keep the output:

```
pwd
git rev-parse --show-toplevel
git branch --show-current
git status -s
ls -a
```

If the directory is not a git repo, say so and stop.
If `AGENTS.md` exists, read it first — it may define the stack, auth middleware,
and invariants for this app.

Identify the app root as the current working directory (`pwd`). Detect the stack
from files present (e.g. `wrangler.jsonc`/`.toml`, `package.json`,
`pyproject.toml`, `requirements.txt`, `go.mod`). If there is no recognizable app
config in `pwd`, or multiple sibling apps and no clear entrypoint, stop and ask
which directory to audit.

Ensure `.security/` is listed in `.gitignore` (create `.gitignore` or append
`.security/` if missing). Audit reports list unpatched defects and must stay out
of git. Mention any `.gitignore` change in the final report; do not commit it.

## 1. Deterministic scans

Run these checks and keep only compact summaries. If a tool or manifest is
missing, note it as skipped and move on.

### 1a. Tracked secret files and secret patterns

1. Check git-tracked filenames for sensitive artifacts (filenames only):

   ```
   git ls-files | grep -iE '(^|/)(\.dev\.vars(\..*)?|\.env(\..*)?|id_rsa|credentials\.json|secrets\.json|.*\.(pem|key|p12|pfx))$|backup.*\.sql$'
   ```

   Example/template files (`.env.example`, `.dev.vars.example`) are expected —
   do not flag them unless they hold real values.

2. Check for `gitleaks` (`command -v gitleaks`):
   - If installed, run it redacted against the working tree (plus git history via
     `gitleaks git` with `--log-opts="--all"` if `$ARGUMENTS` contains `history`):

     ```
     gitleaks dir --redact=100 --no-banner . || gitleaks detect --no-git --redact .
     # additionally, when history is requested:
     gitleaks git --redact=100 --no-banner --log-opts="--all" .
     ```

   - If NOT installed, run this pattern scan over git-tracked files (skipping
     lockfiles and markdown):

     ```
     git grep -nIE "(-----BEGIN (RSA |EC |OPENSSH )?PRIVATE KEY-----|AKIA[0-9A-Z]{16}|xox[baprs]-[0-9A-Za-z-]{10,}|sk_live_[0-9A-Za-z]{16,}|sg\.[0-9A-Za-z_-]{22}\.[0-9A-Za-z_-]{43}|(API_KEY|API_SECRET|AUTH_TOKEN|PASSWORD|SECRET)[\"']?\s*[:=]\s*[\"'][A-Za-z0-9_-]{16,}[\"'])" -- ':!package-lock.json' ':!pnpm-lock.yaml' ':!yarn.lock' ':!*.md'
     ```

   Record only file, line, and secret type (e.g. "hardcoded API key in
   `src/foo.ts:12`"). **Never copy the matched secret value.**

### 1b. Production dependency audit

Pick the check that matches the detected lockfile/manifest. Filter output so
lockfiles and full advisory JSON never enter context:

- **npm** (`package-lock.json` present):

  ```
  npm audit --omit=dev --json 2>/dev/null | node -e '
  let s="";process.stdin.on("data",c=>s+=c).on("end",()=>{
    try{
      const d=JSON.parse(s); const v=d.vulnerabilities||{};
      const rows=Object.values(v).filter(x=>["critical","high","moderate"].includes(x.severity))
        .map(x=>({pkg:x.name,severity:x.severity,direct:x.isDirect,fix:x.fixAvailable}));
      console.log(JSON.stringify({counts:d.metadata?.vulnerabilities??{},actionable:rows.slice(0,15)},null,2));
    }catch(e){console.log("npm audit unavailable or non-JSON output");}
  });'
  ```

- **pnpm / yarn:** `pnpm audit --prod` or `yarn audit` (summarize high/critical rows).
- **Python (`requirements.txt` / `pyproject.toml`):** run `pip-audit --format=json`
  or `osv-scanner` ONLY if already installed; otherwise mark dependency audit as
  skipped (do not install packages).

Report only production advisories the running app could reach; note build-time-only
advisories briefly. Never run `audit fix` — it mutates manifests and lockfiles.

### 1c. Cross-app red-flag sweep

Run this sweep from the repo root (uses `rg`, or `grep -rnE` if `rg` is missing).
It works regardless of directory layout. Cap output at 40 matches:

```
rg -n --glob '!.git' --glob '!node_modules' --glob '!vendor' --glob '!dist' \
  --glob '!build' --glob '!.next' --glob '!.wrangler' --glob '!coverage' \
  --glob '!test' --glob '!tests' --glob '!*.md' --glob '!*.lock' \
  --glob '!package-lock.json' --glob '!pnpm-lock.yaml' --glob '!*.min.js' \
  --glob '!*.map' --glob '!worker-configuration.d.ts' \
  -e '/admin\b' -e 'requireAuth|authenticate|isAdmin|requireAdmin|authMiddleware' \
  -e '(\.prepare\(|\.query\(|\.exec\(|execute\().*(\$\{|\+)' \
  -e 'dangerouslySetInnerHTML|innerHTML|outerHTML|eval\(|new Function\(|subprocess\.(run|Popen|call)' \
  -e 'Access-Control-Allow-Origin|cors\(|Set-Cookie|SameSite' . | head -n 40
```

This surfaces: (1) admin routes vs auth guards, (2) SQL calls with `${...}`
interpolation or `+` concatenation instead of bound parameters, (3) HTML/script
or shell execution sinks, and (4) CORS origin and cookie flags. If step 2 finds
request-controlled URLs, grep `fetch(|axios.|requests.(get|post)` separately to
check for SSRF.

## 2. Map the attack surface (bounded reads)

Read only:
- Deployment/app config if present (`wrangler.jsonc`/`.toml`, `package.json`
  `main`/`scripts`, `pyproject.toml`, or the framework's route config).
- The HTTP entrypoint/router — find it from `main`, a route table, or grep for
  route registrations (`app.get|router.|case "/|@app.(get|post)`).
- ±40 lines around each hit from step 1.
- **Discover this app's auth guard dynamically:** identify the actual middleware
  or helper the router uses to protect routes (from `AGENTS.md`, imports at the
  top of the router, or grep `export (async )?function .*[Aa]uth`). Then grep that
  specific symbol across route handlers to spot unguarded protected endpoints.

## 3. Verify and trace (single bounded pass)

Within the 15-file total budget, inspect the flagged hits plus the sensitive
flows: auth/session guard, privileged/admin handlers, user-owned database lookups
(IDOR/tenant isolation), webhooks/payment/email handlers, file/backup export
paths, and HTML injection points.

For each candidate:
1. Check whether an existing control already blocks the attack (router middleware,
   parameterized queries/ORM bindings, allowlisted table/column names, framework
   output escaping or sanitization). If so, drop it.
2. For survivors, trace: **attacker-controlled input → code path → missing control
   → concrete impact**.
3. Rank severity:
   - **P1 / Critical:** exploitable auth bypass, cross-user data read/write, SQLi
     or command injection reachable from a request, or a live secret committed
     to the repo.
   - **P2 / High:** stored/reflected XSS, SSRF to internal/metadata endpoints, or
     a reachable production dependency CVE.
   - **P3 / Medium:** real defect with a narrow or conditional exploit path. No
     speculative hardening notes.

If a fact can only be checked outside the repo (e.g. whether a committed secret
was rotated, or an edge access policy), list it under "Needs owner confirmation"
instead of guessing.

## 4. Write `.security/REPORT.md` and summarize

Write `.security/REPORT.md` (gitignored, never committed):

- **Header:** date, branch, short commit SHA, scope, and checks run vs skipped.
- **Findings (P1 → P3):** ID (`SEC-01`…), severity, title, `file:line`, attacker
  path, missing control, impact, minimal fix (short snippet), and status
  (`confirmed from source`, or `needs_validation` + the exact unresolved fact).
- **Needs owner confirmation:** at most 3 external questions.
- **Refuted scanner hits:** one line each on why existing code blocks it (max 5).

Print this summary in chat (no secret fragments or full exploit payloads):

```
## Security audit
- Scans: secrets (<gitleaks|pattern>), deps (<npm|pnpm|pip|skipped>), red-flag sweep · <n> files read
- Report: .security/REPORT.md (gitignored)
- Gate changes: <none, or ".gitignore updated">

| ID | Sev | Location | Finding | Fix |
| --- | --- | --- | --- | --- |

## Backlog tickets
- Filed <n> SEC-* tickets in BACKLOG.md (<IDs>), or "none — 0 confirmed findings" / "skipped — no BACKLOG.md"
```

If the repo has a `BACKLOG.md`, automatically file every confirmed finding
(P1 → P3) as a `SEC-*` ticket in it — do not ask first. Number sequentially
(`SEC-1`, `SEC-2`, …, continuing past any existing `SEC-*` IDs in the file), add
each to the backlog queue/table and as a ticket section following the repo's
existing ticket format (Status, Priority, Touches, Acceptance criteria including
the minimal fix), and never include secret values or full exploit payloads.
Never file refuted scanner hits or generic hardening notes as tickets. Do not
edit app code, bump versions, or commit; list the filed ticket IDs in the summary.
