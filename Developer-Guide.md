# Developer Guide: Build & Update Process

This guide outlines the technical process for building KorfStat Pro for multiple platforms and how the auto-updater system works.

## Prerequisites

To build KorfStat Pro, you need:
- **Node.js**: v18 or newer.
- **Rust**: Latest stable version (via [rustup](https://rustup.rs/)).
- **Platform-specific tools**:
    - **macOS**: Xcode Command Line Tools.
    - **Windows**: WebView2 and C++ Build Tools.
    - **Linux**: `libwebkit2gtk-4.0-dev`, `build-essential`, `curl`, `wget`, `libssl-dev`, `libgtk-3-dev`, `libayatana-appindicator3-dev`, `librsvg2-dev`.

---

## Building the Application

We use a custom Node.js script to handle cross-platform builds via Tauri.

### Using the Build Script

Run the following command from the project root:

```bash
node scripts/build.js [options]
```

**Options**:
- `--target all`: Build all bundles for the current OS.
- `--target mac`: Build macOS `.dmg` and `.app`.
- `--target win`: Build Windows `.msi` and `.exe`.
- `--target linux`: Build Linux `.deb` and `.AppImage`.
- `--debug`: Create an unoptimized debug build.

> **Note**: Tauri requires you to build on the target operating system. For cross-platform releases, use the GitHub Actions workflow.

---

## Auto-Updater System

KorfStat Pro features a built-in auto-updater using the Tauri v2 updater plugin.

### How it Works
1. The app checks for updates on startup and at regular intervals.
2. It polls a static JSON file hosted on GitHub (or a custom server).
3. If a new version is available, the user is prompted to download and install.

---

## Continuous Integration (GitHub Actions)

The repository includes a GitHub Actions workflow (`.github/workflows/build-tauri.yml`) that automatically builds the application for Windows, macOS, and Linux whenever a new tag is pushed.

- **Releases**: Finished builds are uploaded as GitHub Releases.
- **Signing**: macOS builds are notarized and Windows builds are signed if the appropriate secrets are configured in GitHub.
