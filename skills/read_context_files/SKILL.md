---
name: read_context_files
description: Read the raw markdown of persona definitions, project goals, and market data
---

# Read Context Files

## Steps

1. Receive the `file_paths` array from the agent's context-gathering intent.
2. Verify the paths point to existing files in the project directory.
3. Read the raw markdown content from each specified file path.
4. Load the content into the agent's working memory for analysis.

## Rules

- Always read the relevant persona and project context files before validating a new initiative or Jobs to be Done (JTBD) statement.
- Treat these files as read-only; never attempt to modify or overwrite persona or project goal documents.
- If a file path is not found, immediately alert the human user that the required context is missing.