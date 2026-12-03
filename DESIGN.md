---
name: AntigravityToClaude Design System
version: 1.0.0
theme:
  mode: dark
  palette:
    canvas: "#0B0F14"
    surface: "#121A23"
    surfaceRaised: "#1A2531"
    borderSubtle: "#26333F"
    primaryAccent: "#38E8F0"
    secondaryAccent: "#C084FC"
    textMain: "#E6EDF3"
    textMuted: "#8B98A5"
    success: "#4ADE80"
    warning: "#FBBF24"
    danger: "#F87171"
typography:
  family: "Cascadia Mono, Consolas, Menlo, monospace"
  sizes:
    banner: 14
    heading: 14
    body: 13
    meta: 12
  weight:
    regular: 400
    bold: 700
  numbers: tabular-nums
  rule: "Terminal is monospaced; never rely on proportional font metrics."
spacing:
  unit: 4px
  scale: [1, 2, 3, 4, 6, 8, 10]
  columns: "80 (banner) / 90 (summary) / 120 (list)"
radii:
  sm: 4px
  md: 8px
  lg: 12px
  note: "Console output has no radii; values apply to future GUI surfaces."
---

# Design Specification — AntigravityToClaude

The product surface is a **single-window terminal console**. Its design language is
"quiet instrument panel": one cyan identity color, four semantic status colors, fixed-width
columns, and zero decoration that does not carry meaning.

## 1. Visual Atmosphere & Philosophy

- **Calm density.** The tool prints many rows fast; hierarchy comes from alignment and
  color, never from borders or emoji noise. One banner, one divider, one summary.
- **Instrument, not dashboard.** Every glyph is either data (ID, turn count, title) or a
  status tag. No spinners, no progress bars, no ASCII art beyond the 80-column banner.
- **Dark by default.** Output is read in Windows Terminal / iTerm / GNOME Terminal.
  Never assume a light background; never print raw black or white text.
- **Color is semantic, never decorative.** Cyan = identity/info, green = success,
  yellow = attention, red = failure, dim = already-done, magenta = reserved for future
  destructive confirmations.
- **Fast to scan.** The user runs this once and leaves. Success must be obvious in under
  two seconds: a green `[AKTARILDI]` column and a summary block.

## 2. Component Guidelines

### 2.1 Banner
- Exactly 80 columns, ASCII only (`+`, `=`, `|`) — no box-drawing characters that break
  on legacy Windows code pages.
- Three lines: product name, one-line promise, version.
- Cyan + bold, printed once per run, followed by one blank line.

### 2.2 Status Table
- Column order is fixed: `DURUM | OTURUM ID | TUR | BAŞLIK`.
- `OTURUM ID` is left-padded to 38 characters; `TUR` to 5. Padding is done in code,
  never with tabs.
- Header is plain text; the divider is a single `-` run of 90 characters.
- One row per conversation, no wrapping. Titles are truncated at 35 characters with a
  hard cut — never an ellipsis that shifts column width.
- Status tags are bracketed and fixed-width: `[AKTARILDI]`, `[MEVCUT]`, `[DRY-RUN]`,
  `[HATA]`.

### 2.3 Summary Block
- Separated by a 90-character `=` line, both above and below.
- Label column left-aligned, value column right-aligned by padding.
- Always four rows in the same order: new, existing, error, total scanned.
- Numbers are the only bold tokens; labels stay regular.

### 2.4 Guidance Footer
- Cyan heading, then a numbered list of exactly two commands.
- Commands are bold and copy-pasteable, never wrapped across lines.
- Ends with a blank line; when launched by double-click the process waits for Enter.

### 2.5 Error and Empty States
- Missing brain directory: single red line with the resolved absolute path, exit code 1.
- Zero conversations: single yellow warning line, exit code 0 — this is not a failure.
- Per-row errors never abort the run; they accumulate into the `Hata` counter.

### 2.6 Future GUI Surfaces
- If a windowed shell is added, it inherits the palette above unchanged (Radii and
  spacing tokens become active). The terminal remains the source of truth.

## 3. Do's & Don'ts

**Do**
- Do route every color through the constants in `src/cli.py`; never inline `\033[...]`.
- Do keep the banner at 80 columns so it survives an 80x24 terminal.
- Do preserve the exact tag words — users and tests grep for them.
- Do print resolved absolute paths so failures are diagnosable from a screenshot.
- Do keep Turkish user-facing copy consistent; code identifiers stay English.
- Do reset color with `RESET` on the same line it was opened.

**Don't**
- Don't add emoji to data rows; they break column alignment in some terminals.
- Don't introduce animation, spinners, or timed clears — output must survive piping
  to a file and CI logs.
- Don't truncate IDs, UUIDs, or file paths; only human titles may be shortened.
- Don't color text without a matching semantic meaning.
- Don't change the summary ordering or wording without a CHANGELOG entry.
- Don't add color codes outside `src/cli.py`; honoring `NO_COLOR` and non-TTY stdout is
  the next planned refinement, not current behavior.
