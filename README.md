# Sanctum

Installers for Sanctum.

Download the newest version from **[Releases](https://github.com/usmanghanics/sanctum-releases/releases/latest)**:

| System | File |
|---|---|
| macOS 13 or later (Apple silicon and Intel) | `Sanctum-<version>.pkg` |
| Windows 10 and 11 (64-bit) | `Sanctum_<version>_x64-setup.exe` |
| Ubuntu, Debian and similar (64-bit) | `Sanctum_<version>_amd64.deb` |
| Fedora and similar (64-bit) | `Sanctum-<version>-1.x86_64.rpm` |

The installer downloads Sanctum's classifier model (about 186 MB) before installing anything, so
it needs an internet connection. If the download stops, it can continue where it stopped.

On Linux, install from a terminal to see the download's progress:

```
sudo apt install ./Sanctum_<version>_amd64.deb      # Ubuntu, Debian
sudo dnf install ./Sanctum-<version>-1.x86_64.rpm   # Fedora
```

Sanctum checks this page for new versions by itself and offers them in the app.

## Files in this repository

- `latest.json`: the newest version, its notes, and each installer's address and SHA-256 checksum.
- `latest.json.sig`: its signature. The app ignores a `latest.json` whose signature does not match.

## Model files

The `model-1` release holds the classifier model's files, which the installers download while
installing. They are built with Llama; see the `LICENSE`, `USE_POLICY.md` and `NOTICE` files in that
release.
