---
description: Resume or start a ticket from STATE.md and BACKLOG.md
agent: build
subagent: false
---

1. Read STATE.md. Nothing else yet.
2. Consistency check: grep the Queue row in BACKLOG.md for the Focus ID. If STATE says doing but the queue disagrees, or another ticket is doing, stop and ask.
3. $ARGUMENTS wins over Focus. Otherwise use Focus, else the top todo by priority.
4. Read only that ticket's section.
5. git status -s. Tree must be clean. If dirty, list the modified files and ask the user whether to commit or stash them before branching — never discard changes. Otherwise checkout/create t/<ID>-<slug>.
6. Print: 3 bullets of state (including the **Version:** from STATE.md) + the exact files you need to read + ask for go-ahead.
7. On go-ahead: flip the ticket to doing, update STATE.md Focus, then read only Touches:.
