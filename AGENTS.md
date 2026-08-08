Rules

- Don't upload any token or sensitive info to the repo.
- Validate each step or issue with the human before moving to the next one — work one task at a time, report what was done, and wait for explicit confirmation before continuing.
- Never run `git commit` without explicit human confirmation for that specific commit.
- Never run `git push` (or any command that publishes to the remote) without explicit human confirmation for that specific push.
- Confirmation applies per action, not in advance — approval to commit does not imply approval to push, and approval on one task does not carry over to the next.

## Issue workflow

- Work GitHub issues one at a time, in task-ID order (T-01, T-02, …) unless the human says otherwise, respecting each issue's "Depends on" field — don't start an issue whose dependency isn't done yet.
- Before starting an issue, state which one you're picking up and why (next in order, or the one the human named).
- Implement only that issue's scope. Don't fold in extra issues, refactors, or "while I'm here" changes.
- When the implementation is ready, report back against that issue's Acceptance Criteria — which ones pass, which don't, and how you verified it — before doing anything else.
- Stop and wait. Do not open, start, or touch the next issue until the human explicitly confirms this one is done and says to continue.
- Once the human confirms an issue is done, close it on GitHub (e.g. `gh issue close`) before starting the next one. Don't close an issue on your own judgment — only after that confirmation.
- If the human requests changes instead of confirming, treat that as staying on the same issue — revise and report again, don't advance.
- If an issue turns out blocked, ambiguous, or bigger than expected, say so and ask rather than improvising a scope change.