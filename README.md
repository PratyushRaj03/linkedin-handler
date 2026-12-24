<p align="center">
  <img src="./assets/logo.svg" alt="LinkedIn Handler Logo" width="88" height="88" />
</p>

<h1 align="center">LINKEDIN HANDLER</h1>

<p align="center">
  <strong>Build your presence. Automate the busywork. Stay in control.</strong>
</p>

<p align="center">
  LinkedIn Handler is a standalone Windows desktop productivity workspace built with Electron, React 19, and FastAPI that turns GitHub repositories, verified certificates, and engineering milestones into reviewed LinkedIn posts using bundled <code>llama.cpp</code> local AI inference.
</p>

<p align="center">
  <a href="https://linkedin-handler-site.vercel.app"><strong>Official Website</strong></a>
  &nbsp;&middot;&nbsp;
  <a href="https://github.com/PratyushRaj03/linkedin-handler/releases/download/v1.0.1/LinkedIn-Handler-Setup-1.0.1.exe"><strong>Download for Windows (v1.0.1)</strong></a>
  &nbsp;&middot;&nbsp;
  <a href="https://github.com/PratyushRaj03/linkedin-handler/releases/download/v1.0.1/LinkedIn-Handler-v1.0.1-source.zip"><strong>Source Code (.zip)</strong></a>
  &nbsp;&middot;&nbsp;
  <a href="https://github.com/PratyushRaj03/linkedin-handler/releases/tag/v1.0.1"><strong>Release Notes (v1.0.1)</strong></a>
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
- **Bundled Local AI (`llama.cpp`):** Ships the Windows Vulkan/CPU `llama-server` runtime inside the installer with no Ollama prerequisite. Downloads **Qwen3.5 4B (`Qwen3.5-4B-Q4_K_M.gguf`, ~2.74 GB)** or smaller fallback options on first launch into persistent `%LOCALAPPDATA%\LinkedInHandler\models` storage.
- **Permission-Aware Comment Drafting:** Drafts contextual comments from manually supplied LinkedIn post URLs and context text, submitting only through official APIs when Developer App permissions allow.

---

## Security & Known Limitations

- **Strict Draft-First Confirmation:** Analysis and extraction never publish automatically (`auto_publish` stays disabled). Every public LinkedIn post, scheduled publish, or comment requires explicit user confirmation in a second review dialog enforced by the backend.
- **Official APIs & Encrypted Credentials:** Uses official LinkedIn OAuth 2.0 and REST APIs without scraping, session cookie extraction, or browser password automation. OAuth tokens and secrets are encrypted locally at rest with Fernet backed by Windows DPAPI.
- **Unsigned Windows Installer:** `LinkedIn-Handler-Setup-1.0.1.exe` is currently unsigned, so Windows Defender SmartScreen may display an *Unknown publisher* prompt on launch. Always verify [CHECKSUMS.txt](./CHECKSUMS.txt) first.
- **Connectivity & Scheduler Boundaries:** Once the GGUF model finishes downloading, AI drafting operates locally offline. Initial model downloads, GitHub API queries, LinkedIn OAuth, and publishing require internet access, and scheduled posts require the desktop app to remain open.

---

## Download LinkedIn Handler for Windows (`v1.0.1`)

| Property | Value |
| :--- | :--- |
| **Installer** | `LinkedIn-Handler-Setup-1.0.1.exe` |
| **Version** | `1.0.1` (Windows x64 NSIS Desktop Installer) |
| **Size** | `134.10 MB` (`140,612,798` bytes — excludes ~2.74 GB first-launch AI model) |
| **Direct Download** | [Download LinkedIn-Handler-Setup-1.0.1.exe](https://github.com/PratyushRaj03/linkedin-handler/releases/download/v1.0.1/LinkedIn-Handler-Setup-1.0.1.exe) |
| **Source Code Archive** | [Download LinkedIn-Handler-v1.0.1-source.zip](https://github.com/PratyushRaj03/linkedin-handler/releases/download/v1.0.1/LinkedIn-Handler-v1.0.1-source.zip) (`0.34 MB` / `355,175` bytes) |
| **Release Notes** | [GitHub Release v1.0.1](https://github.com/PratyushRaj03/linkedin-handler/releases/tag/v1.0.1) &middot; [CHANGELOG.md](./CHANGELOG.md) |
| **Installer SHA-256** | `844135f3a7a6e9d4cb8b0f039d2b698c9858e1b6d836f825e15a3cd37c478578` |
| **Source ZIP SHA-256** | `21bc84b040f322e1ae3c2e35debdf04b97ea444144933ad92ee86687d10b5a38` |

### Verifying Installer Checksum

```powershell
Get-FileHash .\LinkedIn-Handler-Setup-1.0.1.exe -Algorithm SHA256
```

### What's New in `v1.0.1`
- Displays the active LinkedIn account `CONNECTED` status independently of historical `linkedin.oauth.denied` records.
- Labels earlier OAuth denials clearly as historical events with parsed denial details rather than triggering false global disconnection warnings.
- Highlights the latest active `linkedin.oauth.connected` record and adds audit history filters (`All`, `Errors`, `Successful`).
- Preserves existing connected accounts, local SQLite records, and `%LOCALAPPDATA%\LinkedInHandler\models` across upgrades.

---

## Technology Stack & Source Archive

- **Desktop Shell & Packaging:** Electron `35.3.0`, electron-builder `26.0.12` (Windows x64 NSIS)
- **Desktop Interface:** React `19.1.0`, TypeScript `5.8.3`, Tailwind CSS `4.1.7`, Vite `6.3.5`, Lucide React
- **Local API Backend:** Python, FastAPI `0.115.12`, Uvicorn `0.34.0`, Pydantic `2.11.3`, SQLAlchemy `2.0.40`, SQLite, HTTPX `0.28.1`
- **Embedded Local AI:** Bundled `llama.cpp` Windows runtime (`vulkan-x64` + CPU fallback), GGUF (`Qwen3.5 4B Q4_K_M`)
- **OCR & Security:** `pypdf`, `pypdfium2`, `pytesseract`, `Pillow`, `cryptography` (`46.0.7`) + Windows DPAPI
- **Testing & Verification:** Pytest `8.3.5`, Ruff, ESLint, Vitest `5.1.2`

Download the complete source archive from the `v1.0.1` release to inspect or run locally from source:

```powershell
# Download https://github.com/PratyushRaj03/linkedin-handler/releases/download/v1.0.1/LinkedIn-Handler-v1.0.1-source.zip
Expand-Archive .\LinkedIn-Handler-v1.0.1-source.zip -DestinationPath .\LinkedIn-Handler-src
cd .\LinkedIn-Handler-src\LinkedIn-Handler-1.0.1
npm install
cd .\backend
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
cd ..
npm run dev
```

- **Official Website:** https://linkedin-handler-site.vercel.app
- **Releases & Notes:** [GitHub Release v1.0.1](https://github.com/PratyushRaj03/linkedin-handler/releases/tag/v1.0.1) &middot; [CHANGELOG.md](./CHANGELOG.md) &middot; [CHECKSUMS.txt](./CHECKSUMS.txt) &middot; [Issue Tracker](https://github.com/PratyushRaj03/linkedin-handler/issues)
