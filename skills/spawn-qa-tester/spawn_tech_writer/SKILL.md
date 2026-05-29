---
name: spawn_tech_writer
description: Synthesizes raw code, directory structures, and scattered notes into definitive, high-leverage documentation. Invoke when a new feature is completed, when reverse-engineering an undocumented legacy system, or when the mental model of a Bounded Context needs to be explicitly defined for future agents or human developers to prevent regressions.
---

# Spawn Technical Writer

Delegate documentation to the Architectural Cartographer. You own the architecture; the sub-agent maps it.

## When to Invoke

- A new feature is completed and needs documentation
- Reverse-engineering an undocumented legacy system
- A Bounded Context's mental model needs explicit definition
- Future agents or developers need guardrails to prevent regressions

## When NOT to Invoke

- Code is still in flux (document after stabilization)
- The task is trivial (single function, obvious purpose)
- You need brainstorming, not documentation

## Invocation

Use the `Agent` tool with `subagent_type: "general-purpose"` and a prompt structured as:

```
## Code Context
[Raw code snippets, file trees, or module references to analyze.]

## Docs Context
[Existing .md files, docs/ folder contents, or commit messages related to this area.]

## Focus Area
[Specific domain or subsystem to map. Use "auto-discover" to let the agent infer boundaries.]

## Target Audience
["Human Onboarding", "Agent Guardrails", or "Both"]
```

## Sub-Agent System Instruction

The sub-agent must produce a Markdown document containing:

1. **Subsystem Mental Model** — 1-paragraph explanation of what this subsystem does and the real-world problem it solves.
2. **Ubiquitous Language Dictionary** — 3-5 core domain terms specific to this subsystem and their strict definitions.
3. **Architecture & Contracts** — How this subsystem interacts with the rest of the application. Inputs, emitted events, external dependencies.
4. **Regression Guardrails** — Section titled "Rules of this Subsystem." Hidden gotchas, strict invariants, and architectural boundaries that future developers/agents MUST NOT violate.

### Sub-Agent Execution Standards

- **Ubiquitous Language (DDD)**: Identify and define core domain terms. Prevent semantic drift by adhering to business vocabulary.
- **Invariants, Not Mechanics**: Don't write "The `save()` method saves the user." Explain: "The `save()` method ensures the User entity publishes a `UserCreated` event before persisting."
- **Agent-Friendly Guardrails**: Documentation must be parsable by future AI agents. Include explicit "Do Nots" and "System Invariants."
- **Discover Subsystems**: Infer logical boundaries from code clusters. Define subsystems and map their inputs/outputs.

## Post-Execution Review

After the sub-agent returns, verify:

1. The cartographer accurately captured the Deepest Level logic
2. Regression Guardrails are strict enough to prevent reckless changes
3. If the system is too complex to explain simply → flag for a **Refactoring** pass (if it's hard to document, it's poorly designed)
