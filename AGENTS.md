# AGENTS.md — Working Rules for AI Agents

Scope: every AI session editing **AntigravityToClaude**. The project converts
Antigravity (`~/.gemini/antigravity/brain`) transcripts into Claude Code
(`~/.claude/projects/<slug>/<sessionId>.jsonl`) DAG sessions.

## Read first

| Need | File |
|---|---|
| Data flow, layer responsibilities | `ARCHITECTURE.md` |
| Visual and console rules | `DESIGN.md` |
| Non-negotiables, DoD | `SKILLS.md` |
| Durable decisions, gotchas | `brain/knowledge.md` |
| Current work | `brain/tasks.md` |

## Hard invariants

1. **Read-only source.** Never write, move, or delete anything under the Antigravity
   brain directory. Open transcripts with mode `"r"` only.
2. **Append-only history.** `~/.claude/history.jsonl` receives new lines only. Never
   rewrite existing entries; skip duplicates instead.
3. **Zero runtime dependencies.** Standard library only (`json`, `re`, `os`, `uuid`,
   `argparse`, `unittest`). PyInstaller is build-time only.
4. **Valid DAG.** Every `assistant` node points to its `user` parent via `parentUuid`;
   a session ends with a `last-prompt` leaf. Do not reorder or re-UUID existing nodes.
5. **Fail soft per conversation.** One bad transcript must not abort the batch; count it
   in the error column and continue.
6. **One color source.** ANSI constants live only in `src/cli.py`; never inline escape
   codes elsewhere. `NO_COLOR` support is a pending target, not current behavior.

## Layout contract

- `main.py` — entrypoint shim only.
- `src/scanner.py` — discovery, XML noise stripping, project detection.
- `src/converter.py` — DAG construction, slugify, file/history writes.
- `src/cli.py` — arguments, banner, tables, summary.
- `tests/` — `unittest`; fixtures must not touch real home directories.

One file, one responsibility. A new concern gets a new module, not a longer function.

## Commands

```bash
python main.py --list        # discover only
python main.py --dry-run     # simulate, no writes
python -m unittest discover tests
pyinstaller AntigravityToClaude.spec
```

## Definition of Done

- Tests green via `python -m unittest discover tests`.
- `--dry-run` produces no filesystem writes.
- User-facing copy stays Turkish; identifiers, logs keys, and code stay English.
- Any behavior change gets a `CHANGELOG.md` entry and a `brain/tasks.md` update.
- No document exceeds 200 lines.

## Hafıza
- Oturum başında .agents/memory/MEMORY.md indeksini oku.
