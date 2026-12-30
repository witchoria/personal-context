# Personal Context

Victoria Siemer's personal context for AI agents: curated markdown about who she is, how she writes, and how she likes to work, served to agents through [MCP](https://modelcontextprotocol.io/) with [FastMCP](https://gofastmcp.com/) or read from a shell with a small CLI.

It exists for three jobs:

- **Writing in her voice.** One core voice with two tones, playful and professional, and a guide to when to use each.
- **Writing docs the way she tells stories.** Story structure and editing principles learned from how she corrects drafts.
- **An executive assistant.** Private context that lets her Slack assistant track what she's managing, what's blocked, and what she owes.

Built on [Aaron Roy's personal-context](https://github.com/amr05008/personal-context). More on the thinking behind it [here](https://aaronroy.com/giving-agents-personal-context/).

## How it works

```
context/*.md  →  FastMCP server  →  MCP  →  Claude Code (or any MCP client)
             ↘ personal-context CLI → any shell-capable agent
```

### The context files

Public (committed):

| File | What it captures |
|------|-----------------|
| `identity.md` | Background, links, career arc, Witchoria, values |
| `expertise.md` | Design craft, prototyping, customer signal, product strategy, go-to-market, discovery, 0 to 1, leadership, creator economy, AI |
| `opinions.md` | Stances on product decisions, teams, AI-era leadership, research, the creator economy |
| `projects.md` | Manychat for Brands |
| `writing-style.md` | Core voice, the two tones, editing principles, annotated examples |
| `communication.md` | Docs, asks, collaboration |
| `working-with-agents.md` | How agents should work with her, approvals, evidence, what done means |

Private (gitignored, on her machine only):

| File | What it captures |
|------|-----------------|
| `private.md` | Role, team, goals, product strategy, where work lives, how the Slack assistant works |
| `work-reference.md` | Current priorities and to-dos |
| `work-voice.md` | Work chat, team post, and partner registers |

Each file has YAML frontmatter with `last_updated` and `source_refs`.

## Setup (Windows, PowerShell)

From the repo root:

```powershell
python -m venv .venv
.venv\Scripts\python -m pip install -e ".[dev]"
.venv\Scripts\personal-context list
```

(With [uv](https://docs.astral.sh/uv/) installed, `uv sync --extra dev` does the same.)

The install is editable, so the CLI always reads the live `context/` folder in this clone.

### Connect to Claude Code

The MCP server runs locally. Claude Code starts it on your machine, and it only reads markdown files from disk. Register it once for every project:

```powershell
claude mcp add --scope user personal-context -- "C:\Users\Victoria Seimer\Documents\Manychat Dev\Victoria Personal Context\.venv\Scripts\python.exe" "C:\Users\Victoria Seimer\Documents\Manychat Dev\Victoria Personal Context\server.py"
```

Restart Claude Code. `claude mcp list` should show `personal-context` as connected.

### Make it automatic

Add this to your global `CLAUDE.md` (`C:\Users\Victoria Seimer\.claude\CLAUDE.md`):

```markdown
## Personal Context (MCP)

Before drafting anything in my voice (Slack, docs, decks, email, posts, bios), call `get_writing_style` from the `personal-context` MCP server, with `kind` set to `work` for work writing. For tasks that need broader context, use `get_all_context`.

At the start of a working session, read `working-with-agents.md` from the same server (`context://working-with-agents.md`) and follow it.
```

## MCP tools

| Tool/Resource | What it does |
|--------------|-------------|
| `get_writing_style(kind)` | No kind: `writing-style.md`. `kind="work"`: `writing-style.md` plus `work-voice.md` when present. |
| `get_all_context()` | Every `context/*.md` as a dict, private files included when present |
| `context://{filename}` | One file by name |

## CLI

The CLI is standard library only and reads markdown from disk. No network, no credentials.

```powershell
personal-context list
personal-context get writing-style
personal-context get identity projects
personal-context get --all
personal-context get --all --include-private
personal-context get work-voice --include-private
```

`list` and `get --all` return only the seven public files unless you pass `--include-private`. Names work with or without `.md`. Point it at another folder with `--context-dir` or the `PERSONAL_CONTEXT_DIR` environment variable.

## Updating the context

The files are curated by hand, with agents helping.

1. Edit the `context/*.md` file and set `last_updated`. Add new `source_refs`.
2. Re-read the whole file for anything that shouldn't be public.
3. Check the other files for contradictions. They're served together.
4. Commit only after review.

When an agent's draft misses her voice, the correction becomes a new line in **Editing principles** in `writing-style.md`. That's how the style guide improves.

## Public and private

- **Write as if public.** Whether this repo will be published is undecided.
- **Private sources** (Slack samples, Notion case studies, voice analyses) live in `sources/private/`. Portfolio captures live in `sources/portfolio/`. Both are gitignored. Reference them in `source_refs` by opaque name.
- **Private served context** goes in the gitignored files listed above. Never put example or placeholder versions in `context/`: the server serves every `.md` there as real context.
- **Never commit** work-internal detail, quotes from private sources, financial specifics, or account numbers.

## Testing whether the voice works

`evals/voice_eval.py` checks whether the context makes drafts sound like her, using writing she really sent. Put each case in `evals/cases/` (gitignored) as markdown with `situation` and `register` frontmatter, then run:

```powershell
.venv\Scripts\python -m evals.voice_eval --reps 3
```

A model drafts each message from a neutral brief once per set of context files. A second model judges blind, picking the real message and ranking the drafts by closeness to her voice. Results land in `evals/out/` (gitignored). Use cases the context files were not built from.

## Bootstrapping from existing writing (optional)

`scripts/ingest.py` turns a folder of markdown posts with frontmatter (`title`, `pubDate`) into draft excerpts in `drafts/` (gitignored) to curate from.

## Running tests

```powershell
.venv\Scripts\python -m pytest -v
```
