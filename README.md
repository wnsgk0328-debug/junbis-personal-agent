# JunBis — Personal Work Agent (Outlook + Claude Code)

A personal work agent designed to run inside a locked-down corporate
environment: no admin rights, no external app installs, and a hard rule
that the AI is never allowed to send mail on my behalf.

> This is the constraint-driven engineering story behind the system.
> For the deeper technical write-up (security hardening, self-improvement
> loop, evals harness, case studies) see
> [agentic-assistant-architecture](https://github.com/wnsgk0328-debug/agentic-assistant-architecture) —
> same underlying system, different lens.

## Problem

Work email, todos, and project status were scattered across Outlook,
local files, and notes — all needing manual review. On top of that:

- the work PC blocks external app installs (no Google Drive for Desktop,
  no standalone Claude Code app)
- only VS Code + the Claude Code extension are allowed as an exception
- an AI agent must never be allowed to send mail to anyone, under any
  circumstance

So this wasn't "install an agent and go" — it was a redesign problem
inside a fixed set of constraints.

## Approach

| Constraint | Response |
|---|---|
| External app installs blocked | Pure Python automation + the VS Code Claude Code extension only |
| No Google Drive | Sync axis moved to OneDrive (already company-approved) |
| No agent-sent mail | Read-only access only; replies stop at draft generation, never auto-sent |
| Classic (non-New) Outlook | Integrated via COM |

```
Outlook (read-only, COM)
       |
       v
[filter to mail actually addressed to me, skip newsletters]
       |
       v
[organize into per-project markdown files] --> OneDrive sync
       |
       v
[generate todo / status summary]
       |
       v
report summary via messenger
```

## Design philosophy

Long-term goal is an AI-human co-learning loop that turns tacit
engineering knowledge into durable team knowledge. Today it's a
single-person (me + AI) feedback loop; the structure is meant to scale to
a team once shared-drive policy allows it.

## A real bug, for the record

`setup.bat` kept failing on a fresh machine. Root cause: the file had
been saved with LF (Unix) line endings, and `cmd.exe` mis-parses `if (...)`
block syntax under LF. Windows batch scripts need CRLF — worth knowing
before you assume the logic is wrong when the line endings are.

## Tech stack

- Python (`win32com` for Outlook integration)
- Claude Code (VS Code extension) — judgment, summarization, decisions
- OneDrive — sync layer
- Batch scripts for setup automation

## Disclaimer

Personal workflow-automation side project. Contains no bypass of, or
violation against, my employer's email systems or data policies. No
company name or real email content is included.

## License

MIT — see [LICENSE](LICENSE).
