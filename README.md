<p align="center">
  <img src="./assets/logo.svg" alt="LinkedIn Handler Logo" width="88" height="88" />
</p>

<h1 align="center">LINKEDIN HANDLER</h1>

<p align="center">
  <strong>Build your presence. Automate the busywork. Stay in control.</strong>
</p>

<p align="center">
  LinkedIn Handler is a standalone desktop productivity workspace for Windows and macOS preview users. It turns GitHub repositories, verified certificates, and engineering milestones into reviewed LinkedIn posts using bundled <code>llama.cpp</code> local AI inference.
</p>

<p align="center">
  <a href="https://linkedin-handler-site.vercel.app"><strong>Official Website</strong></a>
  &nbsp;&middot;&nbsp;
  <a href="https://github.com/PratyushRaj03/linkedin-handler/releases/download/v1.2.0/LinkedIn-Handler-Setup-1.2.0.exe"><strong>Windows x64 (v1.2.0)</strong></a>
  &nbsp;&middot;&nbsp;
  <a href="https://github.com/PratyushRaj03/linkedin-handler/releases/download/v1.2.0/LinkedIn-Handler-macOS-arm64.dmg"><strong>macOS Apple Silicon (v1.2.0 Preview)</strong></a>
  &nbsp;&middot;&nbsp;
  <a href="https://github.com/PratyushRaj03/linkedin-handler/releases/download/v1.2.0/LinkedIn-Handler-macOS-x64.dmg"><strong>macOS Intel (v1.2.0 Preview)</strong></a>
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

Writing clear technical announcements often gets pushed aside during active engineering work. **LinkedIn Handler** brings repository analysis, certificate extraction, local AI drafting, and LinkedIn post management into one focused desktop application:
- **GitHub Repository Intelligence:** Fetches repository metadata, README files, languages, and releases via the official GitHub API across visible six-stage progress tracking without inventing architecture claims.
- **Certificate OCR & Deduplication:** Extracts title, issuer, recipient, issue date, and skills from PDF, PNG, and JPG files, checks SHA256 file hashes to block duplicates, and pauses low-confidence fields for review.
- **Unicode Post Formatting & Composer:** Converts Markdown emphasis into clean Unicode typography (`format_linkedin_post()`), strips raw asterisks, and shows final formatted copy prior to confirmation.
- **Bundled Local AI (`llama.cpp`):** Ships the `llama-server` runtime inside the installer (Vulkan/CPU on Windows; Metal/CPU on macOS) with no Ollama prerequisite. Downloads **Qwen3.5 4B (`Qwen3.5-4B-Q4_K_M.gguf`, ~2.74 GB)** or smaller fallback options on first launch into persistent user storage (`%LOCALAPPDATA%\LinkedInHandler\models` on Windows; `~/Library/Application Support/LinkedInHandler/models` on macOS).

## Security & Known Limitations


- **Draft-first confirmation:** Analysis and extraction never publish automatically. Public posts, scheduled publishing, and comments require explicit confirmation before submission.
- **Official APIs and encrypted credentials:** Uses official LinkedIn OAuth 2.0 and REST APIs. OAuth tokens and secrets are encrypted locally at rest using Windows DPAPI or the macOS Login Keychain.
- **Comment functionality coming soon:** Comment drafting is available. Live LinkedIn comment publishing is currently awaiting LinkedIn Community Management API approval. We'll enable publishing once the required access is granted and verified.
- **macOS preview:** ARM64 and Intel bundles passed automated architecture, ad-hoc signature-integrity, DMG, and packaged smoke checks. They are not Developer ID signed or Apple notarized; Gatekeeper may display warnings or prevent launch. Physical Apple Silicon and Intel Mac installation testing has not been completed.
- **LinkedIn comment publishing:** Community Management API approval and required comment scopes remain unverified. Live comment publishing is not claimed as tested.
- **Windows installer:** The Windows installer is unsigned and may display a SmartScreen warning.
- **Connectivity and scheduling:** After the GGUF model downloads, AI drafting works locally. Model downloads, GitHub API queries, LinkedIn OAuth, and publishing need internet access. Scheduled posts require the desktop app to remain open.

