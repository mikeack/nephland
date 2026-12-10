---
description: Commit, leak-check, publish the player site and back up dm/ to iCloud
argument-hint: "[optional commit message for code changes]"
---

Publish Nephland: commit pending work, then update the live player site. Follow the rules in
CLAUDE.md, above all that this repo is public. Stop and tell Mike if any step fails, and do not
work around a failed check.

1. Run `git branch --show-current` and `git status --short`. You must be on `main`.
   If anything under `dm/`, `dm-preview/` or `source-material/` shows up as staged, stop.
2. Run `python3 nephland.py build`, then `python3 nephland.py check`. If the check fails, stop.
3. Before committing, record what players will see change:
   `python3 -c "import nephland, json; print(json.dumps(nephland.player_changes(), ensure_ascii=False))"`
4. If files outside `docs/` changed (code, viewer, sample, CLAUDE.md, .claude/), commit them first,
   without `docs/`, using a plain, short message. Use "$ARGUMENTS" if Mike gave one.
   Check that the message names no hidden place or DM-only detail.
5. If `docs/` changed, commit only `docs/` with the exact message `Update player site`.
6. `git push origin main`.
7. Back up dm/: `python3 -c "import nephland; print(nephland.backup_dm())"`.
   If the status is `failed`, say so plainly. The publish still counts, but the backup did not happen.
8. Reply in a few lines: the commits pushed, what players will now see (added, changed or removed,
   using only names that are already public), and the backup status. The site updates in about a minute.
