# agent-wisp

Research and documentation repository with a Claude Code setup toolkit. No runnable application — only markdown docs and shell-based config management scripts.

## Cursor Cloud specific instructions

### Overview

This is **not** a traditional application codebase. It contains:
- Research notes and architecture docs (markdown)
- A **setup toolkit** (`tools/setup-toolkit/`) that manages `~/.claude/` configuration via shell scripts and a Makefile

### Running the toolkit

The setup toolkit is the only executable component. Standard commands are documented in `tools/setup-toolkit/README.md`. Key targets:
- `make install` — installs config to `~/.claude/`
- `make doctor` — runs 15 diagnostic checks
- `make audit` — runs 18+ best-practice checks

### Known caveats

- **Linux compatibility**: `scripts/install.sh` line 25 uses macOS-specific `sed -i ''` syntax. On Linux (GNU sed), this fails. Workaround: manually run `sed -i "s|__HOME__|$HOME|g" "$HOME/.claude/settings.json"` after `settings.json` is copied, then run the remaining install steps or invoke the individual scripts directly.
- **`claude` CLI**: `make doctor` reports a failure if the `claude` CLI is not installed. This is expected in cloud environments where only `jq` and `git` are required.
- **Linting**: Shell scripts can be linted with `shellcheck tools/setup-toolkit/scripts/*.sh tools/setup-toolkit/dotclaude/hooks/*.sh`. Only info-level advisories (SC2015, SC2295) are reported.
- **No automated tests**: This repo has no test suite. Validation is done via `make doctor` and `make audit`.
