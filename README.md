<div align="center">
  <img src="assets/images/logo.svg" alt="Pili Client Logo" width="128" height="128" />
  <h1>Pili Client</h1>
  <p><strong>Fast, Git-friendly, and privacy-first HTTP/REST client for Visual Studio Code and forks.</strong></p>
  <p>
    <em>Developed with ❤️ by <strong>Misael Arroyo</strong></em><br />
    <a href="https://ko-fi.com/piliclient"><img src="https://img.shields.io/badge/buy%20me%20a%20coffee-donate-yellow" alt="Donate" /></a>
  </p>

  <p>
    <a href="README.md">English</a> •
    <a href="README.es.md">Español</a> •
    <a href="README.de.md">Deutsch</a> •
    <a href="README.fr.md">Français</a> •
    <a href="README.pt.md">Português</a> •
    <a href="README.zh-CN.md">简体中文</a>
  </p>

  <p>
    <a href="https://piliclient.com/"><img src="https://img.shields.io/badge/Website-piliclient.com-informational?logo=googlechrome&logoColor=white" alt="Website" /></a>
    <a href="https://docs.piliclient.com/"><img src="https://img.shields.io/badge/Docs-docs.piliclient.com-blue?logo=gitbook&logoColor=white" alt="Documentation" /></a>
    <a href="https://marketplace.visualstudio.com/items?itemName=PiliClient.pili-client"><img src="https://img.shields.io/badge/VS%20Marketplace-Pili%20Client-blue?logo=visual-studio-code" alt="Visual Studio Marketplace" /></a>
    <a href="https://open-vsx.org/extension/PiliClient/pili-client"><img src="https://img.shields.io/badge/Open%20VSX-Pili%20Client-purple?logo=eclipseide" alt="Open VSX" /></a>
    <a href="https://github.com/Pili-Tools/pili-client-support/releases"><img src="https://img.shields.io/badge/Release-v1.0.0-green" alt="Latest Release" /></a>
    <a href="LICENSE"><img src="https://img.shields.io/badge/License-Freeware-informational" alt="License" /></a>
  </p>
</div>

---

## ⚡ Overview

**Pili Client** is a lightweight, modern, and developer-friendly REST API client seamlessly embedded into **VS Code**, **Cursor**, **VSCodium**, **Windsurf**, and **Eclipse Theia**.

Unlike traditional API clients that store your requests in proprietary cloud accounts, Pili Client gives you a versatile hybrid architecture combining **global personal storage** and **Git-friendly workspace storage (`.pili-client/`)** directly on your local machine. This guarantees 100% data privacy, strict secret isolation, seamless team collaboration via Git, and zero cloud leaks.

<div align="center">
  <img src="assets/images/pili-client-home.png" alt="Pili Client Interface" width="100%" />
</div>

---

## ✨ Key Features

