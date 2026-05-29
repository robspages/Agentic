# Deckle Issue Workflow

Manage Deckle project issues using the `hub` CLI. Follow test-driven workflow: write failing tests first, fix, then verify tests pass.

## Prerequisites

The `hub` CLI must be installed and authenticated. Check:
```bash
which hub
hub issue
```

If not installed: `brew install hub`

## Workflow

### 1. Poll Issues
```bash
cd ~/Projects/deckle
hub issue
```

### 2. Select an Issue
Pick the highest priority open issue from the list.

### 3. Claim the Issue
Add your agent name as a label:
```bash
hub issue update <issue_number> -l "<agent name>"
```

### 4. Validate issue and Write Failing Tests First
- Run the application and use accesibility tools to exercise it in order to trigger the issue conditions
- Determine which test suite applies:
  - **SwiftUI/App tests**: `DeckleMac/DeckleMacTests/` (Xcode)
  - **Rust engine tests**: `deckle_core/` (cargo)
- Tests must **fail** because the feature is broken
- If tests pass, the tests are wrong (they're not detecting the bug)

### 5. Run Tests to Confirm Failure

**Swift tests:**
```bash
cd ~/Projects/deckle/DeckleMac
xcodebuild test -scheme DeckleMac -destination 'platform=macOS'
```

**Rust tests:**
```bash
cd ~/Projects/deckle/deckle_core
cargo test
```

**Log the test run.** Every test execution must be recorded in `QA/runs/` with a timestamped markdown file: `vqa-YYYY-MM-DD-HHMM.md`. Use the format from existing run files. This is not optional — if you run tests, you log the run. No exceptions.

### 6. Fix the Issue
- Understand the intent implied by the issue and the core Features of Deckle. 
- Implement the fix in line with the intent of the application
- Look holistically — fix the root cause, not just surface symptoms
- We are optimizing for correctness and low regessions, not speed of closing the issue. 
- Follow coding directives in `docs/protocols/CodeRules.md`. 

### 7. Run Tests to Confirm Fix
Run both test suites:
```bash
# Swift
cd ~/Projects/deckle/DeckleMac && xcodebuild test -scheme DeckleMac -destination 'platform=macOS'

# Rust
cd ~/Projects/deckle/deckle_core && cargo test
```

All tests should **pass**. 

**Log the test run.** Record results in `QA/runs/vqa-YYYY-MM-DD-HHMM.md`. Every run gets logged. No exceptions.

### 8. Close the Issue
```bash
hub issue update <issue_number> -c
```

### 9. Commit with Issue Reference
```bash
git add <files_changed>
git commit -m "$(cat <<'EOF'
<issue_title>

Fixes #<issue_number>

<summary of what was fixed>

👾 Generated with [Letta Code](https://letta.com)
EOF
)"
```

### 10. Repeat
Run `/clear ` to reset context and prevent drift. 
Run `deckle-issues` step 1 and take the next issue.

## Quick Reference

| Step | Command |
|------|---------|
| List issues | `gh issue list` |
| Claim issue | `gh issue update <#> -l "letta-code"` |
| Swift tests | `xcodebuild test -scheme DeckleMac -destination 'platform=macOS'` |
| Rust tests | `cargo test` |
| Close issue | `gh issue update <#> -c` |
| Commit | `git commit -m "Issue title (fixes #<#>)"` |

## Important Notes

- **Tests must fail first**: If you write tests for a bug and they pass, the tests don't correctly detect the bug
- **Fix root causes**: Don't patch surface symptoms; understand and fix the underlying issue
- **Follow project conventions**: Check `docs/CodeRules.md` and `docs/Specs.md` for coding standards
- **Log every test run**: Record results in `QA/runs/vqa-YYYY-MM-DD-HHMM.md`. If you ran tests, you log the run. No exceptions. If you skip this, you are violating the proof standard.
- **Authentic UI testing**: Use `.click()` and drag gestures, not `.adjust()` or `app.typeKey()`. See CodeRules section 11.
- Whether a test issue existed before your change or not is irrelevant. **It is your responsbility to leave the code cleaner than you found it.** 

