# Pathfinder session transcripts

Czech-language Pathfinder sessions recorded with Craig (Discord bot), transcribed locally with faster-whisper (large-v3, RTX 4090).

## Layout
- `sessions/<YYYY-MM-DD_name>/` - one folder per session. The user drops the Craig zip (or extracted per-user tracks) here.
  - `transcripts/<discord_user>.json|.txt` - one transcript per person
  - `transcript.md` / `transcript.json` - merged, time-ordered transcript
  - `summary.md` - AI summary (written by Claude)
- `campaign/speakers.json` - Discord username -> display name ("Player (Character)")
  - `sessions/<session>/speakers.json` (optional) overrides it for one session, e.g. when players shared a mic
- `campaign/glossary.txt` - names/terms passed to Whisper as spelling hints
- `campaign/notes.md` - running campaign memory across sessions
- `campaign/players/<name>.md` - one profile per player (who they are, how they talk and behave); update when a session changes the picture
- `prompts/summary.md` - summary structure
- `pathfinder-campaigns/` - a clone of the GM bot's Pathfinder repo (`Mejval5/pathfinder-campaigns`, the `pathfinder` plugin), on `main`, gitignored here. Since 2026-11-26 all Pathfinder and Foundry material lives there, split out of `ai-plugins`. It shows what the bot already has; read its `CLAUDE.md` before writing. Refresh with `git -C pathfinder-campaigns pull --ff-only`. Changes go through a separate worktree and a PR (step 5), never through this clone.
- `ai-plugins/` - a git worktree of `D:\Projects\ai-plugins` (`Mejval5/ai-plugins`), detached at `origin/main`, gitignored here. No longer holds Pathfinder content; kept only for the marketplace that lists the `pathfinder` plugin.

## Commands
- Transcribe all new sessions: `.venv\Scripts\python.exe transcribe.py`
- One session: `.venv\Scripts\python.exe transcribe.py <session-folder>`
- After editing speakers.json: `.venv\Scripts\python.exe transcribe.py --merge-only <session-folder>`

## Summarizing a session
1. Read `campaign/notes.md`, `campaign/speakers.json`, `campaign/glossary.txt`, then the session's `transcript.md`.
2. Write `sessions/<session>/summary.md` following `prompts/summary.md`.
3. Update `campaign/notes.md` with new NPCs, places and open threads.
4. Suggest new glossary terms for names Whisper got wrong.
5. Copy the session into the GM bot, repo `pathfinder-campaigns` (follow its CLAUDE.md: fresh worktree from `origin/main`, e.g. `git -C pathfinder-campaigns worktree add D:\Projects\pathfinder-campaigns-<slug> -b sync/<slug> origin/main`; bump the version in its root `.claude-plugin/plugin.json`; PR, squash-merge):
   `skills/pathfinder/sezeni/sezeni_NN/zapis.md` <- `summary.md` (only for a new session; an existing `zapis.md` was edited by the GM bot, never overwrite it),
   `.../sezeni_NN/prepis.md` <- `transcript.md` with a header saying it is a raw transcript for grep only.
   The bot reads `zapis.md` and only greps `prepis.md`. NN follows the GM's numbering: 2026-09-29 = 03, 2026-10-11 = 04, 2026-10-13 = 05, 2026-10-21 = 06; a new session takes the next number after the highest `sezeni_NN` on `origin/main`.
   Party state goes into `skills/pathfinder/references/sezeni.md` (new "Po sezení NN" block and a row in the list), players into `references/hraci.md` and `references/hrac_<name>.md`.
   Before starting, check for an unmerged `sync/*` branch or leftover `D:\Projects\pathfinder-campaigns-*` worktree from an earlier session and finish it first (rebase on `origin/main`, push, PR, merge), so nothing is duplicated or lost.
   A private 1:1 call with a player is not a session: it goes to `.../sezeni/soukroma/<date>_<player>.md` (digest on top, raw transcript below), and what it changed goes into that player's row in `references/hraci.md`, their `references/hrac_<name>.md`, and the character file.

## Gotchas
- Transcription needs the GPU to itself. A game running in the background (e.g. Arma) made it ~5x slower; ask the user to close it.
- The GM often adds context from outside the recording (flashbacks sent on Messenger, rulings in chat, screenshots). Put it in the summary marked "(zpráva od GM)".
- A Craig zip can be missing a player's track: that player was absent. Say so in the summary.