* 🚀 **Hybrid Storage & Git-Friendly:** Save collections and environments globally for personal use or directly inside your workspace repository (`.pili-client/`) to version control with your team via Git. Clean diffs with zero volatile timestamp pollution (*Diff Hygiene*).
* 🔒 **Zero Cloud Leak & Secret Isolation:** 100% offline and privacy-first. Sensitive tokens, credentials, and API keys are stored locally (`.secrets.json` or OS Keychain) without external cloud sync or vendor lock-in.
* 📜 **Advanced Scripting Engine (`pi.*` & `pm.*`):** Full pre-request and post-response test scripting in modern JavaScript (`async/await`) inside an isolated, secure VM sandbox. 100% compatible with Postman scripts (`pm.*` alias) and crypto utilities (`CryptoJS`).
* 🔄 **Frictionless Interoperability & Migration:** Instant cURL import/export (`Cmd+U`), full Postman collection import/export (v2.1 with scripts), Thunder Client compatibility, and OpenAPI 3.0 / Swagger export.
* 🧪 **Automated Collection Runner:** Run sequential request suites, data-driven tests with CSV/JSON files, visual assertions, and export standalone HTML reports or CI/CD-ready JUnit XML.
* 🎯 **Visual Assertion Builder:** Easily validate HTTP status codes, response times, headers, body content, and nested JSONPath values (`data.user.id`) without writing code.
* 🔐 **Comprehensive Auth & JWT Inspector:** Inherited auth, Bearer Token, Basic Auth, API Key, and complete OAuth 2.0 (Auth Code, Client Credentials, Password, Implicit). Includes a real-time visual JWT inspector (expiration, claims, algorithm).
* 🍪 **Cookie Jar & SSL/mTLS Certificates:** Persistent RFC 6265 cookie jar and dedicated manager for client mTLS certificates (PFX, PEM, CRT, KEY) with domain matching.
* 💻 **Code & Type Generator:** Instant request snippets for 25+ languages/libraries (Fetch, Axios, Python Requests/HTTPX, cURL, Go, Rust, PHP, etc.) and auto-generated strongly-typed models (TypeScript, Python Pydantic, C#, Go, Rust, Java, Dart, Swift).
* ⚡ **High-Performance Svelte 4 UI & Undici Engine:** Near-instant boot time, fluid reactivity, minimal memory footprint (~30MB), and native Node.js HTTP execution with zero CORS restrictions.
* 🔄 **Live Filesystem Sync:** Automatic filesystem watcher detects external changes and Git branch switches, instantly refreshing collections and environments.
* 🌍 **Native Multilingual Support:** Available in 6 languages: English, Spanish, German, French, Portuguese, and Simplified Chinese.

---

## 📦 Installation

### From VS Code / Cursor / Windsurf
1. Open the Extensions view (`Ctrl+Shift+X` or `Cmd+Shift+X`).
2. Search for `Pili Client`.
3. Click **Install**.

### From VSCodium / Open VSX
1. Open your extension manager.
2. Search for `Pili Client` from the Open VSX registry.
3. Click **Install**.

### Manual VSIX Installation
1. Download the latest `.vsix` from [Releases](https://github.com/Pili-Tools/pili-client-support/releases).
2. Run in terminal:
   ```bash
   code --install-extension pili-client-1.0.0.vsix
   ```
   *(Or drag the `.vsix` file into your editor's Extensions view).*

---

## 🚀 Quick Start

1. Open any project workspace (or an empty window) in VS Code or your favorite fork.
2. Click on the **Pili Client** icon in the Activity Bar (left sidebar).
3. Click **New Request** (`+`) or run the command palette (`Ctrl+Shift+P` / `Cmd+Shift+P`):
   ```
   Pili Client: Open HTTP Client
   ```
4. Enter your URL, choose an HTTP method (`GET`, `POST`, `PUT`, `DELETE`), configure headers/body, and hit **Send** (`Ctrl+Enter` / `Cmd+Enter`).

---

## 📁 File & Data Storage Locations

Pili Client supports a hybrid storage model:

1. **Workspace Storage (Git-Friendly):** Stored inside `.pili-client/` at the root of your project or repository. Ideal for sharing collections, folders, and environments with your team via Git.
2. **Global Storage (Personal):** Stored in your editor's global extension storage directory for private requests independent of any project:
   * **Windows:** `%APPDATA%\Code\User\globalStorage\PiliClient.pili-client`
   * **macOS:** `~/Library/Application Support/Code/User/globalStorage/PiliClient.pili-client`
   * **Linux:** `~/.config/Code/User/globalStorage/PiliClient.pili-client`
   * **VS Code Server (Linux / Remote):** `~/.vscode-server/data/User/globalStorage/PiliClient.pili-client`

> **Note:** If you are using editor forks such as **Cursor**, **VSCodium**, or **Windsurf**, the path automatically replaces `Code` with `Cursor`, `VSCodium`, etc.

### Internal Folder Structure

```text
.pili-client/ or PiliClient.pili-client/
├── environments/         # Shared environments (global.env.json, .env, JSON)
├── .secrets.json         # Sensitive values and local tokens (isolated in .gitignore)
├── .cookies.json         # Persistent Cookie Jar
├── .certificates.json    # SSL/mTLS certificates configuration
└── [Collection_Name]/    # Your collections and folders
    ├── _collection.json  # Collection-wide headers, auth & pre-scripts
    ├── Get_Users.pili.json
    └── Create_User.pili.json
```

---

## 🔮 Upcoming Features & Roadmap

We are continuously evolving **Pili Client** to be the fastest, cleanest, and most privacy-focused API client for your editor. Here is our official roadmap:

* 🚀 **Native GraphQL Client:** Interactive query and mutation builder, schema introspection, variables editor, and schema documentation explorer.
* ⚡ **Realtime Protocols (WebSocket & SSE):** Live streaming inspection, interactive `ws://` & `wss://` connections with frame history, and HTTP Server-Sent Events (`text/event-stream`).
* 🤖 **Pili CLI for CI/CD Pipelines:** Headless CLI runner (`pili run`) with JUnit/HTML reporters and exit codes for GitHub Actions, GitLab CI, Jenkins, and Docker containers.
* 📖 **API Documentation Generator:** One-click collection export to clean Markdown (compatible with VitePress, Docusaurus, Mintlify) or standalone interactive HTML documentation sites.
* 🎭 **Built-in Local Mock Server:** Embedded lightweight local HTTP mock server with configurable ports, simulated responses, and customizable network latency delays for offline frontend/QA development.

> 💬 **Want us to prioritize one of these features or have a suggestion?**  
> Let us know by opening a [Feature Request](https://github.com/Pili-Tools/pili-client-support/issues/new?template=feature_request.md)!

---

## 💬 Community & Support

This repository (`Pili-Tools/pili-client-support`) is the official public hub for user support, feedback, and issue tracking.

* 🌐 **Official Website:** [piliclient.com](https://piliclient.com/)
* 📖 **Documentation:** [docs.piliclient.com](https://docs.piliclient.com/)
* 🐛 **Report a Bug:** Found an issue? [Open a Bug Report](https://github.com/Pili-Tools/pili-client-support/issues/new?template=bug_report.md).
* 💡 **Feature Requests:** Have an idea to improve Pili Client? [Submit a Feature Request](https://github.com/Pili-Tools/pili-client-support/issues/new?template=feature_request.md).
* 📢 **Announcements & Releases:** Watch this repository to stay informed about new releases and updates.

---

## ☕ Support & Donations

Pili Client is completely free to use for personal, educational, and commercial purposes.

If Pili Client saves you time and makes your API development smoother, you can support its ongoing development:

* ☕ **Buy Me a Coffee / Ko-fi:** *(Link coming soon)*
* ⭐ **Star this repository** to help other developers discover Pili Client!

---

## 👨‍💻 Author & Credits

Pili Client is designed and developed with ❤️ by **Misael Arroyo** ([Pili Tools](https://github.com/Pili-Tools)).

---

## 📄 License

Pili Client is distributed as free-to-use proprietary software (Freeware) developed by **Misael Arroyo (Pili Tools)**. For full terms and conditions, see [LICENSE](LICENSE).
