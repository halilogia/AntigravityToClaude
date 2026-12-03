# 🧠 Knowledge Base

Durable engineering knowledge for **AntigravityToClaude**: the invariants that must not
break, the format contracts of both sides, and the traps already paid for.

> Session-level decision log lives in [`brain/knowledge.md`](brain/knowledge.md).
> This file is the root-level, stable summary for contributors and agents.

---

## 1. What the tool actually does

Reads Antigravity trajectories at
`~/.gemini/antigravity/brain/<conversation-id>/.system_generated/logs/transcript.jsonl`
and writes Claude Code sessions at
`~/.claude/projects/<slug>/<sessionId>.jsonl`, then appends a matching line to
`~/.claude/history.jsonl`.

It is a one-way migration layer, not a synchronizer. There is no watcher and no daemon;
every run is a full scan plus an idempotent write pass.

---

## 2. Hard invariants

| # | Invariant | Reason |
|---|---|---|
| 1 | Antigravity brain is opened **read-only** (`"r"`). | Source history is irreplaceable. |
| 2 | `history.jsonl` is **append-only**; duplicates are filtered by `(sessionId, project)`. | Existing Claude sessions must survive. |
| 3 | An existing target `.jsonl` is skipped unless `--force`. | Imported sessions may have new Claude-side turns. |
| 4 | Every `assistant` node carries the `uuid` of its `user` parent. | Claude Code traverses the DAG by `parentUuid`. |
| 5 | The file ends with a `last-prompt` node pointing at the final leaf. | Missing leaf breaks `claude --resume`. |
| 6 | Runtime uses the Python standard library only. | One-click EXE, zero install friction. |
| 7 | ANSI escapes exist only in `src/cli.py`. | Single color source; testable output. |
| 8 | One bad conversation never aborts the batch. | Partial success beats no migration. |

---

## 3. Claude Code session contract

Each generated line is a JSON node. Node order matters.

```text
queue-operation  → session bootstrap / metadata
user             → parentUuid: null (first turn) or previous assistant uuid
assistant        → parentUuid: user uuid, content blocks + optional tool_use
user (tool_result)→ parentUuid: assistant uuid, tool_result block
...
last-prompt      → leafUuid: last assistant/user leaf, lastPrompt: final user text
```

Fields written on nodes (see `src/converter.py`):

- `sessionId` — Antigravity conversation id, reused verbatim.
- `cwd` — resolved project directory.
- `version` — `"2.1.306"` (Claude Code 2.1 compatibility target).
- `isSidechain` — marks sidechain bookkeeping nodes.
- `timestamp` — epoch milliseconds via `parse_iso_or_now()`.

### Tool mapping

| Antigravity | Claude Code |
|---|---|
| `run_command`, `bash`, `execute_command` | `Bash` (`command`) |
| `read_file`, `view_file`, `view` | `View` |
| `write_file`, `write_to_file`, `write` | `Write` |
| `edit_file`, `replace_file_content` | `Edit` |

Tool calls must be emitted as `tool_use` on the assistant node **and** answered by a
`tool_result` user node. Unpaired calls make the TUI render a dangling block.

---

## 4. Slug algorithm (exact)

`slugify_project_path()` in `src/converter.py`:

1. `os.path.normpath()` the path.
2. `C:` → `C--` (drive colon replaced by two hyphens).
3. Backslashes, slashes, and spaces → `-`.
4. Collapse repeated hyphens, preserving the leading `--`.

```text
C:\Users\Halil Emre\Desktop\GitHub\Public\LifeOS
→ C--Users-Halil-Emre-Desktop-GitHub-Public-LifeOS
```

Do not "improve" this. Claude Code matches directories by this exact string.

---

## 5. Project detection precedence

`detect_project_dir()` resolves the workspace in this order:

1. **SQLite workspace URI** from `~/.gemini/antigravity/conversation_summaries.db`,
   table `conversation_summaries`, column `workspace_uris` (`file:///...`).
2. **Transcript path frequency** — scans the first 250 lines, collects paths from
   `tool_calls.args` and `content`, and picks the dominant valid repo root.
3. **Fallback** — `~/Desktop/GitHub/Public` if it exists, else the user home.

Path extraction (`extract_path_candidates`) must keep spaces inside folder names.
Splitting on whitespace is the historical bug that sent sessions to the wrong slug.

### Title precedence

`TITLE_OVERRIDES[conversation_id]` → SQLite `title` → cleaned first prompt →
`Antigravity Session <id[:8]>`.

---

## 6. Prompt cleaning

`clean_prompt_text()` strips, in order:

- `<USER_SETTINGS_CHANGE>` blocks (closed and unclosed).
- `<ADDITIONAL_METADATA>`, `<CONTEXT_SUMMARY>`, `<SYSTEM_MESSAGE>` blocks.
- `<USER_REQUEST ...>` wrapper tags (content preserved).
- `<user_information>`, `<system_information>`, `<conversation_transcript>`,
  `<skills>`, `<guidelines>` blocks.
- Permission dumps ("Your current permission grants"), allowed/ask/denied table rows,
  terminal status logs, and tool approval messages.

If cleaning yields an empty string, the converter substitutes `"Devam et"` so the DAG
still has a valid user node.

---

## 7. Skipped vs. failed

| Status | Meaning | Batch impact |
|---|---|---|
| `converted` | File written, history appended | counted as new |
| `skipped` / `already_exists` | Target exists, `--force` absent | counted as existing |
| `skipped` / `empty_turns` | No `USER_INPUT` + model turns | counted as existing |
| `error` | Read/parse/write failure | counted, loop continues |

`scan_conversations()` additionally ignores directories with no transcript, a zero-byte
transcript, or `step_count == 0` (empty Antigravity window).

