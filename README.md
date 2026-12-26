> 🌐 **Official Website:** [https://rabie-labs.github.io/kyrofetch/](https://rabie-labs.github.io/kyrofetch/)
> 📥 **Latest Download:** [Releases Page](https://github.com/rabie-labs/kyrofetch/releases/latest)
> 🔒 **Privacy Policy:** [https://rabie-labs.github.io/kyrofetch/PRIVACY_POLICY.html](https://rabie-labs.github.io/kyrofetch/PRIVACY_POLICY.html)

# KyroFetch v1.3.10

**KyroFetch** is a modern, high-speed Windows Download Manager combining **aria2** multi-threaded acceleration, **yt-dlp** video/playlist/subtitle downloading, a 1-click **FFmpeg + Deno** auto-setup engine, a universal **Link Grabber**, and an IDM-style **Browser Companion** across 6 languages (**EN, AR, JA, KO, DE, FR**).

---

## Highlights in v1.3.10

- **Background Mode & Low-Memory Hibernation:** Lazy silent boot and idle renderer hibernation keep KyroFetch responsive in the System Tray with minimal RAM usage.
- **~70 MB Lighter Disk Footprint:** Pruned 49 unused Chromium locales, stripped unused build files, and enabled maximum compression.
- **BitTorrent / Magnet & `.torrent` Support:** Native DHT/LPD/PEX downloading powered by `aria2` with automatic metadata handoff (`followedBy`).
- **Built-in GitHub Releases Auto-Updater:** Checks `rabie-labs/kyrofetch` for updates with SHA-256 verification and 1-click installer launch.
- **Protected & Obfuscated Production Build:** JavaScript bundles are obfuscated before packing inside `app.asar`.
- **Store-Ready Extension Packages:** Chrome Web Store / Edge Add-ons policy-compliant MV3 package plus dedicated Mozilla Firefox (AMO) package (`KyroFetch-Extension-Firefox-v1.3.10.zip`).
- **Microsoft Store AppX/MSIX Ready:** Configured via `electron-builder-msix.json` and `build/appx/` visual tile assets.
- **Global 6-Language UI:** English, Arabic (RTL), Japanese (日本語), Korean (한국어), German (Deutsch), and French (Français) with instant switching from the Title Bar.
- **1-Click Engine Auto-Setup:** Automatically downloads and configures **FFmpeg** (for 1080p/4K stream merging & embedded subtitles) and **Deno** with live progress.

---

## Release Files

| File | Description |
| --- | --- |
| `KyroFetch-Setup-1.3.10.exe` | Windows 10/11 (x64) NSIS Installer |
| `KyroFetch-Portable-1.3.10.exe` | Windows Portable Executable (no installation required) |
| `KyroFetch-Extension-v1.3.10.zip` | Chrome / Edge / Brave Manifest V3 Extension Archive |
| `KyroFetch-Extension-Firefox-v1.3.10.zip` | Mozilla Firefox (AMO) Manifest V3 Extension Archive |
| `KyroFetch-v1.3.10-Complete-Bundle.zip` | Complete All-in-One Bundle (Installer + Portable + Extension + Guide) |
| `PRIVACY_POLICY.html` | Standalone Privacy Policy ready for Chrome Web Store, Edge Add-ons & Firefox AMO |
| `STORE_LISTING.md` | Store descriptions, permission justifications & MSIX submission guide |
| `SHA256SUMS.txt` | SHA-256 verification checksums |

---

## System Requirements

- Windows 10 or Windows 11 (64-bit)
- Chrome, Edge, or Brave (for browser integration)
