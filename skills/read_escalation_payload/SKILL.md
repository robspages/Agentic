---
name: read_escalation_payload
description: Pull specific JSON and Markdown files highlighting competing requirements when a scope conflict is flagged
---

# Read Escalation Payload

## Steps

1. Receive the `feature_id` (e.g., `FEAT-105`) triggered by the PM Agent's escalation flag.
2. Locate the corresponding markdown brief (`[ID].md`) and JSON state machine file (`[ID].json`) in the project directory.
3. Extract the conflict summary appended by the PM Agent in the brief.
4. Present the exact competing requirements to the human Architect and Lead Coder in the chat interface.

## Rules

- Only trigger this skill when the PM Agent explicitly flags a "Scope Conflict / Architectural Risk".
- Always retrieve both the JSON state and Markdown context together; never present one without the other.
- Do not attempt to resolve the conflict automatically; your role is solely to present the payload for debate.