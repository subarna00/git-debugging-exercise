# Task 1: Inspection Findings

## Problematic Commits Identified

### 1. Commit mixing unrelated changes
**Commit:** `2ee27fa` - "quick fix"
**Issue:** Three unrelated changes in one commit: README Features section, config.txt, notes.txt

### 2. Commit with incorrect content
**Commit:** `4a0530f` - "refactor: Update todo list with progress"
**Issue:** Added erroneous line to todo.txt: "This line should not be here - it was added by mistake."

### 3. Commit containing sensitive information
**Commit:** `f6cd227` - "feat: Add configuration file"
**Issue:** Added secrets.txt with hardcoded API key (redacted).
