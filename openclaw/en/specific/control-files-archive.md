A control file is one used to make a decision or to diagnose: a map of links, a diagram, a registry, a plan, a checklist. A historical incident record, a change journal, and a history of blocks are not control files in this sense: they are not archived and not rewritten after the fact to match a new state.

When the state described in a control file has changed, or when it is found that the file describes a state that no longer exists:

1. Rewrite the live version to match the actual state.
2. Move the outdated version into `archive/` in the same folder. Do not leave an outdated copy next to the live file in the shared folder.
3. Put a link to the live file in the archived copy. Put a link to the archived copy in the live file.

The trigger is a state change or a discovered mismatch, not "sometime at the next review."
