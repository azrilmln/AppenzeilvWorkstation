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

## Built for momentum

<div>
  <div style="display:grid; grid-template-columns:repeat(auto-fit,minmax(260px,1fr)); gap:12px;">
    <div style="border:1px solid #2F2E2A; border-radius:14px; padding:16px; background:#191918;"><b style="color:#D97757;">Chat-first canvas</b><br>Distraction-free agent chat, starter prompts, inline reasoning and tool-call trace.</div>
    <div style="border:1px solid #2F2E2A; border-radius:14px; padding:16px; background:#191918;"><b style="color:#D97757;">Adaptive engines</b><br>Auto-detects installed CLIs. Never defaults to a missing binary; Ready / Not installed at a glance.</div>
    <div style="border:1px solid #2F2E2A; border-radius:14px; padding:16px; background:#191918;"><b style="color:#D97757;">Parallel worktrees</b><br>Launch isolated worktree sessions and monitor them side by side in Split View.</div>
    <div style="border:1px solid #2F2E2A; border-radius:14px; padding:16px; background:#191918;"><b style="color:#D97757;">Slim inspector</b><br>Files, Changes, Live App and Terminal in a scrollable right rail, collapsed by default.</div>
    <div style="border:1px solid #2F2E2A; border-radius:14px; padding:16px; background:#191918;"><b style="color:#D97757;">Universal attach</b><br>Native multi-file picker, drag-and-drop and clipboard paste for any file or image.</div>
    <div style="border:1px solid #2F2E2A; border-radius:14px; padding:16px; background:#191918;"><b style="color:#D97757;">Live subagents</b><br>Worker counter, detail popover and <code>Alt+J</code> jump to the next approval.</div>
    <div style="border:1px solid #2F2E2A; border-radius:14px; padding:16px; background:#191918;"><b style="color:#D97757;">Developer Studio</b><br>Key Studio, Remote Control Builder and Agent Matrix for developer-licensed users.</div>
    <div style="border:1px solid #2F2E2A; border-radius:14px; padding:16px; background:#191918;"><b style="color:#D97757;">Sovereign security</b><br>Ed25519 machine-bound licensing, loopback OAuth, fuses and V8 bytecode protection.</div>
    <div style="border:1px solid #2F2E2A; border-radius:14px; padding:16px; background:#191918;"><b style="color:#D97757;">Zero telemetry</b><br>No analytics, no tracking, no auto-update calls. Your code stays on your machine.</div>
  </div>
</div>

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

### First-Launch OS Verification

Every release ships a `SHA256SUMS.txt` alongside the installers and `latest*.yml` / `.blockmap` files. Verify your download before opening it:

```bash
# Windows (PowerShell)
Get-FileHash .\Appenzeilv-Workstation-*.exe -Algorithm SHA256
# macOS / Linux
shasum -a 256 Appenzeilv-Workstation-*
```

Compare the printed hash with the matching line in `SHA256SUMS.txt`. This is an independently signed indie release, so your OS may show a one-time prompt:

- **Windows SmartScreen:** *More info → Run anyway*.
- **macOS Gatekeeper:** right-click the app → **Open**, or clear the quarantine attribute:
  ```bash
  xattr -cr "/Applications/Appenzeilv Workstation.app"
  ```
- **Linux:** mark the AppImage executable (`chmod +x`) before launching.

No account, telemetry, or background service is required to complete first launch.

## Privacy

The workstation runs fully locally. The only optional network request is a short-lived fetch of the public `control.json` policy, which falls back to a cached copy offline. Source code is private; this repository contains only releases and public policy.
