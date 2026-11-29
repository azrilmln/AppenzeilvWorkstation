<p align="center">
  <img src="assets/hero-banner.svg" alt="Appenzeilv Workstation — Multi-Agent Command Center" width="100%">
</p>

<p align="center">
  <img alt="Version" src="https://img.shields.io/badge/version-1.0.0-D97757?style=flat-square">
  <img alt="Platforms" src="https://img.shields.io/badge/platforms-Windows%20%7C%20macOS%20%7C%20Linux-22211E?style=flat-square">
  <img alt="License" src="https://img.shields.io/badge/license-proprietary-141413?style=flat-square">
</p>

# Appenzeilv Workstation

A sovereign, local-first desktop command center for parallel AI coding agents. Run Claude Code, OpenCode, Gemini, Codex, Antigravity, Hermes and OpenClaw in isolated Git worktrees — with a calm, warm, chat-first interface that stays out of your way.

<p align="center">
  <img src="assets/workspace-preview.svg" alt="Animated workspace preview" width="100%">
</p>

## Feature matrix

| Capability | What you get |
|---|---|
| **Chat-first workspace** | Distraction-free agent chat, starter prompts, inline reasoning and tool-call trace |
| **Adaptive agents** | Auto-detects installed CLIs; never defaults to a missing binary; engine switcher with green readiness dots |
| **Parallel worktrees** | Launch 2–3 isolated worktree sessions and monitor them side by side in Split View |
| **Inspector drawer** | Files, Changes, Artifacts, Live App and Terminal in a slim, scrollable right rail |
| **Universal attach** | Native multi-file picker, drag-and-drop and clipboard paste; images and source files become CLI context |
| **Subagents** | Live worker counter, inline popover and `Alt+J` jump to approvals |
| **Developer Studio** | Key Studio, Remote Control Builder, Agent Matrix and user sandbox (developer license only) |
| **Security** | Ed25519 machine-bound licensing, local loopback OAuth, strict CSP, Electron fuses, V8 bytecode protection |
| **Privacy** | No analytics, no telemetry, no auto-update calls |

## 1-Click GitHub activation

1. Launch Appenzeilv Workstation.
2. Click **Continue with GitHub**. Your browser opens the OAuth flow; the app starts a temporary `127.0.0.1` loopback callback.
3. Approve in GitHub. The signed, machine-bound license is returned straight to the running app and the window comes to the foreground.

Air-gapped? Expand **Or activate with an offline Access Key** and paste an `APZ-PUB-…` or `APZ-DEV-…` key. The `appenzeilv://auth?token=…` deep link remains supported as a fallback.

## Download & install

Get installers from the [latest release](https://github.com/azrilmln/AppenzeilvWorkstation/releases/latest).

### Windows
Run `Appenzeilv Workstation-*-Windows-x64.exe`. On SmartScreen, choose **More info → Run anyway** (v1.0 is unsigned).

### macOS
Download the `.dmg` matching your chip: **arm64** for Apple Silicon, **x64** for Intel. After copying to `/Applications`, clear the quarantine flag:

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

The workstation runs fully locally. The only optional network request is a short-lived fetch of the public `control.json` policy, which falls back to a cached copy offline. Source code is private; this repository contains only releases and public policy.
