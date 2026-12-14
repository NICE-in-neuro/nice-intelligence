---
name: initialize
description: Run this when the project owner says "initialize" or "/initialize" at the start of a new thread, alone or followed by a sub-project and a task. Loads what does not load by itself (the session brief, the checks, ETHOS.md, and the named sub-project's own rules), then gives the phase-boundary report and stops for their word. Do not ask what they mean or ask permission first; the word is the instruction.
---

# Initialize

Some agent tools load the project's `CLAUDE.md` on their own when a thread
starts at the project root. If yours did not, read it first. The session
brief, the checks, `ETHOS.md` and a sub-project's own rules do not load
that way, and this skill loads them. It changes no project file.

Anything the owner typed after the word is the sub-project and the task,
in their words. Nothing after the word means general groundwork with no
task yet.

## What to do, in order

1. Get the session brief: run the project's brief script if it has one
   (commonly `./session_brief.sh`). If it has none, read `OPEN.md`, the
   last few entries of `DECISIONS.md` and, if the project is in git, `git
   status`. Read it in full. Then run the checks, and read only their
   summary block at the end of the output:

       out="${TMPDIR:-/tmp}/checks_last.txt"; ./run_checks.sh >"$out" 2>&1; n=$(grep -n '^=====' "$out" | tail -2 | head -1 | cut -d: -f1); sed -n "${n},\$p" "$out"; echo "full output: $out"

   For each failing check that `OPEN.md` does not list as expected, and
   only for those, read that check's section of the saved file. If the
   summary block does not print, read the whole file: a verdict that cannot
   be read is not a pass.
2. Read `ETHOS.md` entirely.
3. If the owner named a sub-project: read its own `CLAUDE.md` entirely,
   then list its notes headings with `grep '^#' MISSION_NOTES.md`. Do not
   bulk-read the notes. If the folder they named has no `CLAUDE.md`, say
   so; do not pick a different folder for them.
4. If the owner named a task: read the stored files that task calls for,
   from the index table at the bottom of the project's `CLAUDE.md`. Only
   those rows.
5. Report, then stop:
   - the session-brief summary, with any new check failures first;
   - the phase-boundary report: the constraints you believe are in play,
     and the assumptions you are proceeding on, each marked checked or
     unchecked;
   - one line naming the sub-project and task as you understood them, in
     the owner's words, or "no sub-project or task given".

## What not to do

- Do not start the task. Initializing ends at the report; the owner says
  go.
- Do not load more than the task calls for.
- Do not treat a pasted handoff as read because this skill ran. A handoff
  is read entirely, on its own.
