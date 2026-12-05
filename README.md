# 🚀 AntigravityToClaude

> **Open-source bridge that converts Google Antigravity conversation histories into native Anthropic Claude Code DAG sessions.**

[![Release](https://img.shields.io/badge/Release-v1.0.0-success.svg?style=flat-square&logo=github)](https://github.com/halilogia/AntigravityToClaude/releases/tag/v1.0.0)
[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg?style=flat-square)](LICENSE)
[![Python 3.9+](https://img.shields.io/badge/Python-3.9%2B%20(Zero%20Deps)-3776AB?style=flat-square&logo=python&logoColor=white)](main.py)
[![Platform](https://img.shields.io/badge/Platform-Windows%20%7C%20Linux%20%7C%20macOS-brightgreen?style=flat-square)](main.py)
[![Claude Code](https://img.shields.io/badge/Claude%20Code-DAG%20Sessions-purple?style=flat-square)](src/converter.py)

---

## Why AntigravityToClaude?

Antigravity stores conversations under `~/.gemini/antigravity/brain/<id>` as multi-step JSONL logs containing internal XML tags (`<USER_REQUEST>`, `<ADDITIONAL_METADATA>`) and tool calls.

**AntigravityToClaude** automatically scans and migrates these sessions into Claude Code:

1. **Cleans XML & System Noise:** Strips internal wrappers and converts prompts into clean text.
2. **Detects Project & Workspace Paths:** Infers the project directory from tool-call file paths and maps it to the corresponding Claude project slug.
3. **Builds Claude Code DAG Sessions:** Constructs the `uuid` / `parentUuid` message graph and `last-prompt` metadata required by Claude Code.
4. **Registers in Claude History:** Appends entries to `~/.claude/history.jsonl` so migrated sessions appear directly in `claude --resume`.
5. **Zero External Dependencies:** Runs with pure Python 3.9+ stdlib or as a standalone Windows `.exe` (`AntigravityToClaude.spec` / `Launch.exe`).

## Tech Stack

- **Language:** Python 3.9+ (standard library only — zero pip dependencies)
- **Packaging:** PyInstaller (`AntigravityToClaude.spec`) & Windows launcher (`run.bat`)
- **Testing:** `unittest` (`tests/test_migration.py`)

## Installation & Quick Start

### Option 1: From Source (Python 3.9+)

```bash
git clone https://github.com/halilogia/AntigravityToClaude.git
cd AntigravityToClaude

# Migrate all detected Antigravity conversations
python main.py

# Or on Windows, double-click:
run.bat
```

### Option 2: Standalone Windows Executable

Run the built `.exe` (`Launch.exe` or PyInstaller output) directly to scan and migrate all conversations, then resume any session in your terminal:

```bash
claude --resume
```

## CLI Usage & Flags

```bash
# List detected Antigravity conversations without migrating
python main.py --list

# Simulate migration without writing files
python main.py --dry-run

# Migrate all conversations
python main.py --all

# Migrate a specific conversation by ID
python main.py --id <CONVERSATION_ID>

# Override the target project directory
python main.py --project <PATH>

# Overwrite previously migrated sessions
python main.py --force

# Specify a custom Antigravity brain directory
python main.py --brain-dir <PATH>
```

### Running Tests

```bash
python -m unittest discover -s tests
```

## Project Structure

```text
.
├── main.py                     # CLI entrypoint
├── run.bat                     # Windows one-click launcher
├── AntigravityToClaude.spec    # PyInstaller build specification
├── src/
│   ├── cli.py                  # Argument parsing & interactive summary UI
│   ├── scanner.py              # Brain directory scanner & project path detection
│   └── converter.py            # XML cleanup, DAG builder & history.jsonl writer
├── tests/
│   └── test_migration.py       # Migration unit tests
└── LICENSE                     # GNU General Public License v3.0
```

## Documentation

| Document | Description |
| :--- | :--- |
| [ARCHITECTURE.md](ARCHITECTURE.md) | DAG conversion, slugification, and file architecture |
| [DESIGN.md](DESIGN.md) | Console design system, color & typography tokens |
| [AGENTS.md](AGENTS.md) | Agent operating rules and invariants |
| [ROADMAP.md](ROADMAP.md) | Release phases and future goals |
| [CHANGELOG.md](CHANGELOG.md) | SemVer release history |
| [KNOWLEDGE.md](KNOWLEDGE.md) | Architectural invariants, format contracts, and gotchas |
| [TASKS.md](TASKS.md) | Active sprint, quality gate, and backlog |
| [SKILLS.md](SKILLS.md) | Antigravity & Claude Code skill guide |

## License

This project is licensed under the **GNU General Public License v3.0 (GPL-3.0)** — see [LICENSE](LICENSE) for details.
