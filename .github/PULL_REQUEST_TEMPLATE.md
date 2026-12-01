<!-- Applies to every repository in this account unless that repository defines its own template. -->

## What this changes

<!-- One paragraph. Name the failure the change prevents, not the feature it adds. -->

## Evidence

Every claim in this description must be reproducible. Fill in what you actually ran and what it printed.

| Gate | Command | Result |
| --- | --- | --- |
| Tests | `python -m pytest tests -q` | |
| Lint | `ruff check .` | |
| Types | `mypy --config-file=pyproject.toml` | |
| Build | `python -m build` | |

## Honesty checklist

- [ ] No number appears without a sample size, an interval, or a reproduction command.
- [ ] Nothing is claimed that was not executed on this machine.
- [ ] No credentials, tokens, private data, or internal planning notes are included.
- [ ] No registry publication is claimed unless a release artifact URL is linked.
- [ ] New behaviour has a test that fails before the change and passes after it.
- [ ] `README.md` and `README.zh-CN.md` stay in sync when user-facing text changes.

## Residual risk

<!-- What could still be wrong, and what would reveal it. "None" is rarely true. -->
