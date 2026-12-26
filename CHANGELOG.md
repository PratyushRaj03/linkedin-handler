# Changelog

All notable releases and changes for **LinkedIn Handler** are documented in this file.

## [1.1.0-beta.1] - 2026-12-26 (macOS Beta Pre-Release)

### Added
- **macOS Desktop Packages (`arm64` Apple Silicon & `x64` Intel — BETA):**
  - Bundled Electron DMG installers with native FastAPI backend, embedded `llama.cpp` runtime (Metal GPU + CPU fallback), and Apple Vision OCR (`linkedin-handler-ocr`).
  - Integrated macOS Login Keychain encryption master key storage (`KEYCHAIN:` marker) while preserving Windows DPAPI untouched.
  - Added automated GitHub Actions packaging and smoke testing on `macos-15` (`arm64`) and `macos-15-intel` (`x64`).
- **Known Beta Limitations:** Unsigned and unnotarized `.dmg` builds (Gatekeeper requires `Right-click -> Open` on first launch); physical Mac hardware verification remains outstanding.
- **Release Assets:**
  - `LinkedIn-Handler-macOS-arm64.dmg` (`174,511,599` bytes / `166.43 MB`, SHA-256 `9063658a2bfaac794ae8167568eacd4b7bc9601c5084a7ea82076a004e9c6b0e`)
  - `LinkedIn-Handler-macOS-x64.dmg` (`162,160,153` bytes / `154.65 MB`, SHA-256 `5286e2378fff88ab4d78d48fe8f26cf62d403cd644cd0a8e5936d12a4899b960`)
  - `LinkedIn-Handler-v1.1.0-beta.1-source.zip` (`384,013` bytes / `0.37 MB`, SHA-256 `02f0a9ca0ab063b21252005414d25dea7709ebf6d43e45b7332c4aee4b9874e8`)

## [1.0.1] - 2026-12-23 (Windows Stable)

### Fixed & Improved
- **Independent OAuth Connection Status & Historical Audit Presentation:**
  - Displays the active LinkedIn account connection (`CONNECTED`) independently of earlier historical denial events.
  - Marks historical `linkedin.oauth.denied` records explicitly as historical events with parsed denial reasons rather than raising false global disconnection warnings.
  - Highlights the latest active `linkedin.oauth.connected` record and adds audit history status filters (`All`, `Errors`, `Successful`).
- **Upgrade Persistence & Safety:**
  - Preserves existing connected account credentials, local SQLite records, and downloaded `%LOCALAPPDATA%\LinkedInHandler\models` GGUF files across upgrades.
  - Keeps two-step confirmation strictly enforced before any public LinkedIn action.
- **Release Assets:**
  - `LinkedIn-Handler-Setup-1.0.1.exe` (`140,612,798` bytes / `134.10 MB`, SHA256 `844135f3a7a6e9d4cb8b0f039d2b698c9858e1b6d836f825e15a3cd37c478578`)
  - `LinkedIn-Handler-v1.0.1-source.zip` (`374,971` bytes / `0.36 MB`, sanitized archive SHA256 `34fd5a9d287071847cdbfa1425340488bb8719c6f382454f3fba0a65de03a76f`)

## [1.0.0] - 2026-12-22

### Initial Standalone Windows Release
- Bundled Electron 35 + React 19 desktop workspace and FastAPI local backend.
- Integrated standalone `llama.cpp` Windows runtime (`vulkan-x64` + CPU fallback) with first-launch resumable, SHA256-verified GGUF downloads (`Qwen3.5 4B Q4_K_M`, ~2.74 GB, stored in `%LOCALAPPDATA%\LinkedInHandler\models`).
- Draft-first GitHub repository analysis (6-stage progress tracking) and Certificate OCR automation (`PDF`, `PNG`, `JPG`) with SHA256 duplicate prevention.
- Unicode plain-text LinkedIn formatting (`format_linkedin_post()`), local scheduling queue, permission-aware comment drafting, and official LinkedIn OAuth 2.0 integration.
- **Release Asset:**
  - `LinkedIn-Handler-Setup-1.0.0.exe` (`140,611,505` bytes / `134.10 MB`, SHA256 `0d6aa6eaae27e9531124753fe369279ad66b1f419b7135f2a696ce99967504c2`)
