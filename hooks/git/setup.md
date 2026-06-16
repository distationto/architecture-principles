# Git Hook Setup

Install the pre-commit hook to enforce size warnings and secret detection locally.

---

## Installation

### Option 1 — Symlink (recommended)

Keeps the hook in source control and automatically updates when the repo is pulled.

```bash
# From the root of YOUR project (not this repository)
ln -sf /path/to/architecture-principles/hooks/git/pre-commit .git/hooks/pre-commit
chmod +x .git/hooks/pre-commit
```

### Option 2 — Copy

```bash
cp hooks/git/pre-commit .git/hooks/pre-commit
chmod +x .git/hooks/pre-commit
```

Copy `.archignore` to your project root:
```bash
cp hooks/git/.archignore .archignore
```

### Option 3 — Husky (Node.js projects)

```bash
npm install --save-dev husky
npx husky install
npx husky add .husky/pre-commit "bash hooks/git/pre-commit"
```

Add to `package.json`:
```json
{
  "scripts": {
    "prepare": "husky install"
  }
}
```

### Option 4 — pre-commit framework (Python / multi-language projects)

Add to `.pre-commit-config.yaml`:
```yaml
repos:
  - repo: local
    hooks:
      - id: architecture-size-check
        name: Architecture file size check
        entry: hooks/git/pre-commit
        language: script
        pass_filenames: false
```

Install:
```bash
pip install pre-commit
pre-commit install
```

---

## Verify Installation

Make a test commit — the hook should run and either pass silently or display a warning:

```bash
echo "# test" >> test_file.md
git add test_file.md
git commit -m "test hook"
git reset HEAD~1  # undo the test commit
rm test_file.md
```

---

## Behavior Summary

| Situation | Behavior |
|-----------|----------|
| File is in `.archignore` | Skipped — no check |
| File shrunk or stayed the same | No warning |
| File grew, but is still ≤300 lines | No warning |
| File grew past 300 lines in this commit | Warning printed; commit **proceeds** |
| Secret pattern detected in staged diff | Error printed; commit **blocked** |

**Warnings do not block commits.** They are advisory. The goal is visibility, not friction.

**Secret detection is a hard block.** This is non-negotiable. If it's a false positive, add the file to `.archignore` or use `git commit --no-verify` with a documented justification.

---

## Customizing the Threshold

The 300-line threshold is defined at the top of `hooks/git/pre-commit`:

```bash
THRESHOLD=300
```

Change it per project by editing the copied hook, or by passing an environment variable:

```bash
ARCH_THRESHOLD=500 git commit -m "..."
```

To support this, replace the threshold line in the hook with:
```bash
THRESHOLD="${ARCH_THRESHOLD:-300}"
```

---

## CI Integration

The pre-commit hook runs locally. For CI enforcement, add to your pipeline:

```yaml
# GitHub Actions example
- name: Check file sizes
  run: |
    find . -name "*.py" -o -name "*.ts" -o -name "*.tsx" | \
    while read f; do
      lines=$(wc -l < "$f")
      if [ "$lines" -gt 600 ]; then
        echo "MUST ADDRESS: $f has $lines lines (>600)"
      elif [ "$lines" -gt 300 ]; then
        echo "WARNING: $f has $lines lines (>300)"
      fi
    done

- name: Secret scan
  uses: gitleaks/gitleaks-action@v2
```

Note: CI checks all files; the git hook checks only files that **grew** in the current commit.
