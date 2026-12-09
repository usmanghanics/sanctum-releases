# Sanctum

Sanctum checks what AI agents do on your computer before it happens. It protects Claude Code and
Codex today. Cursor, Gemini CLI, GitHub Copilot CLI and Antigravity are coming soon.

## Download

Get Sanctum from the website: **[sanctumfyp.vercel.app](https://sanctumfyp.vercel.app/download)**

Or download the newest version from **[Releases](https://github.com/usmanghanics/sanctum-releases/releases/latest)**:

| System | File |
|---|---|
| macOS 13 or later (Apple silicon and Intel) | `Sanctum-<version>.pkg` |
| Windows 10 and 11 (64-bit) | `Sanctum_<version>_x64-setup.exe` |
| Ubuntu, Debian and similar (64-bit) | `Sanctum_<version>_amd64.deb` |
| Fedora and similar (64-bit) | `Sanctum-<version>-1.x86_64.rpm` |

## Install from a terminal

| System | Command |
|---|---|
| macOS with Homebrew | `brew trust usmanghanics/sanctum && brew install --cask usmanghanics/sanctum/sanctum` |
| macOS and Linux | `curl -fsSL https://sanctumfyp.vercel.app/install.sh \| sh` |
| Windows (PowerShell) | `irm https://sanctumfyp.vercel.app/install.ps1 \| iex` |

macOS with Homebrew:

```
brew trust usmanghanics/sanctum
brew install --cask usmanghanics/sanctum/sanctum
```

Homebrew asks you to trust a new source once, which is what the first line does. Later updates
come through Sanctum itself.

macOS, Ubuntu, Debian and Fedora:

```
curl -fsSL https://sanctumfyp.vercel.app/install.sh | sh
```

Windows, in PowerShell:

```
irm https://sanctumfyp.vercel.app/install.ps1 | iex
```

The scripts download the newest installer from this page, check its SHA-256 against Sanctum's
version list, install it and open Sanctum. On Linux they install with apt, dnf, zypper or yum.
On macOS and Linux they ask for your password once. On Windows no administrator rights are needed.
To see what a script would do without installing anything, set `SANCTUM_DRY_RUN=1` first.

If you downloaded a Linux package yourself:

```
sudo apt install ./Sanctum_<version>_amd64.deb      # Ubuntu, Debian
sudo dnf install ./Sanctum-<version>-1.x86_64.rpm   # Fedora
```

## The model

Sanctum's model is about 186 MB, so installing needs an internet connection. The macOS and Windows
installers download it before installing anything. On Linux a terminal install downloads it and
shows the progress. An install from App Center or Software leaves it to the app, which downloads
it on first start with a progress bar. If a download stops, it continues where it stopped.

## Updates

Sanctum checks for new versions every hour. An update downloads first, with its progress. Then you
choose Install and restart, and Sanctum reopens by itself. Updating keeps your settings, rules and
the downloaded model.

## Legal and contact

- [Privacy Policy](PRIVACY.md)
- [Terms of Use](TERMS.md)
- Contact: [usmanghanics.dev@gmail.com](mailto:usmanghanics.dev@gmail.com)

Sanctum's model is built with Llama. Its licence, use policy and notice are published with the
model files.

© 2026 Usman Ghani and Rayan Badar. All rights reserved.
