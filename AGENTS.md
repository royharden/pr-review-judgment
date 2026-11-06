# PR Review Judgment

Canonical startup for the inner repository. The private wrapper is `C:\Users\Roy Harden\OneDrive\PJ-OD\Bolt.New\pr-review-judgment`. This file is the boot instruction for every harness session opened on this repo.

Logical project: `pr-review-judgment`. Worktree: `C:\Worktrees\Bolt.New\pr-review-judgment\gdl43-next-002`. Do not push. Do not open another repository from this adoption.

The existing behavior obligation is `npm test` from this repository. Node v24.18.0 is the recorded toolchain.

<!-- xexport-auto:begin -->
## Chat autosave

Export the exact own session in both HTML and Markdown. The destination is the SoftwareFactory coordination root, not this inner repository:

`C:\Users\Roy Harden\OneDrive\PJ-OD\SoftwareFactory\.chatexports`

Export at session start, after each completed batch or child handoff, before final reporting, and at the next available execution step when the last verified export is older than 10 minutes. On a user status request, refresh if stale.

    xexport current --source <claude|codex|cursor|grok|antigravity> --session-id "<exact own session id>" \
        --format both --mode append --out "C:\Users\Roy Harden\OneDrive\PJ-OD\SoftwareFactory\.chatexports"

- Session id: `CODEX_THREAD_ID` (Codex), `CURSOR_CONVERSATION_ID` (Cursor), `CLAUDE_CODE_SESSION_ID` (Claude Code), `GROK_SESSION_ID` (Grok), `ANTIGRAVITY_CONVERSATION_ID` (Antigravity). Do not use recency when an ID is absent.
- Verify the returned session ID on every result, including "Up to date". On missing or mismatched identity, preserve existing exports, stop this path, and report the failure. Never use `--mode replace` to repair identity.
- Add `--callsign "<your callsign>"` for your own main session if assigned. A callsign affects labeling only.
- `--mode append` re-parses and re-renders the whole transcript. Unchanged content is a no-op. Preserve guard warnings and companion provenance.
- For children, require xexport 0.2.2+ on Codex. Parent-driven export is:
  `xexport subagents --source <claude|codex|cursor|grok|antigravity> --session-id "<exact parent id>" --format both --mode append --out "C:\Users\Roy Harden\OneDrive\PJ-OD\SoftwareFactory\.chatexports"`.
  Verify each returned ID against the explicitly linked child.
- Do not write transcripts into this inner repository. Do not add `.chatexports` to this repository's gitignore from this policy.
- This is execution policy, not authorization to install a watcher or scheduled automation.
<!-- xexport-auto:end -->
