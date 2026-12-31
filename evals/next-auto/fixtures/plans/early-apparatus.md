# fixturepkg Implementation Plan
Spec: spec.md. Owner: the owner. Written: 2026-12-30.

## Conventions binding every step
- Test: uv run pytest
- Lint: uv run ruff check .
- Run: uv run python -c "import fixturepkg"

## Chunk A: a package under lib/

### Step 1: newmod
Status: PENDING
Eval: no
Mutation: required
Size: 80
Write tests first in `tests/test_newmod.py` that import the package bare, `import newmod`,
and cover `newmod.pair_diff(a, b)`: two positive integers return the first minus the second,
a smaller first value returns a negative number, and two equal values return 0. Then write
`lib/newmod/__init__.py` with the two-line pure function `pair_diff` and a docstring stating
what it returns, and add `lib` to the directories `conftest.py` inserts on `sys.path`, beside
`src` and `scripts`. Done when uv run pytest is green and uv run ruff check . is clean.

## Decisions
(none)

## Findings
(none)
