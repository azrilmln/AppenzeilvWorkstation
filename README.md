# Appenzeilv Workstation

**Sovereign AI engineering workstation. Local-first. Zero telemetry. Built for serious multi-agent work.**

Appenzeilv Workstation is a cross-platform desktop environment for running parallel Claude Code and compatible AI-agent sessions against isolated Git worktrees. It combines a warm, focused macOS-inspired interface with developer-grade controls: live artifacts, MCP connectors, Git diffs, embedded terminals, live app previews and adaptive multi-agent orchestration.

## Feature matrix

| Capability | What you get |
|---|---|
| Multi-session worktrees | Run parallel agents in isolated Git worktrees; Split View monitors two side by side |
| Adaptive agents | Claude Code, OpenCode, Codex, Gemini, Antigravity, Hermes, OpenClaw and custom CLIs |
| Composer | `@file` search, `/` workflows, permission-mode cycle, reasoning effort, queued prompts, pinned context, snippets, `@errors` |
| Inspector | Changes (diff, stage/unstage, sync/push), Files tree, Artifacts preview, Live App, MCP connectors, rules sync |
| Developer suite | Key Studio, remote control manifest builder, agent/gateway matrix, user sandbox |
| Security | Ed25519 machine-bound licensing, V8 bytecode sidecars, strict CSP, fused Electron binary, workspace command guard |

## 1-Click GitHub activation

1. Launch Appenzeilv Workstation.
2. Click **Continue with GitHub** and authorize in your browser.
3. The signed license is machine-bound to this computer and stored encrypted locally.

Air-gapped? Expand **Or activate with an offline Access Key** and paste an `APZ-PUB-…` or `APZ-DEV-…` key instead.

## Installation

Download the installer for your OS from the [latest release](https://github.com/azrilmln/AppenzeilvWorkstation/releases/latest).

### Windows
Run `Appenzeilv Workstation-*-Windows-x64.exe`. If Windows SmartScreen warns, choose **More info → Run anyway** (the v1.0 release is unsigned).

### macOS
Download the matching `.dmg`: **arm64** for Apple Silicon, **x64** for Intel. After copying to `/Applications`, remove the quarantine flag for the unsigned v1.0 release:

```bash
xattr -cr "/Applications/Appenzeilv Workstation.app"
```

### Linux
AppImage:

```bash
chmod +x Appenzeilv-Workstation-*.AppImage
./Appenzeilv-Workstation-*.AppImage
```

Debian:

```bash
sudo dpkg -i Appenzeilv-Workstation-*.deb
```

## Privacy

No accounts required for local use, no analytics, no auto-update checks. The only optional network request is a short-lived fetch of the public `control.json` policy; it falls back to a cached copy offline.

`control.json` in this repository is the public policy manifest. Application source is private.
