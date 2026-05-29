# Gemini CLI

Delegate generation, analysis, and research tasks to Google Gemini via the `gemini` CLI.

## When to Use

- **Live research** — current best practices, up-to-date APIs, how-to guides, unknowns that need real data. Gemini has built-in Google Search grounding and returns sourced answers.
- Bulk code generation (boilerplate, test scaffolds, data models)
- Codebase analysis and summarization
- Second opinion on architecture or debugging
- Any task where preserving Letta tokens matters and the task is well-scoped

## When to Use vs. Letta's `web_search`

- **Use Gemini** when you need a synthesized answer with reasoning — "what's the best approach to X in 2026?", "how do I do Y in Swift?", "what are the tradeoffs between A and B?"
- **Use `web_search`** when you need specific documents, exact URLs, or raw search results to scan yourself
- **Use Gemini** when the question is open-ended and benefits from Google's search grounding + model reasoning combined

## When NOT to Use

- Simple file reads, searches, or edits — use native tools directly
- Tasks requiring access to the local filesystem or running processes — Gemini runs in a sandbox
- Anything that needs to modify files in the current project — use Gemini for generation only, then apply results yourself
- Trivial one-liners — the overhead of a Gemini call isn't worth it

## Quota

**1000 requests per month.** Treat every call as scarce. Prefer:
- Batching multiple small questions into one prompt
- Using native tools first, Gemini second
- Non-interactive mode (`-p`) for all calls — never launch interactive mode

## Command Reference

### Non-interactive (headless) mode — always use this

```bash
# Simple text response
gemini -p "your prompt here"

# JSON output (for structured parsing)
gemini -p "your prompt here" --output-format json

# Stream JSON (for long-running tasks)
gemini -p "your prompt here" --output-format stream-json

# Specify model
gemini -p "your prompt here" -m gemini-2.5-flash

# Include additional directories for context
gemini -p "your prompt here" --include-dirs ../lib,../docs

# Auto-approve all actions (YOLO mode — use cautiously)
gemini -p "your prompt here" -y

# Read-only / plan mode (no file modifications)
gemini -p "your prompt here" --approval-mode plan
```

### Available models

- `gemini-2.5-flash` — fast, good for generation and simple analysis
- `gemini-2.5-pro` — slower, better reasoning (use sparingly)
- Default: Gemini 3 with 1M token context window

### Key flags

| Flag | Purpose |
|------|---------|
| `-p, --prompt` | Non-interactive mode (required for skill use) |
| `-m, --model` | Model selection |
| `-o, --output-format` | `text`, `json`, or `stream-json` |
| `-y, --yolo` | Auto-approve all tool actions |
| `--approval-mode plan` | Read-only — no file writes or shell commands |
| `--include-directories` | Add directories to workspace context |
| `-r, --resume` | Resume a previous session |
| `-s, --sandbox` | Run in sandbox |

## Usage Patterns

### Research with Google Search grounding

```bash
gemini -p "What is the current best practice for NSView accessibility in macOS 15? Include sources."
```

### Look up unknown APIs or patterns

```bash
gemini -p "How do you use XCUITest to interact with NSSavePanel in macOS? Show a working example."
```

### Generate code from a spec

```bash
gemini -p "Write a Swift XCUITest class for [specific tests]. Here is the spec: [paste spec]" --output-format text
```

### Analyze a codebase

```bash
gemini -p "Summarize the architecture of this project" --include-directories src/
```

### Get a second opinion

```bash
gemini -p "Review this approach for [problem]: [describe approach]. What are the risks?" --approval-mode plan
```

### Batch multiple questions

```bash
gemini -p "Answer all three: 1) [question 1] 2) [question 2] 3) [question 3]"
```

## Guardrails

1. **Never pipe Gemini output directly into files or shell commands.** Always capture the output, review it, then apply changes yourself using Edit/Write tools.
2. **Never pass secrets, API keys, or credentials** in Gemini prompts.
3. **Count your calls.** Track usage mentally — with 1000/month, roughly 33/day. Don't burn them on trivial questions.
4. **Prefer `--approval-mode plan`** when you only need analysis, not file modifications.
5. **Use `--output-format json`** when you need to parse the response programmatically.
6. **Timeout:** Gemini calls can take 30-60s for complex prompts. Set Bash timeouts accordingly (120000ms minimum).

## Integration with Letta Code

When using this skill from a Letta Code session:
- Use the Bash tool to call `gemini -p "..."`
- Capture the output and apply it with native tools (Edit, Write)
- Don't expect Gemini to modify your project files directly — it runs in its own sandbox
- Combine with Letta's native tools: use Gemini for generation, Letta for precise editing
