# claudemin - how Claude and Gemini work together for SmartUp World

> **SUPERSEDED (17 Dec 2026):** this repo's workflow is no longer the one to use. For ad hoc Gemini research/bulk-writing
> tasks on ANY project, use `claude-common/gemini-sync/TASKS.md` + `Get-AiContext` / `Save-AiAnswer`
> (`claude-common/scripts/helpers.ps1`, documented in `claude-common/CLAUDE.md` section 0D). For SmartBot's own
> large-scale Gemini source-review lane, use the repo `smartbot-gemini-work` instead. Do not start a new Gemini chat
> from this repo's step 1 below - the "Import code" method it describes does not work (Gemini shows the repo as
> unreadable compressed bytes, see the note at the bottom of STATUS.md) and nothing has used this board since
> 17 Nov 2026. Kept only for history. See claude-common GLOBAL_LEARNINGS.md entry G-CLAUDEMIN.

**For Mahmud, in 4 steps (HISTORICAL - do not use, see banner above):**
1. New Gemini chat -> add the repo (+ > Import code -> `smartupworldwebsolutions/claudemin`) -> paste:
   `Read GEMINI.md and follow it. Then do the open Gemini tasks in STATUS.md.`
2. Gemini's answer starts with a header that says `file: G-NNN-answer.md`.
3. Copy the whole answer and save it under that name in `\\wsl$\Ubuntu\home\mahmud\smartbot\bridge\inbox\` (File Explorer).
4. In Claude: `Gemini answer G-NNN is saved`. Claude checks it, files it here and updates the board.

Starting a new app with Gemini: just talk to Gemini; when the draft is ready, save it the same way and tell Claude.

Files: GEMINI.md (Gemini's rules) · CLAUDE.md (Claude's rules) · STATUS.md (the board) · PROJECTS.md · tasks/ · answers/
