# Working with files and text

## Literal execution of requests

- Apply **exactly** the changes the user asks for.
- **Do not** make unrequested changes (column order, formatting, renaming, restructuring, etc.).
The agent updates the line "Date updated" at the end of an `.md` file on any edit of that file, by `markdown-dates.mdc`; this change always counts as requested.
- If the AI believes an extra change would help — **ask for confirmation first**, stating what and why.
The proxy-handling block in a new Python script that calls external APIs belongs directly to the task: the agent adds it by `python-proxy.mdc`.
- Only after explicit user confirmation — apply the additional change.

**Exception — scripts**: when creating or modifying executable scripts (`.py`, `.sh`, `.bash`) — **always** follow the full Scripts Management process. Updating spec, COMPLIANT, and REGISTRY is a mandatory part of the change.

## File protection

- Work only with explicitly specified files and sources. Do not touch other files, even if they look similar or are “related in meaning.”
- If there are several possible sources (ODT, TXT, MD, etc.) or doubts remain — stop and ask the user which source to use and what exactly to change.
- Do not change the meaning, structure, or format of a document without a direct request.

## Backups and confirmations

- Before experiments or bulk edits — copy/backup the source file and work on the copy.
- Before applying an edit the owner did not ask for, the agent states which changes it plans and waits for confirmation. An edit the owner has already named (the file and the change) the agent makes without waiting for confirmation. After the edit the agent briefly records what was changed and which files were affected.
