# Technical documentation

Reference documentation for the IELTS/PTE Mock Operations & Audit Tracker. The [main README](../README.md) tells the story and walks through building the app once; these pages are what you keep open while running, changing or debugging it.

| Document | Read it when you need to… |
|---|---|
| [Architecture](architecture.md) | understand the parts, where each rule runs, and how data syncs |
| [Data dictionary](data-dictionary.md) | know what a table or column holds, who writes it, and how it is computed |
| [Business rules](business-rules.md) | change a rule (expiry, mock limit, check-in, edit rights) without breaking another |
| [Automation](automation.md) | change, debug or add a bot |
| [Security model](security.md) | answer "who can see or change what", or review the app's risks |
| [Operations runbook](operations.md) | add staff, reset a PIN, renew a package, fix a wrong check-in |
| [Troubleshooting](troubleshooting.md) | something is refused, missing or logged wrong |

Sheet header templates for Step 1 of the build are in [`templates/`](../templates).

## Conventions

- `Table[Column]` means a column of a table; `[Column]` inside an expression means the current row.
- Expressions are AppSheet expressions, written exactly as you paste them into the editor.
- "Admin", "Lead" and "Invigilator" are the values of `Staff[Role]`, not AppSheet account roles.
- Times are Asia/Dhaka (GMT+6) unless stated.