---

## 8. Environment overrides

| Variable | Effect |
|---|---|
| `ANTIGRAVITY_BRAIN_DIR` | Alternate source brain directory |
| `CLAUDE_DIR` | Alternate Claude config root (used by tests) |

Both are honored only when the path exists; otherwise the default is used.

---

## 9. Gotchas already paid for

1. **Windows code pages.** Default `cp1252`/`cp1254` crashes on Turkish characters and
   box-drawing glyphs. `sys.stdout.reconfigure(encoding="utf-8", errors="replace")` plus
   ASCII banner characters (`+`, `=`, `|`) is mandatory. Do not reintroduce `┌─┐`.
2. **Double-click window closes instantly.** `cli.py` checks `sys.stdin.isatty()` and
   waits for Enter after the run.
3. **Empty brain folders.** Antigravity creates a directory before the first message.
   Skip on `step_count == 0`, never treat it as an error.
4. **Thinking text leaking into chat.** Raw reasoning must go into `thinking` blocks,
   not plain text, or the TUI shows a wall of internal monologue.
5. **Path detection scope.** Reading the whole transcript is wasteful; 250 lines is the
   deliberate ceiling. Raising it must be benchmarked.
6. **History duplicates.** Re-running with `--force` rewrites the project file but must
   not append a second history entry for the same `(sessionId, project)`.
7. **`--dry-run` means no writes at all** — no project directory, no history line.

---

## 10. Conventions

- User-facing copy: **Turkish**. Identifiers, JSON keys, logs, code: **English**.
- Module boundaries: `scanner.py` (discover/clean/detect), `converter.py` (DAG/write),
  `cli.py` (arguments/colors/summary). New concern → new module.
- Tests use `tempfile.TemporaryDirectory()` and `CLAUDE_DIR`; never touch real home dirs.
- Any behavior change updates `CHANGELOG.md` and `TASKS.md`.
- `python -m unittest discover tests` must stay green before a release build.

---

## 11. Verification checklist

```bash
python main.py --list                 # discovery only
python main.py --dry-run              # zero filesystem writes
python -m unittest discover tests     # unit suite
pyinstaller AntigravityToClaude.spec  # release build
```

Post-migration smoke test: `claude --resume`, pick an imported session, confirm history
renders, tool blocks are paired, and no XML tags appear in user messages.

---

## 🧠 Ek Teknik Notlar ve Bilgi Tabanı

# 🧠 Engineering Knowledge & Architecture Decisions

AntigravityToClaude kalıcı mühendislik hafızası ve oturumlar arası kararlar.

---

## 🏛️ Mimari Kararlar (ADR)

### [ADR-01] Claude Code DAG Ağacı & last-prompt Zorunluluğu
- **Karar**: Claude Code, JSONL oturum dosyalarında konuşmaları doğrusal dizi yerine bir Yönlü Döngüsüz Çizge (DAG) olarak okur. İlk düğüm `parentUuid: null` olmalı ve son düğüm `last-prompt` tipiyle en son asistan düğümünü işaret etmelidir (`leafUuid`).
- **Neden**: Bu marker bulunmadığında Claude Code "No deferred tool marker found" hatası verir veya oturumu başa sarar.

### [ADR-02] Proje Slugify Standartı
- **Karar**: Claude Code proje dizinlerini `projects/<slug>` altında saklar. Sürücü iki tire (`C--`), tüm ters eğik çizgi, düz eğik çizgi ve boşluklar ise tek tire (`-`) ile temsil edilir.
- **Kanıt**: `~/.claude/projects/C--Users-Halil-Emre-Desktop-GitHub-Public-LifeOS`

### [ADR-03] UTF-8 Console Fallback (Windows cp1252 / cp1254)
- **Karar**: Windows komut satırlarında `sys.stdout.reconfigure(encoding='utf-8', errors='replace')` zorunlu kılınmıştır ve banner kutu çizimleri standart ASCII (`+---`, `|`) karakterlere uyarlanmıştır.
- **Neden**: Windows varsayılan OEM kod sayfalarında Unicode kutu karakterleri `UnicodeEncodeError` patlamasına yol açar.

### [ADR-04] Safe-Skip ve Idempotent Koruma (Yeni Sohbetleri Korumak)
- **Karar**: Bir oturum `~/.claude/projects/<slug>/<sessionId>.jsonl` altında zaten mevcutsa, program varsayılan olarak bu oturumu atlar (`already_exists`).
- **Neden**: Kullanıcı Antigravity'den aktarılan oturumu Claude Code'da açıp yeni mesajlar yazdığında, program 2. kez çalıştırılsa bile Claude Code'daki yeni konuşmalar asla ezilmez, silinmez ve eskiye dönmez. Yalnızca `--force` bayrağı ile üzerine yazılabilir.

---

## ⚠️ Tekrarlayan Tuzaklar (Gotchas)

### [GOTCHA-01] Çift Tık Konsolunun Erken Kapanması
- Windows'ta bir `.bat` veya `.exe` çift tıklandığında Python işlemi bitince pencere 0 ms içinde kapanır.
- **Çözüm**: `cli.py` içerisinde `sys.stdin.isatty()` kontrolü ile oturum bitiminde `input("Çıkmak için Enter'a basın...")` bekletilir.

### [GOTCHA-02] Boş Adımlı Trajectory Klasörleri
- Antigravity, kullanıcı henüz mesaj yazmadan yeni sohbet penceresi açtığında boş `brain/<id>` klasörü üretir.
- **Çözüm**: `scanner.py`, `step_count == 0` veya `turn_count == 0` olan oturumları tespit eder ve temiz şekilde `skipped` statüsüne alır.
