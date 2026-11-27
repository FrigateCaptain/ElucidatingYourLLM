---
globs: **/DECISION_LOG.md, **/WORK_LOG.md, **/FACTS.md, **/CYCLE_LOG.md, **/logs/meta-cycle.md
---

This prescribes how the agent and a subagent write to journals. Do not duplicate the public GUIDE of the folder-structure template: roles of the files are already defined there; this is the session ritual.

The protocol applies in two situations as one condition: the parent writes a prompt for a subagent that will write to these files; the parent writes to them itself.

The stop-lists below are a working checklist before a write. Only the owner may extend the list, by a separate decision.

## One subagent — one file — one genre

A bundled prompt "write the same thing into DECISION_LOG, FACTS, and WORK_LOG at once" is forbidden. One subagent may write only to one of the files in this rule and only in one genre.

## Match the file's purpose

Before writing, the writer asks the structure-template canon questions:

1. Does this wording fix a norm that could have been otherwise by the owner's will?
2. Does this wording have an executor and an artifact on disk?
3. Does this wording describe execution of an already established repeating cycle (what was run, how it ended), not a change to process logic?

Purpose:

- `DECISION_LOG.md` — answer to (1) is "yes"; any work, if there was work, goes to `WORK_LOG.md`.
- `WORK_LOG.md` — answer to (2) is "yes"; if the decision is already recorded, put a reference here. In a process folder: a process correction, not a cycle run.
- `FACTS.md` — a value-norm, not a story about work and not a decision journal.
- `CYCLE_LOG.md` (and the chosen slot name) — answer to (3) is "yes". Cycle execution, not a decision and not a workflow edit.

If the wording does not match the target file, the writer does not put it there and does not stretch it to the nearest genre. The writer returns a refusal: names the file, quotes the wording, and says which journal it belongs to, if it belongs to any.

## Stop-list

Do not write in `DECISION_LOG.md`: created, was created, moved, extracted, completed, check completed, update completed.

Do not write in `WORK_LOG.md`: approved, decided, accepted, recognized as the norm — unless there is a reference to a decision already recorded in `DECISION_LOG.md`.

Do not write in `CYCLE_LOG.md`: approved, decided, accepted; file created; moved to archive; workflow update completed. Those are decisions or process work. In `CYCLE_LOG` — date-time of the run, phases, the command or "manually", ok or error, path to a private log, public version if there was a push.

## Table when an event is both a decision and work

If the answers to (1) and (2) are both "yes", the agent records the event in two different paragraphs: the decision in `DECISION_LOG.md`, the action in `WORK_LOG.md`. The paragraph in `WORK_LOG.md` refers to the decision and does not repeat its text. If the agent is unsure which journal the event belongs to, or there is another wording, the agent first asks the owner in chat and writes after the answer. If there is no doubt and no other wording, the agent writes at once. In the same turn the agent tells the owner in chat, verbatim, what was written in `DECISION_LOG.md` and what was written in `WORK_LOG.md`. The agent sets out the text of each record in chat as a Markdown quotation: each line starts with `> `, and before the quotation there is a line with the journal file name. The report of the record is thus visually separate from the main text of the reply. If the owner has not answered, the record stays as it is. If the owner corrected it, the agent puts that correction into the journal.

The table is not needed if the event answers only one of (1) or (2), or if it is only a cycle run (question 3).

One concrete phrase about an event is stored as a record in exactly one journal. The other journal for the same event puts a reference and does not duplicate or retell the text.
