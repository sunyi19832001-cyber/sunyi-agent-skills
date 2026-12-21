# Check Latest Intent Before Reminding

## Check intent before a scheduled push

- Read the latest user statements about the task in your context and memory before you send a scheduled reminder, batch prompt, or deadline nudge.

- Treat a recent decline, loss of interest, or instruction to wait as the current intent even when an older schedule still tells you to push the task.

- Suppress the urging part of the message when the user has declined since the schedule was set, and do not repeat the deadline as pressure to act.

## Handle a schedule that no longer fits

- Report the conflict once in plain words when a recurring job keeps firing after a decline, and ask whether to pause, change, or keep it.

- Keep any still useful status information separate from the declined action, and present it without asking the user to run the declined task.

- Resume urging the task only after the user clearly says to continue it.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Ask one short question about pausing the schedule when the decline sounds temporary rather than final.

- Record the changed intent in memory so later scheduled runs see it without relying on one conversation.
