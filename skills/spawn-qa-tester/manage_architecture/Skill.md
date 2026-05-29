---
name: manage_architecture
description: Spawns the arch-doc-manager to update or create architecture documentation while strictly enforcing SemVer and removing outdated files.
---

# Manage Architecture

Delegate the creation and lifecycle management of architecture documents to the `arch-doc-manager` subagent. 

## Invocation
Use the Task tool to spawn `arch-doc-manager`. Structure your prompt exactly like this:

### Domain Target

[e.g., Authentication, Database, Frontend Routing]
Current Version State

[List the current file name if it exists, e.g., docs/architecture/auth-v1.2.0.md]
SemVer Instruction

[State whether this is a MAJOR, MINOR, or PATCH change, and specify the new target version number.]

## Stale Doc Instruction

[Tell the agent to either ARCHIVE or DELETE the previous version.]
Architectural Changes

[Provide the raw architectural decisions, diagrams, or context that need to be documented.]


## Post-Execution Review
Verify that the subagent returned a success message confirming the new file was created AND the old file was explicitly removed or archived. If the old file still exists in the active directory, you must use your own `Bash` tool to remove it immediately.