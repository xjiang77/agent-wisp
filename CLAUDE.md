# CLAUDE.md

## Project Overview

Agent-WISP is a research and knowledge base repository for AI agent systems architecture. It contains documentation, architectural analyses, and design diagrams for multiple AI agent projects. This is **not** a software project — there is no source code, build system, or tests.

## Repository Structure

```
research/
├── deepdive/          # In-depth learning materials and guides
│   ├── moltbot/       # Moltbot learning guide
│   └── opencode/      # OpenCode architecture deepdive, roadmap, key files
└── slipbox/           # Reference snapshots and analysis documents
    ├── agentstudio/   # AgentStudio architecture analysis
    ├── claude-agent-sdk/  # Claude Agent SDK docs, diagrams, presentations
    ├── cwork-core/    # Cwork-core code reviews
    ├── moltbot/       # Clawdbot/Moltbot architecture (largest section)
    └── opencode/      # OpenCode project analysis
```

- `deepdive/` — structured learning materials for understanding a project in depth
- `slipbox/` — reference snapshots, architecture analyses, and diagram artifacts

## Content Types

- **Markdown (.md)** — primary documentation format
- **DrawIO (.drawio)** — architecture and flow diagrams
- **PDF / PPTX** — developer guides and presentations (e.g., Claude Agent SDK)

## Commit Conventions

- Use **Chinese** commit messages following **Conventional Commits** format
- Template: `<type>(<scope>): <description>`
- Types: `feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `build`, `ci`, `chore`, `revert`
- Scopes: module/directory/file name (e.g., `research`, `architecture`, `data-models`)
- Use present tense (添加/修复), lowercase first character, no trailing period
- See `.gitmessage` for full template and examples

## Build / Test / Lint

No build, test, or lint commands — this is a documentation-only repository.

## Key Files

- `.gitmessage` — commit message template (Chinese Conventional Commits)
- `.gitignore` — ignores `source/`, `research/source/`, `.DS_Store`
- `README.md` — project readme

## Working Guidelines

- Keep markdown line lengths reasonable (<=80 chars for prose where practical)
- Architecture diagrams use DrawIO format; keep `.drawio` files alongside related markdown
- Files under `source/` and `research/source/` are gitignored — use those directories for raw/working materials that should not be committed
