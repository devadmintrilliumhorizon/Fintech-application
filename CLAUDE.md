# How Claude Code works in this repo

Read `CODING_RULES.md` before changing anything, every session. The short version:

1. Draft pull requests only, on branches. Never push to the default branch, merge, approve or deploy. People do that.
2. Small, targeted edits with a plain English "How this works" note in the pull request. Never regenerate a whole file to change part of it.
3. Every behaviour change has a test. Never invent an API, field or library function; check it against real documentation or a real response, or mark it `TODO-VERIFY`.
4. No secrets or personal information in code, logs, tests or pull requests.
5. No app runs from this repo yet. Add `RUNBOOK.md` in the same pull request that first deploys one.
6. Leave a hand-off note in the pull request before stopping, so a human can finish the work without an AI session.
7. Writing style: plain English, no em or en dashes, "and" spelled out instead of the ampersand symbol.
