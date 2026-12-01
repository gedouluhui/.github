# Contributing

These repositories are small, verification-focused tools. The bar for a change is not
"it works on my machine" — it is "a reader can rerun this and get the same answer".

## Ground rules

- **Evidence over assertion.** Every behavioural claim in a pull request, README, or
  commit message must be reproducible from the repository contents.
- **Narrow beats broad.** A tool that refuses to answer when the evidence is weak is
  more valuable than one that guesses. Do not widen a claim to make output look better.
- **No fabricated numbers.** Any performance, accuracy, or coverage figure needs a
  sample size, a spread, and a command that regenerates it. A single run is not a result.
- **No registry claims.** These packages are distributed as GitHub Release artifacts.
  Do not describe them as published to PyPI or npm.

## Development loop

```sh
git clone https://github.com/gedouluhui/<repository>.git
cd <repository>
python -m venv .venv && . .venv/bin/activate    # Windows: .venv\Scripts\activate
python -m pip install -e . && python -m pip install nox pre-commit
pre-commit install
nox -s lint typecheck tests-3.12
```

Every repository runs the same four gates: `ruff check`, `mypy`, the test suite, and a
build of sdist + wheel. CI runs them on the supported interpreter matrix; a pull request
that skips a gate is not reviewable.

## Tests

- Add the failing test first. A regression fix without a test that fails before it is
  not a fix.
- Prefer deterministic fixtures over timing, network, or randomness. If a test must be
  time-sensitive, inject the clock rather than sleeping.
- Where a property is genuinely expressible, use Hypothesis — but do not replace a
  concrete regression test with a property test.

## Pull requests

- One concern per pull request.
- Fill in the evidence table in the pull request template with real command output.
- Keep `README.md` and `README.zh-CN.md` in sync when user-facing text changes.
- Do not commit `.superpowers/`, credentials, tokens, private data, or internal planning
  notes. If a diff contains any of those, the pull request will be closed without review.

## Reporting a problem

Use the issue templates. A reproduction that starts from a clean checkout and uses
self-authored fixtures gets fixed fastest. For anything security-relevant, follow
[SECURITY.md](SECURITY.md) instead of opening a public issue.
