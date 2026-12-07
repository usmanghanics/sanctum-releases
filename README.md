# Sanctum

Sanctum checks what AI agents do on your computer before it happens. It protects Claude Code and
Codex today. Cursor, Gemini CLI, GitHub Copilot CLI and Antigravity are coming soon.

Website: **[getsanctum.vercel.app](https://getsanctum.vercel.app)**

Download the newest version from **[Releases](https://github.com/usmanghanics/sanctum-releases/releases/latest)**:

| System | File |
|---|---|
| macOS 13 or later (Apple silicon and Intel) | `Sanctum-<version>.pkg` |
| Windows 10 and 11 (64-bit) | `Sanctum_<version>_x64-setup.exe` |
| Ubuntu, Debian and similar (64-bit) | `Sanctum_<version>_amd64.deb` |
| Fedora and similar (64-bit) | `Sanctum-<version>-1.x86_64.rpm` |

The installer downloads Sanctum's model (about 186 MB) before installing anything, so it needs an
internet connection. If the download stops, installing again continues where it stopped.

On Linux, install from a terminal to see the download's progress:

```
sudo apt install ./Sanctum_<version>_amd64.deb      # Ubuntu, Debian
sudo dnf install ./Sanctum-<version>-1.x86_64.rpm   # Fedora
```

Sanctum checks for new versions every hour and installs them from the app, then reopens by itself.

- [Privacy Policy](PRIVACY.md)
- [Terms of Use](TERMS.md)
- Contact: [usmanghanics.dev@gmail.com](mailto:usmanghanics.dev@gmail.com)

Sanctum's model is built with Llama. Its licence, use policy and notice are published with the
model files.

© 2026 Usman Ghani and Rayan Badar. All rights reserved.
