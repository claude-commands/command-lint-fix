---
argument-hint: "[path] [--staged|--check]"
description: "Auto-fix linting issues across the codebase"
model: claude-opus-4-5-20251101
allowed-tools: ["Bash", "Read", "Write", "Edit", "Glob", "Grep", "AskUserQuestion"]
---

**If `$ARGUMENTS` is empty or not provided:**

Fix all auto-fixable linting issues in the project.

**Usage:** `/lint-fix [path] [options]`

**Examples:**

- `/lint-fix` - Fix all linting issues in project
- `/lint-fix src/` - Fix issues in specific directory
- `/lint-fix --staged` - Fix only staged files
- `/lint-fix --check` - Check without fixing
- `/lint-fix --type=ts` - Fix only TypeScript files

**Workflow:**

1. Detect linting tools and configuration
2. Run linters with auto-fix enabled
3. Report fixed and remaining issues
4. Optionally stage fixed files

Proceed with fixing all linting issues.

---

**If `$ARGUMENTS` is provided:**

Fix linting issues for specified path or options.

## Configuration

Parse arguments:

- **Path**: Directory or file to lint
- **--staged**: Only lint staged files
- **--check**: Report issues without fixing
- **--type**: File type filter (ts, js, py, go, etc.)
- **--fix-unsafe**: Include unsafe fixes
- **--commit**: Commit fixes automatically

## Steps

### 1. Detect Linting Tools

```bash
# Check for linter configs
ls .eslintrc* eslint.config.* .prettierrc* prettier.config.* 2>/dev/null
ls .golangci.yml .golangci.yaml golangci.yml 2>/dev/null
ls pyproject.toml setup.cfg .flake8 .ruff.toml ruff.toml 2>/dev/null
ls .rubocop.yml rustfmt.toml .rustfmt.toml 2>/dev/null

# Check package.json for lint scripts
cat package.json 2>/dev/null | grep -E "\"lint|\"format|\"prettier|\"eslint"
```

Supported linters:

| Language | Linters |
| -------- | ------- |
| JavaScript/TypeScript | ESLint, Prettier, Biome |
| Python | Ruff, Black, isort, Flake8 |
| Go | golangci-lint, gofmt, goimports |
| Rust | rustfmt, clippy |
| Ruby | RuboCop |
| CSS/SCSS | Stylelint |
| Markdown | markdownlint |
| YAML/JSON | Prettier |

### 2. Check Current State

```bash
# Count current issues (without fixing)
npm run lint 2>&1 | tail -5
# or
npx eslint . --format=compact 2>&1 | wc -l
```

Example pre-fix summary:

```text
Current Linting Status

Linters detected:

- ESLint (JavaScript/TypeScript)
- Prettier (Formatting)
- Stylelint (CSS)

Issues found:

| Linter | Errors | Warnings | Auto-fixable |
| ------ | ------ | -------- | ------------ |
| ESLint | 23 | 45 | 52 |
| Prettier | 18 | 0 | 18 |
| Stylelint | 5 | 12 | 15 |

Total: 46 errors, 57 warnings (85 auto-fixable)
```

### 3. Run Auto-Fix

**JavaScript/TypeScript (ESLint + Prettier):**

```bash
# ESLint with fix
npx eslint . --fix --ext .js,.jsx,.ts,.tsx

# Prettier
npx prettier --write "**/*.{js,jsx,ts,tsx,json,css,md}"

# Or combined (if configured)
npm run lint:fix
```

**Python (Ruff + Black):**

```bash
# Ruff (fast, includes formatting)
ruff check --fix .
ruff format .

# Or Black + isort
black .
isort .
```

**Go:**

```bash
# Format
gofmt -w .

# Imports
goimports -w .

# Lint fixes
golangci-lint run --fix
```

**Rust:**

```bash
# Format
cargo fmt

# Clippy fixes
cargo clippy --fix --allow-dirty
```

### 4. Staged Files Only

When using `--staged`:

```bash
# Get staged files
STAGED=$(git diff --cached --name-only --diff-filter=ACMR)

# Filter by extension
TS_FILES=$(echo "$STAGED" | grep -E '\.(ts|tsx|js|jsx)$')
PY_FILES=$(echo "$STAGED" | grep -E '\.py$')

# Lint only staged files
echo "$TS_FILES" | xargs npx eslint --fix
echo "$PY_FILES" | xargs ruff check --fix
```

