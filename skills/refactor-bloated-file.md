# Skill: Refactor Bloated File

**Trigger:** User explicitly asks to split or refactor a bloated file, OR agent flags a file for split at end of task and user confirms.
**Scope:** Analyze an oversized file, propose a split plan, then execute ONLY after explicit confirmation.
**Output:** A split proposal first. Execution only after human approval.

---

## Critical Rules

- **Never split mid-task.** Complete the primary task first. Then propose a split.
- **Never split silently.** Always propose boundaries, wait for explicit confirmation.
- **Do not split generated or migration files.** Check `.archignore` first.
- **Splitting is a separate task**, not part of a feature implementation.

---

## Step 1 — Analyze the File

Before proposing anything, read the entire file and determine:

1. **Total line count** and how much it exceeds the threshold
2. **All responsibilities** the file currently holds (list each one)
3. **Dependency graph**: what does this file import? What imports it?
4. **Test coverage**: are the functions in this file tested? (If not → flag; splitting untested code is higher risk)
5. **Cohesion test** for each function: can it be named with ONE verb-noun pair?

---

## Step 2 — Produce the Split Proposal

Present the proposal in this format before writing any code:

```
## File Split Proposal: [filename] (N lines)

### Current responsibilities
This file currently owns:
1. [Responsibility A] — functions: foo(), bar()
2. [Responsibility B] — functions: baz(), qux()
3. [Responsibility C] — functions: process(), transform()

### Proposed split

**File 1: [new-filename-a.ext]** (~N lines)
- Responsibility: [Responsibility A]
- Exports: foo(), bar()
- Imports from: [list]
- Imported by: [list of files that will need their import updated]

**File 2: [new-filename-b.ext]** (~N lines)
- Responsibility: [Responsibility B]
- Exports: baz(), qux()
- Imports from: [list]
- Imported by: [list]

**File 3 (original file, reduced): [original-filename.ext]** (~N lines)
- Responsibility: [Responsibility C — what stays]
- Re-exports: foo, bar, baz, qux (optional: for backward compat if other files import from here)
- Note: re-export shim can be removed after all callers are updated

### Impact
- Files that need import updates: N files
- Test files affected: N files
- Estimated effort: LOW / MEDIUM / HIGH

### Test coverage status
[ ] All functions to be moved have tests — safe to split
[ ] Some functions have no tests — recommend adding tests before splitting (see principles/08)
[ ] No coverage at all — splitting is HIGH RISK; recommend adding smoke tests first

### Confirm to proceed?
Reply with "yes" or specify which modules to split (can split partially).
```

---

## Step 3 — Execute After Confirmation

Only after explicit confirmation:

1. Create new file(s) with extracted code
2. Update the original file (remove extracted code, optionally add re-export shim)
3. Update all import paths in files that import from the original
4. Run any available type-check or lint command to verify no broken imports
5. Report what changed

**Do NOT:**
- Change function logic while splitting (this is a pure structural refactor)
- Add new tests during the split (flag that tests should be updated — separate task)
- Rename functions during the split

---

## Splitting Heuristics

### Good split boundaries
- Functions with a distinct data type they operate on (all `User*` functions vs all `Order*` functions)
- Functions with a distinct layer responsibility (data fetching vs data transformation vs rendering)
- Functions that only call each other (high internal cohesion → stay together in one module)
- Functions with zero overlap in their import requirements

### Bad split boundaries
- Splitting by line count alone (equal halves, not cohesion halves)
- Splitting into a module with only 1-2 functions (not worth the import overhead)
- Splitting at a line where functions are tightly coupled (they'll end up importing each other)

### Re-export shim pattern (for backward compatibility during migration)
```typescript
// original-file.ts — during transition period
export { foo, bar } from './new-file-a'
export { baz, qux } from './new-file-b'
export { process, transform }  // kept in this file
```
The shim lets callers be updated gradually. Remove it once all callers are updated.

---

## Agent Rules

1. Never begin splitting without reading the full file first
2. Never begin splitting without producing the proposal format above
3. Never begin splitting without explicit user confirmation after the proposal
4. During execution: structural changes only — no logic changes, no renames
5. After execution: report all changed files and any remaining import updates the agent could not complete
