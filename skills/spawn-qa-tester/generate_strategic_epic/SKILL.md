---
name: generate_strategic_epic
description: Write the output of a validated initiative to an EPIC file as the official handoff artifact
---

# Generate Strategic Epic

## Steps

1. Gather the agreed-upon `title`, `target_persona`, `jtbd_statement`, and `acceptance_criteria` from the conversational debate.
2. Format the inputs into the standardized Epic markdown template.
3. Generate a sequential, unique ID for the Epic (e.g., `EPIC-012`).
4. Write the output to a new file in the designated Epics folder (e.g., `./project_docs/epics/EPIC-012.md`).

## Rules

- Never generate an Epic without a strict Jobs to be Done (JTBD) statement.
- The JTBD must rigidly follow the format: "When [Situation], I want to [Motivation], so I can [Expected Outcome]."
- Acceptance criteria must be entirely non-technical (focusing strictly on user outcomes, not implementation).
- Do not proceed with generation if the initiative cannot be mapped directly back to a validated persona pain point.