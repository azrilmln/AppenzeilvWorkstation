# Appenzeilv Workstation

A sovereign, local-first desktop AI engineering workstation for Windows, macOS and Linux.

## Installation

Download the installer for your platform from the [latest release](https://github.com/azrilmln/AppenzeilvWorkstation/releases/latest):

- **Windows:** `Appenzeilv Workstation-*-Windows-x64.exe`
- **macOS:** `Appenzeilv Workstation-*-macOS-universal.dmg`
- **Linux:** `.AppImage` or `.deb`

## Activation

Appenzeilv Workstation is licensed with offline Ed25519 keys bound to your machine.

1. Launch the app. The activation screen appears.
2. Paste your `APZ-PUB-…` (public user) or `APZ-DEV-…` (developer) key.
3. Click **Activate Workstation**. Verification is entirely local — no account or network connection is required.

Keys are tied to the hardware fingerprint of the activating machine and can be revoked remotely through the signed `control.json` policy.

## Privacy

The workstation does not phone home. Auto-updates, analytics consent prompts and external community integrations are disabled. The only optional network call is a non-blocking fetch of the public `control.json` policy, which gracefully falls back to a cached copy when offline.

## Control manifest

`control.json` in this repository is the public policy file consumed by the application. It contains no source code.
