# 📋 Tasks

Working checklist for **AntigravityToClaude**. Mirrors [`ROADMAP.md`](ROADMAP.md) and the
session log in [`brain/tasks.md`](brain/tasks.md); this root file is the canonical list.

**Status:** v1.2.0 shipped — native DAG tool pairs, `ai-title` nodes, SQLite metadata.
**Next up:** v1.1.0 scope was superseded by the v1.2.0 format work; remaining items below
are re-sequenced against the actual codebase.

---

## 🚀 Active Sprint — v1.3.0 (format hardening)

- [x] Pair `tool_use` / `tool_result` nodes per Claude Code 2.1 convention.
- [x] Map `run_command` → `Bash`, `view_file` → `View`, `write_file` → `Write`,
      `edit_file` → `Edit`.
- [x] Emit `ai-title` node per session for the resume picker.
- [x] Import titles, timestamps, and laptop workspace URIs from
      `conversation_summaries.db`.
- [x] Isolate reasoning into `thinking` blocks instead of plain text.
- [x] Fix spaced Windows paths in `detect_project_dir` (`Halil Emre` case).
- [ ] Add regression tests for tool mapping and `ai-title` emission.
- [ ] Add regression test for spaced-path project detection.
- [ ] Honor `NO_COLOR` and non-TTY stdout in `src/cli.py` (currently planned, not coded).
- [ ] Cover `--dry-run` with an assertion that no files or history lines are written.
- [ ] Document the exact `queue-operation` / `isSidechain` node shape in `ARCHITECTURE.md`.

---

## 🧪 Quality Gate (every release)

- [ ] `python -m unittest discover tests` is green.
- [ ] `python main.py --list` shows every expected conversation with a resolved project.
- [ ] `python main.py --dry-run` produces zero writes (spot-check `~/.claude`).
- [ ] Real migration smoke test: `claude --resume <id>` restores an imported session.
- [ ] Imported session renders paired tool blocks, no XML tags, no permission dumps.
- [ ] Re-running without `--force` reports `[MEVCUT]`, not duplicates.
- [ ] `pyinstaller AntigravityToClaude.spec` builds a working standalone EXE.
- [ ] Every Core Doc stays under 200 lines.

---

## ⏳ Backlog — v1.4.0 / v2.0.0

- [ ] Reverse converter: Claude Code JSONL → Antigravity brain format.
- [ ] ChatGPT Web / OpenAI Codex session export bridge.
- [ ] Optional `--concurrency` worker pool for large batches.
- [ ] Local dashboard (read-only) to inspect detected projects before writing.
- [ ] Universal Agent Transcript Standard (UATS) adapter layer.
- [ ] Semantic session summaries and cross-session keyword search.
- [ ] Cross-session dependency graph for touched files and tools.

---

## ✅ Completed

### v1.2.0 — Claude Code 2.1 native format
- [x] Native tool call/result pairing (`Bash`, `View`, `Write`, `Edit`).
- [x] `ai-title` metadata nodes.
- [x] SQLite-backed titles, dates, and workspace mappings.
- [x] Clean prompt pipeline: permission tables, status logs, and XML leakage removed.
- [x] Thinking isolation into `thinking` blocks.

### v1.1.0 — Resume compatibility
- [x] `sessionId`, `cwd`, `version` (`2.1.306`), `isSidechain`, `queue-operation`.
- [x] `claude --resume <id>` verified end to end.

### v1.0.0 — MVP
- [x] `brain/` discovery engine (`scanner.py`).
- [x] XML/system noise cleaner (`clean_prompt_text`).
- [x] Tool-path project detection (`detect_project_dir`).
- [x] DAG construction with `uuid` / `parentUuid` / `last-prompt`.
- [x] Claude slug algorithm (`slugify_project_path`).
- [x] `~/.claude/history.jsonl` registration.
- [x] Interactive console UI (`cli.py`, `run.bat`) with double-click pause.
- [x] PyInstaller standalone `AntigravityToClaude.exe`.
- [x] Unit tests (`tests/test_migration.py`).
- [x] Windows UTF-8 OEM terminal compatibility.
- [x] Batch migration of 114+ Antigravity conversations.
- [x] Core Docs scaffold (README, ARCHITECTURE, ROADMAP, CHANGELOG, DESIGN, SKILLS,
      AGENTS, KNOWLEDGE, TASKS).

---

## 📌 Definition of Done

A task is done only when all of the following are true:

1. Code lives in the owning module (`scanner` / `converter` / `cli`), not a grab-bag file.
2. Standard library only; no new runtime dependency.
3. Tests cover the behavior or an explicit note says why a test is impractical.
4. `--dry-run` semantics preserved (no writes).
5. `CHANGELOG.md` entry added for user-visible behavior.
6. This file and `brain/tasks.md` updated in the same change.

---

## 🔁 Update Protocol

- Move finished items to **Completed** with the version they shipped in.
- Keep the active sprint to five open items or fewer.
- Backlog items stay one line; promote to the sprint only when scoped.
- Never record a task as complete without a command output or file diff as evidence.

## 📋 Ek Görevler (Önceki Notlardan)

- [ ] GitHub Public Repository oluşturulması ve kodların push edilmesi.
- [ ] Claude Code -> Antigravity ters yönlü dönüştürücü.
- [ ] ChatGPT Web JSON export köprüsü.
- [ ] Toplu aktarım için `--concurrency` çoklu iş parçacığı opsiyonu.
- [ ] Electron / WebView tabanlı ultra hafif yerel masaüstü GUI arayüzü.

## ✅ Tamamlanan Arşiv Maddeleri

- [x] Antigravity `brain/` tarama ve analiz motoru (`scanner.py`).
- [x] Claude Code DAG format dönüştürücüsü ve slugify mantığı (`converter.py`).
- [x] Standalone PyInstaller derlemesi (`AntigravityToClaude.exe`).
- [x] Downloads dizinine tek tıkla çalışacak exe kopyalaması.
- [x] 114+ Antigravity sohbetinin tek seferde %100 başarıyla Claude Code'a aktarılması.
- [x] Core Docs (8 Çekirdek Belge) kurulumu.
- [x] İlk sürüm prototipi ve LifeOS doğrulaması.
- [x] Terminal ekran görüntüsü çekimi ve Claude Code resume testi.
- [x] Otomatik çalışma alanı (workspace) frekans tespit algoritması.
- [x] Windows UTF-8 OEM terminal kodlama uyumluluğu.
