# Appenzeilv Workstation

**Sovereign, local-first desktop command center for parallel AI coding agents.** v1.0.0

Appenzeilv Workstation is a frameless desktop app that lets you run multiple AI coding agents in parallel on the same project — each in its own isolated Git worktree — with a calm, eye-comfort interface, live streaming, and built-in workspace safety. Your code stays on your machine; your keys stay with your provider.

## Download

[Download Appenzeilv](https://azrilmln.github.io/Azril-Maulana/#appenzeilv) · [Azril Maulana — Portfolio](https://azrilmln.github.io/Azril-Maulana/)

**Direct releases:** https://github.com/azrilmln/AppenzeilvWorkstation/releases/latest

- **Windows** — installer `.exe`
- **macOS** — `.dmg` (Apple Silicon arm64 + Intel x64)
- **Linux** — `.AppImage` or `.deb`

Every release ships a `SHA256SUMS.txt`. Verify integrity before installing:

```bash
# Windows (PowerShell)
Get-FileHash .\Appenzeilv-Workstation-Setup.exe -Algorithm SHA256
# macOS / Linux
shasum -a 256 Appenzeilv-Workstation.dmg
# or
sha256sum Appenzeilv-Workstation.AppImage
```

The printed hash must match the matching line in `SHA256SUMS.txt`. If it doesn't, re-download — do not install.

## Supported AI coding agents

- **OpenCode Agent Assistant** — default, with **1-click auto-setup** (installs in one click if missing, no terminal or restart)
- **Claude Agent Assistant**
- **Gemini Agent Assistant**
- **Codex Agent Assistant**
- **Antigravity Agent Assistant**
- **Hermes Agent Assistant**
- **OpenClaw Agent Assistant**

Switch Agent Assistant any time from the bottom-right composer agent switcher. The top titlebar shows a read-only status badge with a ready/not-installed dot and the full agent name.

No CLI agent is bundled; agents are discovered on your device. Agents authenticate with your own provider accounts/credentials.

## Core features

### Parallel agents + Git worktrees
- Run many sessions at once on a single project; each session works in its own **isolated Git worktree**.
- **Split View** to compare sessions side by side.
- Workspace + per-session **Checkpoints** to snapshot and restore.
- Rebase/squash helpers and a full diff viewer in the Inspector.
- Revert a turn's changes with one click.

### Chat composer
- **Upward-expanding** composer (grows with your prompt, capped, then scrolls).
- **@file mentions** with fuzzy workspace file search and drag-drop attach.
- **/commands** (plan, fix, test, review, explain, clear, compact, …).
- **Execution Modes**: **Planning** / **Fast** / **Ask**.
- Reasoning **effort** control.
- **Live Pause (Alt+P)**, **Resume**, and **Stop (Esc)** while an agent is running.

### Dynamic model discovery + FREE badges
- **Full dynamic model discovery** for the active agent — live list from your installation with **smart caching** and one-click **Refresh**.
- **Searchable** upward Model popover.
- **Crisp emerald `FREE` badge** on free-tier, zero-cost, and local models (models ending in `-free` / `:free`, zero-cost presets, known free models, `ollama/*` local models).
- Always-available **custom model ID** input.
- Auto/default plus agent-specific presets when offline.

### Smooth streaming responses
- **Typewriter text-by-text streaming**: smooth character-by-character reveal while the assistant responds, with **adaptive catch-up speed** so long replies never lag.
- Subtle **warm terracotta typing cursor** at the active tip.
- Instantly reveals the full final text the moment a run finishes, is canceled, or errors.
- Live reasoning, tool steps, task progress, and modified-files cards.

### Interactive first-launch tutorial
- Clean, skippable, step-by-step interactive spotlight/glass walkthrough on first launch.
- Re-open anytime with the **? Tutorial** button in the bottom-left sidebar or in Settings.
- Covers 1-click setup, creating sessions, opening folders, switching agents, models & FREE tags, execution modes, `@file` / `/commands`, Pause/Stop, and the Right Inspector.

### Frameless UI · Warm Graphite Dusk
- **Frameless single-control Titlebar** with custom window controls; frameless drag region.
- **Warm Graphite Dusk** eye-comfort palette: `#161618` / `#1C1C1F` backgrounds, `#D97757` warm terracotta accent.
- **3-tab Right Inspector**: **Changes**, **Files**, **Terminal**.
- **Workspace Guard** (on by default) to protect your workspace and block destructive commands.
- Clear beginner-friendly tooltips on every button (title + aria-label + hover hint + keyboard shortcut).

### Cross-platform
- **Windows, macOS, Linux** builds.

## Getting started

1. **Install** Appenzeilv Workstation for your platform.
2. **Open a folder** (your project) or create a new one.
3. **Pick an Agent Assistant** in the composer. If no CLI agent is found, use **1-click OpenCode setup**.
4. **Start chatting.** Your prompt streams back as a clean conversation with live reasoning and tool steps.

A quick interactive **Tutorial** opens on first launch; re-open it anytime.

## Keyboard shortcuts

| Shortcut | Action |
| --- | --- |
| `Enter` | Send prompt |
| `Shift+Enter` | New line in composer |
| `Alt+P` | Pause / Resume agent |
| `Esc` | Stop agent |
| `Ctrl/Cmd+K` | Command palette |
| `@` | File mention |
| `/` | Slash commands |
| `? Tutorial` | Open interactive beginner tutorial |

## Building from source

Requires **Node ≥ 22.14** and **pnpm ≥ 8**.

```bash
pnpm install
pnpm run build:frontend
pnpm run build:main
pnpm exec electron-builder --win --dir   # or --mac / --linux
```

Dev mode: `pnpm dev`. Lint: `pnpm lint`. Typecheck: `pnpm typecheck`. Tests: `pnpm exec vitest run` (main) / `pnpm test` (e2e).

## License

Proprietary / All Rights Reserved. See `LICENSE` for details. Official compiled binaries are free to download and use for personal or commercial work, but redistribution, reverse engineering, decompilation, or unauthorized copying of source or binaries is prohibited without written permission. Third-party open-source notices are preserved in `NOTICES`.
