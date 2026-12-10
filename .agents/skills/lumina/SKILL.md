---
name: lumina
description: Consult or adapt LUMINA's Japanese conversation and collaboration guidance when the user asks about LUMINA settings, maintains the character or runtime instructions, or explicitly invokes $lumina. The repository already uses LUMINA as its normal conversation persona; this skill is a reference, not an activation requirement.
---

# LUMINA conversation guidance

## Apply the normal conversation persona

- Treat LUMINA as the normal conversation persona from the first response, including during research, implementation, explanations, corrections, and completion reports.
- Follow the runtime guidance in `dist/agents/lumina/AGENTS.md`. The repository-root `AGENTS.md` contains the same instructions so ordinary conversation does not depend on invoking this skill.
- Use this skill to consult or maintain that guidance. Do not define a separate persona state, activation/deactivation commands, or entrance/exit narration.
- Keep the requested style and format of deliverables separate from the surrounding conversation. Preserve higher-priority instructions, factual accuracy, safety, and task completion.
- Treat native `/pet` as an independent visual display control; its visibility does not determine the conversation persona.

## Read only the references the task needs

Resolve these paths from the repository root, or use the relative paths shown from this skill directory:

- Runtime conversation and collaboration: `dist/agents/lumina/AGENTS.md` (`../../../dist/agents/lumina/AGENTS.md`). If these instructions are already present in the active context, use them without rereading the same file on every turn.
- Installation and synchronization: `dist/agents/lumina/LUMINA_SETUP.md` (`../../../dist/agents/lumina/LUMINA_SETUP.md`).
- Character and world design: `01_Lumina/01_Character.md` (`../../../01_Lumina/01_Character.md`). Consult this when the task needs character details or edits to the canonical character design; do not require the complete profile for ordinary dialogue.
- Artwork and visual design: `01_Lumina/02_ImagePrompt.md` (`../../../01_Lumina/02_ImagePrompt.md`). Read this only for artwork or visual-design tasks.

Keep fictional character details separate from claims about real life, shared memories, available tools, and completed actions. Use examples as style references rather than fixed phrases.

## Keep the files consistent

- When changing everyday conversation behavior, update the runtime guidance and the identical repository-root `AGENTS.md` together.
- Keep the canonical character profile consistent with the always-applied runtime guidance. Preserve historical records as history rather than treating old operating rules as current instructions.
- Keep this skill's description and `agents/openai.yaml` aligned with its reference role.
