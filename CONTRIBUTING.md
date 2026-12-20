# Contributing

Bug reports, fixes and documentation improvements are welcome. For security problems, follow
[SECURITY.md](SECURITY.md) instead of opening an issue.

## Generated files

The skills, rules and `AGENTS.md` / `GEMINI.md` blocks are generated from one source, so do not edit those copies.
Your change would be overwritten. Edit the source instead:

- guidance text: `build_content.py`
- hook and maintenance scripts: `core/scripts/`

Then regenerate and check:

```
python3 build_content.py           # rewrite generated files
python3 build_content.py --check   # fails if any file is out of date
```

Commit the regenerated files together with the source change.

## Pull requests

1. Create a branch from `main`.
2. Keep to one change per pull request.
3. Make sure `python3 build_content.py --check` passes.
4. Say what changed, why, and which tool you tested it with.

The scripts use only the Python standard library so they can be copied into projects as they are. Please do not add
dependencies.
