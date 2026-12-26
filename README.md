<p align="center">
  <img src="./assets/logo.svg" alt="LinkedIn Handler Logo" width="88" height="88" />
</p>

<h1 align="center">LINKEDIN HANDLER</h1>

<p align="center">
  <strong>Build your presence. Automate the busywork. Stay in control.</strong>
</p>

<p align="center">
  LinkedIn Handler is a standalone desktop productivity workspace for **Windows** (stable) and **macOS** (**Beta**) built with Electron, React 19, and FastAPI that turns GitHub repositories, verified certificates, and engineering milestones into reviewed LinkedIn posts using bundled <code>llama.cpp</code> local AI inference.
</p>

<p align="center">
  <a href="https://linkedin-handler-site.vercel.app"><strong>Official Website</strong></a>
  &nbsp;&middot;&nbsp;
  <a href="https://github.com/PratyushRaj03/linkedin-handler/releases/download/v1.0.1/LinkedIn-Handler-Setup-1.0.1.exe"><strong>Windows x64 (v1.0.1 Stable)</strong></a>
  &nbsp;&middot;&nbsp;
  <a href="https://github.com/PratyushRaj03/linkedin-handler/releases/download/v1.1.0-beta.1/LinkedIn-Handler-macOS-arm64.dmg"><strong>macOS Apple Silicon (v1.1.0-beta.1 Beta)</strong></a>
  &nbsp;&middot;&nbsp;
  <a href="https://github.com/PratyushRaj03/linkedin-handler/releases/download/v1.1.0-beta.1/LinkedIn-Handler-macOS-x64.dmg"><strong>macOS Intel (v1.1.0-beta.1 Beta)</strong></a>
  &nbsp;&middot;&nbsp;
  <a href="#downloads"><strong>All Downloads</strong></a>
  &nbsp;&middot;&nbsp;
  <a href="#screenshots"><strong>Screenshots</strong></a>
  &nbsp;&middot;&nbsp;
  <a href="./CHECKSUMS.txt"><strong>Checksums</strong></a>
</p>

---

## Screenshots

Explore the workspace across 7 genuine Windows desktop captures (`1280 x 860`) rendered from the installed application.

<table>
  <tr>
    <td width="50%" align="center">
      <a href="./screenshots/dashboard.png"><img src="./screenshots/dashboard.png" alt="LinkedIn Handler Main Dashboard" width="100%" /></a>
      <p><strong>Main Dashboard</strong><br/><sub>Real-time LinkedIn OAuth health, bundled llama.cpp readiness, draft counts, and filterable local audit trail.</sub></p>
    </td>
    <td width="50%" align="center">
      <a href="./screenshots/github-analysis.png"><img src="./screenshots/github-analysis.png" alt="LinkedIn Handler GitHub Repository Analysis" width="100%" /></a>
      <p><strong>GitHub Analysis</strong><br/><sub>Six-stage official GitHub API extraction across README, metadata, languages, and releases into editable drafts.</sub></p>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <a href="./screenshots/certificate-management.png"><img src="./screenshots/certificate-management.png" alt="LinkedIn Handler Certificate Upload and OCR" width="100%" /></a>
      <p><strong>Certificate OCR</strong><br/><sub>PDF, PNG, and JPG text extraction with SHA256 deduplication and manual review before milestone drafting.</sub></p>
    </td>
    <td width="50%" align="center">
      <a href="./screenshots/post-editor.png"><img src="./screenshots/post-editor.png" alt="LinkedIn Handler Post Editor" width="100%" /></a>
      <p><strong>Post Editor</strong><br/><sub>Editable AI-assisted drafts with clean Unicode plain-text formatting and zero stray Markdown syntax.</sub></p>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <a href="./screenshots/post-manager.png"><img src="./screenshots/post-manager.png" alt="LinkedIn Handler Post Manager and Scheduling" width="100%" /></a>
      <p><strong>Post Manager &amp; Queue</strong><br/><sub>Local scheduled queue while the app runs, published LinkedIn URN receipts, and safe failure retries.</sub></p>
    </td>
    <td width="50%" align="center">
      <a href="./screenshots/local-ai-setup.png"><img src="./screenshots/local-ai-setup.png" alt="LinkedIn Handler First-Launch Local AI Setup" width="100%" /></a>
      <p><strong>First-Launch Local AI Setup</strong><br/><sub>Hardware detection, resumable GGUF downloading (Qwen3.5 4B Q4_K_M), and SHA256 model verification.</sub></p>
    </td>
  </tr>
  <tr>
    <td colspan="2" align="center">
      <a href="./screenshots/settings.png"><img src="./screenshots/settings.png" alt="LinkedIn Handler Account Connection and Settings" width="52%" /></a>
      <p><strong>LinkedIn OAuth &amp; Settings</strong><br/><sub>Official OAuth 2.0 scopes (openid, profile, email, w_member_social), personal voice profile, and confirmation guardrails.</sub></p>
    </td>
  </tr>
</table>

---

