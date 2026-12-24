# Changelog

All notable releases and changes for **LinkedIn Handler** are documented in this file.

## [1.0.1] - 2026-12-23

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
  - `LinkedIn-Handler-v1.0.1-source.zip` (`355,175` bytes / `0.34 MB`, SHA256 `21bc84b040f322e1ae3c2e35debdf04b97ea444144933ad92ee86687d10b5a38`)

## [1.0.0] - 2026-12-22

### Initial Standalone Windows Release
- Bundled Electron 35 + React 19 desktop workspace and FastAPI local backend.
- Integrated standalone `llama.cpp` Windows runtime (`vulkan-x64` + CPU fallback) with first-launch resumable, SHA256-verified GGUF downloads (`Qwen3.5 4B Q4_K_M`, ~2.74 GB, stored in `%LOCALAPPDATA%\LinkedInHandler\models`).
- Draft-first GitHub repository analysis (6-stage progress tracking) and Certificate OCR automation (`PDF`, `PNG`, `JPG`) with SHA256 duplicate prevention.
- Unicode plain-text LinkedIn formatting (`format_linkedin_post()`), local scheduling queue, permission-aware comment drafting, and official LinkedIn OAuth 2.0 integration.
- **Release Asset:**
  - `LinkedIn-Handler-Setup-1.0.0.exe` (`140,611,505` bytes / `134.10 MB`, SHA256 `0d6aa6eaae27e9531124753fe369279ad66b1f419b7135f2a696ce99967504c2`)
