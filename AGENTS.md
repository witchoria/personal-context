# AGENTS.md

Victoria Siemer's personal context: curated markdown about who she is, how she writes and how she likes to work, plus a small amount of code that serves it to agents. The markdown in `context/` is the product. The code exists only to hand it over.

Write as if this repo is public. Whether it will be published isn't decided yet, so read the public/private rule below before you write anything.

## Where things are

| Path | What it is |
|---|---|
| `context/identity.md` | Background, links, career arc, Witchoria, values |
| `context/expertise.md` | What she knows well |
| `context/opinions.md` | Stances on product, teams, AI and the creator economy |
| `context/projects.md` | Current work (Manychat for Brands) |
| `context/writing-style.md` | Her voice: one core, a playful and a professional tone, when to use each, editing principles, annotated examples |
| `context/communication.md` | Docs, asks and collaboration |
| `context/working-with-agents.md` | How agents should work with her, what needs her approval, what done means |
| `server.py` | FastMCP server: `get_writing_style(kind)`, `get_all_context()` |
| `personal_context/cli.py` | The same files from a shell: `personal-context get <name>` |
| `evals/voice_eval.py` | Blind check of whether a guide makes drafts sound like her |

To use the context rather than change it: read the files directly, or call the MCP tools or the CLI. Before drafting anything in her voice, read the style guide for that kind of writing first (`get_writing_style`, with `kind` set to `work` for work writing).

## Public and private

- **Public files** are the seven above. Nothing else gets committed.
- **Private files** live in `context/` on her machine and are gitignored:
  - `private.md`: her role, team, goals, product strategy, where work lives, and how her Slack assistant should work.
  - `work-reference.md`: her current priorities and to-dos. Changes often.
  - `work-voice.md`: her work chat and partner registers.
- **Those files are often missing**, for example in a cloud session or a fresh clone. If one is missing, say so and carry on without it; if it was the work voice, say the draft was written without it. Do not recreate it, guess its contents, or put a placeholder in `context/`: the server serves every `context/*.md` as real context.
- **Never commit:** work-internal information (Manychat plans, people, strategy, customers and partners), quotes from private sources, financial specifics, or account numbers. If you are unsure whether something is public, leave it out and ask.
- **`source_refs` filenames are committed** even when the source is not. Give private sources opaque names such as `private/work-plan-1.md`.
- **Gitignored reference material:** `sources/private/` (her writing samples and voice analyses), `sources/portfolio/` (portfolio captures), and `sources/reference/aaron/` (the original repo this was adapted from). Read them for context; never quote them into public files.

## Changing a context file

1. Edit the file and set `last_updated` in its frontmatter. Add new `source_refs`.
2. Re-read the whole file, not just your change, against the rule above. Paraphrase a risky detail rather than deleting the point it supports.
3. Check the other context files for contradictions: they are served together.
4. Follow her rules: no em dashes, no contrast statements, Oxford commas, never drop text she wrote.
5. Stage files by name and check `git status` before you commit. Ask her before committing.

## Learning her style

When she corrects a draft, work out the pattern behind the correction and add it to **Editing principles** in `context/writing-style.md`, in a line or two with an example. That list is how her taste gets written down. Rules bend with context, so note where a rule applies.

Her current priorities and to-dos live in `context/work-reference.md`. Update it when they change, and remove items once they're done.

## Changing code

- Keep it small. The CLI is standard library only. Add a tool, a file or a dependency only when a real use has asked for it.
- Run the tests (PowerShell, from the repo root):
  ```powershell
  .venv\Scripts\python -m pytest -v
  ```
  If `.venv` doesn't exist yet: `python -m venv .venv` then `.venv\Scripts\python -m pip install -e ".[dev]"`.
- If you change what the server or the CLI returns, update `README.md` in the same commit.

## Session logs

This repo keeps none (see `context/working-with-agents.md`). `.claude/sessions` is gitignored so one is never committed by accident.

- **A decision or lesson that should outlast the session goes in this file, `README.md`, or the context file it's about.**
- **What changed, why, and what is left goes in the pull request description.**