## About the Project

Writing clear technical announcements often gets pushed aside during active engineering work. **LinkedIn Handler** brings repository analysis, certificate extraction, local AI drafting, and LinkedIn post management into one focused Windows desktop application:

- **GitHub Repository Intelligence:** Fetches repository metadata, README files, languages, and releases via the official GitHub API across visible six-stage progress tracking without inventing architecture claims.
- **Certificate OCR & Deduplication:** Extracts title, issuer, recipient, issue date, and skills from PDF, PNG, and JPG files, checks SHA256 file hashes to block duplicates, and pauses low-confidence fields for review.
- **Unicode Post Formatting & Composer:** Converts Markdown emphasis into clean Unicode typography (`format_linkedin_post()`), strips raw asterisks, and shows final formatted copy prior to confirmation.
- **Bundled Local AI (`llama.cpp`):** Ships the `llama-server` runtime inside the installer (Vulkan/CPU on Windows; Metal/CPU on macOS) with no Ollama prerequisite. Downloads **Qwen3.5 4B (`Qwen3.5-4B-Q4_K_M.gguf`, ~2.74 GB)** or smaller fallback options on first launch into persistent user storage (`%LOCALAPPDATA%\LinkedInHandler\models` on Windows; `~/Library/Application Support/LinkedInHandler/models` on macOS).
- **Permission-Aware Comment Drafting:** Drafts contextual comments from manually supplied LinkedIn post URLs and context text, submitting only through official APIs when Developer App permissions allow.

---

## Security & Known Limitations

- **Strict Draft-First Confirmation:** Analysis and extraction never publish automatically (`auto_publish` stays disabled). Every public LinkedIn post, scheduled publish, or comment requires explicit user confirmation in a second review dialog enforced by the backend.
- **Official APIs & Encrypted Credentials:** Uses official LinkedIn OAuth 2.0 and REST APIs without scraping, session cookie extraction, or browser password automation. OAuth tokens and secrets are encrypted locally at rest with Fernet backed by Windows DPAPI (`DPAPI:`) or macOS Login Keychain (`KEYCHAIN:`).
- **macOS Beta Status (No Physical Hardware Sign-off Yet):** Both macOS `v1.1.0-beta.1` DMGs passed automated GitHub Actions packaging and smoke tests on `macos-15` (`arm64`) and `macos-15-intel` (`x64`), **but physical Mac hardware verification has not yet been completed.**
- **Unsigned Installers (SmartScreen & Gatekeeper):** Neither the stable Windows installer nor the macOS beta DMGs are code-signed or Apple-notarized. Windows Defender SmartScreen may display an *Unknown publisher* warning, and macOS Gatekeeper may require **Finder -> Right-click `LinkedIn Handler.app` -> Open** (or **System Settings -> Privacy & Security -> Open Anyway**) on first launch. Always verify [CHECKSUMS.txt](./CHECKSUMS.txt) first.
- **Connectivity & Scheduler Boundaries:** Once the GGUF model finishes downloading, AI drafting operates locally offline. Initial model downloads, GitHub API queries, LinkedIn OAuth, and publishing require internet access, and scheduled posts require the desktop app to remain open.

---

<a id="downloads"></a>
## Downloads (Windows Stable & macOS Beta)

