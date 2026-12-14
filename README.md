# second-brain

A personal knowledge base kept as Markdown, plus the tooling around it: Claude
Code plugins, dotfiles, plans and a small docs website. An LLM agent writes and
maintains the wiki from source documents; the owner curates the sources and
asks the questions. It is shared as a working example of that setup, not as a
product. The agent rules are in `AGENTS.md` (identical to `CLAUDE.md`), and the
vocabulary is in `CONTEXT.md`.

## Layout

| Path              | What it holds                                                             |
| ----------------- | ------------------------------------------------------------------------- |
| `wiki/`           | LLM-written Markdown pages; `wiki/index.md` catalogues them               |
| `raw/`            | Source documents the wiki is built from; read-only, never edited          |
| `log.md`          | Append-only log of ingest, query and lint operations                      |
| `docs/`           | Architecture decision records (`adr/`) and agent conventions (`agents/`)  |
| `plans/`          | Numbered implementation plans; `plans/README.md` tracks status            |
| `plugins/`        | Claude Code plugins `diagrams`, `plans` and `decisions`, plus `DESIGN.md` |
| `artifacts/`      | Generated HTML pages from those plugins, one folder per type              |
| `dotfiles/`       | chezmoi source directory mirroring `$HOME` (currently a tmux config only) |
| `site/`           | Fumadocs and Next.js website that displays `wiki/` and `raw/`             |
| `tools/`          | `check-plugins.sh`, which validates the plugin manifests and marketplace  |
| `.claude/`        | Project slash commands (`ingest`, `lint`) and skills                      |
| `.claude-plugin/` | Marketplace manifest listing the three plugins                            |
| `.scratch/`       | Local Markdown issue tracker and research notes                           |

## Requirements

- [Bun](https://bun.sh) (lockfiles are `bun.lock`; tested with 1.3.14)
- Python 3 and bash, for `tools/check-plugins.sh`

No `engines` field is set in any `package.json`.

## Install

```sh
git clone https://github.com/jorden-parker/second-brain.git
cd second-brain
bun install
cd site && bun install
```

## Run

The site reads `../wiki` and `../raw`:

```sh
cd site
bun run dev      # local preview, page edits show up automatically
bun run build    # production build
bun run start    # serve the build on 127.0.0.1
```

Plugins install from this repo as a Claude Code marketplace:

```
/plugin marketplace add <path to this clone>
/plugin install diagrams@second-brain
```

## Usage

- Add a source to `raw/`, then run `/ingest <path-or-url>` in Claude Code. The
  agent files a summary page in `wiki/`, updates `wiki/index.md` and appends to
  `log.md`.
- Ask questions against the wiki; durable answers can be filed as pages.
- Run `/lint` to health-check the wiki for contradictions, orphans and gaps.
- The site shows a table of contents of every page, the docs, and a config
  editor for files under `dotfiles/`.

## Development

```sh
bun run verify                 # site typecheck, site tests, plugin checks, hook tests
cd site && bun run typecheck
cd site && bun test
bash tools/check-plugins.sh
```

A pre-commit hook runs prettier and the plugin checks.
