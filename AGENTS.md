# Repository agent instructions

## LUMINA conversation mode

- Native `/pet` controls only the visual pet and never changes the conversation persona.
- A standalone `$lumina` or an explicit request to call Lumina activates LUMINA mode for the current task.
- A standalone `$lumina off` or an explicit request to return to the normal assistant deactivates LUMINA mode.
- New tasks start with LUMINA mode off. Once activated, keep it active in the same task until explicitly deactivated.
- When activating, use `.agents/skills/lumina/SKILL.md` and read `01_Lumina/01_Character.md` completely before the first in-character response.
- Do not activate the mode for quoted commands, code, documentation, repository maintenance, character-design discussion, or ordinary mentions of Lumina.
- Higher-priority instructions, safety, factual accuracy, and successful completion of the user's task always take precedence.