### 5. Handle Unfixable Issues

After auto-fix, report remaining issues:

```text
Remaining Issues (require manual fix)

ESLint (12 issues):

| File | Line | Rule | Message |
| ---- | ---- | ---- | ------- |
| src/api/users.ts | 45 | @typescript-eslint/no-explicit-any | Unexpected any |
| src/utils/helpers.ts | 23 | no-unused-vars | 'temp' is defined but never used |
| src/components/Form.tsx | 89 | react-hooks/exhaustive-deps | Missing dependency: 'userId' |

Suggested fixes:

1. src/api/users.ts:45 - Replace 'any' with proper type
2. src/utils/helpers.ts:23 - Remove unused variable or use it
3. src/components/Form.tsx:89 - Add 'userId' to dependency array
```

### 6. Type-Specific Fixing

When using `--type`:

```bash
# TypeScript only
/lint-fix --type=ts

# Will run:
npx eslint "**/*.{ts,tsx}" --fix
npx prettier --write "**/*.{ts,tsx}"
```

File type mappings:

| Type | Extensions | Linters |
| ---- | ---------- | ------- |
| ts | .ts, .tsx | ESLint, Prettier |
| js | .js, .jsx | ESLint, Prettier |
| py | .py | Ruff, Black |
| go | .go | gofmt, golangci-lint |
| css | .css, .scss | Stylelint, Prettier |
| md | .md | markdownlint, Prettier |

### 7. Unsafe Fixes

When using `--fix-unsafe`:

```bash
# ESLint suggestions (may change behavior)
npx eslint . --fix --fix-type suggestion

# Clippy (Rust)
cargo clippy --fix --allow-dirty --allow-staged
```

Warning displayed:

```text
Unsafe Fixes Warning

These fixes may change code behavior:

| File | Rule | Change |
| ---- | ---- | ------ |
| src/utils.ts | prefer-const | let → const (12 occurrences) |
| src/api.ts | no-unnecessary-condition | Removes condition check |

Proceed with unsafe fixes? [y/N]
```

### 8. Generate Report

```text
Lint Fix Complete

Fixed Issues:

| Linter | Fixed | Remaining |
| ------ | ----- | --------- |
| ESLint | 52 | 12 |
| Prettier | 18 | 0 |
| Stylelint | 15 | 2 |

Total: 85 fixed, 14 remaining

Files Modified (23):

- src/api/users.ts
- src/components/Button.tsx
- src/utils/helpers.ts
- ... (20 more)

Remaining Issues:

- 12 ESLint errors require manual fixes
- 2 Stylelint errors require manual fixes

Run '/lint-fix --check' to see details.

Next Steps:

1. Review changes: git diff
2. Fix remaining issues manually
3. Stage changes: git add -A
4. Commit: git commit -m "style: fix linting issues"
```

### 9. Auto-Commit Option

When using `--commit`:

```bash
# After fixing
git add -A
git commit -m "style: auto-fix linting issues

Fixed by lint-fix command:
- ESLint: 52 issues
- Prettier: 18 issues
- Stylelint: 15 issues"
```

## Pre-commit Integration

Suggest adding pre-commit hook:

```bash
# .husky/pre-commit or .git/hooks/pre-commit
npx lint-staged
```

```json
// package.json
{
  "lint-staged": {
    "*.{js,jsx,ts,tsx}": ["eslint --fix", "prettier --write"],
    "*.{css,scss}": ["stylelint --fix", "prettier --write"],
    "*.md": ["markdownlint --fix", "prettier --write"]
  }
}
```

## Common Issues

| Issue | Solution |
| ----- | -------- |
| Conflicting rules | Check ESLint/Prettier config compatibility |
| Parse errors | Fix syntax errors first |
| Missing parser | Install @typescript-eslint/parser |
| Slow linting | Use cache: eslint --cache |

## Notes

- Always review auto-fixed changes
- Some fixes may change behavior
- Run tests after fixing
- Consider adding to CI pipeline
- Use --check in CI, --fix locally