| Platform | Architecture | Version & Status | Installer | Size | Download |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Windows** | x64 (`x86_64`) | **`v1.0.1` (Stable)** | `LinkedIn-Handler-Setup-1.0.1.exe` | `134.10 MB` (`140,612,798` bytes) | [Download `.exe`](https://github.com/PratyushRaj03/linkedin-handler/releases/download/v1.0.1/LinkedIn-Handler-Setup-1.0.1.exe) |
| **macOS** | Apple Silicon (`ARM64`) | **`v1.1.0-beta.1` (BETA)** | `LinkedIn-Handler-macOS-arm64.dmg` | `166.43 MB` (`174,511,599` bytes) | [Download ARM64 `.dmg`](https://github.com/PratyushRaj03/linkedin-handler/releases/download/v1.1.0-beta.1/LinkedIn-Handler-macOS-arm64.dmg) |
| **macOS** | Intel (`x64` / `x86_64`) | **`v1.1.0-beta.1` (BETA)** | `LinkedIn-Handler-macOS-x64.dmg` | `154.65 MB` (`162,160,153` bytes) | [Download Intel `.dmg`](https://github.com/PratyushRaj03/linkedin-handler/releases/download/v1.1.0-beta.1/LinkedIn-Handler-macOS-x64.dmg) |

> **First-Launch Model Notice:** All installers exclude the ~2.74 GB Qwen3.5 4B GGUF weights. The model downloads once inside first-launch setup with pause, resume, and SHA-256 verification.

### SHA-256 Checksums & Verification

| Artifact | SHA-256 Checksum | Release |
| :--- | :--- | :--- |
| `LinkedIn-Handler-Setup-1.0.1.exe` | `844135f3a7a6e9d4cb8b0f039d2b698c9858e1b6d836f825e15a3cd37c478578` | [v1.0.1](https://github.com/PratyushRaj03/linkedin-handler/releases/tag/v1.0.1) |
| `LinkedIn-Handler-v1.0.1-source.zip` | `34fd5a9d287071847cdbfa1425340488bb8719c6f382454f3fba0a65de03a76f` | [v1.0.1](https://github.com/PratyushRaj03/linkedin-handler/releases/tag/v1.0.1) |
| `LinkedIn-Handler-macOS-arm64.dmg` *(BETA)* | `9063658a2bfaac794ae8167568eacd4b7bc9601c5084a7ea82076a004e9c6b0e` | [v1.1.0-beta.1](https://github.com/PratyushRaj03/linkedin-handler/releases/tag/v1.1.0-beta.1) |
| `LinkedIn-Handler-macOS-x64.dmg` *(BETA)* | `5286e2378fff88ab4d78d48fe8f26cf62d403cd644cd0a8e5936d12a4899b960` | [v1.1.0-beta.1](https://github.com/PratyushRaj03/linkedin-handler/releases/tag/v1.1.0-beta.1) |
| `LinkedIn-Handler-v1.1.0-beta.1-source.zip` | `02f0a9ca0ab063b21252005414d25dea7709ebf6d43e45b7332c4aee4b9874e8` | [v1.1.0-beta.1](https://github.com/PratyushRaj03/linkedin-handler/releases/tag/v1.1.0-beta.1) |

**Windows (PowerShell):**
```powershell
Get-FileHash .\LinkedIn-Handler-Setup-1.0.1.exe -Algorithm SHA256
```

**macOS (Terminal):**
```bash
shasum -a 256 ./LinkedIn-Handler-macOS-arm64.dmg
shasum -a 256 ./LinkedIn-Handler-macOS-x64.dmg
```

**macOS Beta Installation Instructions:**
1. Verify the `.dmg` SHA-256 checksum matches [CHECKSUMS.txt](./CHECKSUMS.txt).
2. Open the DMG matching your Mac architecture (`arm64` for Apple Silicon M1–M4; `x64` for Intel) and drag `LinkedIn Handler.app` into `/Applications`.
3. Because this beta build is unsigned and unnotarized, open it on first launch via **Finder -> Right-click `LinkedIn Handler.app` -> Open** (or **System Settings -> Privacy & Security -> Open Anyway**).

---

## Technology Stack & Source Archive

- **Desktop Shell & Packaging:** Electron `35.x`, electron-builder `26.x` (Windows x64 NSIS; macOS `arm64` & `x64` DMG)
- **Desktop Interface:** React `19.1.0`, TypeScript `5.8.3`, Tailwind CSS `4.1.7`, Vite `6.x`, Lucide React
- **Local API Backend:** Python, FastAPI `0.115.12`, Uvicorn `0.34.0`, Pydantic `2.11.3`, SQLAlchemy `2.0.40`, SQLite, HTTPX `0.28.1`
- **Embedded Local AI:** Bundled `llama.cpp` (`vulkan-x64` / `Metal` + CPU fallback), GGUF (`Qwen3.5 4B Q4_K_M`)
- **OCR & Security:** `pypdf`, `pypdfium2`, `pytesseract`/WinRT (Windows), Apple Vision OCR Swift CLI (macOS), `cryptography` (`46.0.7`) + DPAPI / Keychain
- **Testing & Verification:** Pytest `8.3.5`, Ruff, ESLint, Vitest `5.1.2`

Download the sanitized source archive from [`v1.0.1`](https://github.com/PratyushRaj03/linkedin-handler/releases/tag/v1.0.1) or [`v1.1.0-beta.1`](https://github.com/PratyushRaj03/linkedin-handler/releases/tag/v1.1.0-beta.1) to inspect or run locally from source:

```powershell
# Download https://github.com/PratyushRaj03/linkedin-handler/releases/download/v1.1.0-beta.1/LinkedIn-Handler-v1.1.0-beta.1-source.zip
Expand-Archive .\LinkedIn-Handler-v1.1.0-beta.1-source.zip -DestinationPath .\LinkedIn-Handler-src
cd .\LinkedIn-Handler-src\LinkedIn-Handler-1.1.0-beta.1\linkedin-handler
npm install
cd .\backend
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
cd ..
npm run dev
```

- **Official Website:** https://linkedin-handler-site.vercel.app
- **Releases & Notes:** [v1.1.0-beta.1 (macOS Beta)](https://github.com/PratyushRaj03/linkedin-handler/releases/tag/v1.1.0-beta.1) &middot; [v1.0.1 (Windows Stable)](https://github.com/PratyushRaj03/linkedin-handler/releases/tag/v1.0.1) &middot; [CHANGELOG.md](./CHANGELOG.md) &middot; [CHECKSUMS.txt](./CHECKSUMS.txt) &middot; [Issue Tracker](https://github.com/PratyushRaj03/linkedin-handler/issues)