---

<a id="downloads"></a>
## Downloads (v1.2.0 Preview)

| Platform | Architecture | Version & status | Installer | Size | Download | SHA-256 sidecar |
| :--- | :--- | :--- | :--- | ---: | :--- | :--- |
| **Windows** | x64 (`x86_64`) | `v1.2.0` preview | `LinkedIn-Handler-Setup-1.2.0.exe` | 171,605,603 bytes | [Download](https://github.com/PratyushRaj03/linkedin-handler/releases/download/v1.2.0/LinkedIn-Handler-Setup-1.2.0.exe) | [Checksum](https://github.com/PratyushRaj03/linkedin-handler/releases/download/v1.2.0/LinkedIn-Handler-Setup-1.2.0.exe.sha256) |
| **macOS** | Apple Silicon (`ARM64`) | `v1.2.0` Preview | `LinkedIn-Handler-macOS-arm64.dmg` | 188,592,068 bytes | [Download](https://github.com/PratyushRaj03/linkedin-handler/releases/download/v1.2.0/LinkedIn-Handler-macOS-arm64.dmg) | [Checksum](https://github.com/PratyushRaj03/linkedin-handler/releases/download/v1.2.0/LinkedIn-Handler-macOS-arm64.dmg.sha256) |
| **macOS** | Intel (`x64` / `x86_64`) | `v1.2.0` Preview | `LinkedIn-Handler-macOS-x64.dmg` | 178,126,213 bytes | [Download](https://github.com/PratyushRaj03/linkedin-handler/releases/download/v1.2.0/LinkedIn-Handler-macOS-x64.dmg) | [Checksum](https://github.com/PratyushRaj03/linkedin-handler/releases/download/v1.2.0/LinkedIn-Handler-macOS-x64.dmg.sha256) |

Download all installer checksums from [SHA256SUMS.txt](https://github.com/PratyushRaj03/linkedin-handler/releases/download/v1.2.0/SHA256SUMS.txt). Verify each installer before opening it.

**Windows (PowerShell):**
```powershell
Get-FileHash .\LinkedIn-Handler-Setup-1.2.0.exe -Algorithm SHA256
```

**macOS (Terminal):**
```bash
shasum -a 256 ./LinkedIn-Handler-macOS-arm64.dmg
shasum -a 256 ./LinkedIn-Handler-macOS-x64.dmg
```

The macOS preview packages are not Developer ID signed or Apple notarized. Gatekeeper may warn or block launch. Physical Mac installation testing has not been completed.
---

## Technology Stack

- **Desktop Shell & Packaging:** Electron and electron-builder for Windows x64 and macOS preview packages.
- **Desktop Interface:** React, TypeScript, Tailwind CSS, Vite, and Lucide React.
- **Local API Backend:** Python, FastAPI, Pydantic, SQLAlchemy, SQLite, and HTTPX.
- **Embedded Local AI:** Bundled `llama.cpp` runtime with GGUF models downloaded on first launch.
- **OCR & Security:** PDF/image OCR, encrypted local credentials, Windows DPAPI, and macOS Keychain integration.
- **Testing & Verification:** Pytest, Ruff, TypeScript, ESLint, and Vitest.

- **Official Website:** https://linkedin-handler-site.vercel.app
- **Releases & Notes:** [v1.2.0 preview](https://github.com/PratyushRaj03/linkedin-handler/releases/tag/v1.2.0) · [v1.1.0-beta.1](https://github.com/PratyushRaj03/linkedin-handler/releases/tag/v1.1.0-beta.1) · [CHANGELOG.md](./CHANGELOG.md) · [CHECKSUMS.txt](./CHECKSUMS.txt) · [Issue Tracker](https://github.com/PratyushRaj03/linkedin-handler/issues)

This public repository contains product information and downloads.