<div align="center">
  <img src="assets/images/logo.svg" alt="Pili Client Logo" width="128" height="128" />
  <h1>Pili Client</h1>
  <p><strong>Schneller, Git-freundlicher und datenschutzorientierter HTTP/REST-Client für Visual Studio Code und Forks.</strong></p>
  <p>
    <em>Entwickelt mit ❤️ von <strong>Misael Arroyo</strong></em><br />
    <a href="https://ko-fi.com/piliclient"><img src="https://img.shields.io/badge/spendier%20mir%20einen%20kaffee-spenden-yellow" alt="Spenden" /></a>
  </p>

  <p>
    <a href="README.md">English</a> •
    <a href="README.es.md">Español</a> •
    <a href="README.de.md"><strong>Deutsch</strong></a> •
    <a href="README.fr.md">Français</a> •
    <a href="README.pt.md">Português</a> •
    <a href="README.zh-CN.md">简体中文</a>
  </p>

  <p>
    <a href="https://piliclient.com/"><img src="https://img.shields.io/badge/Website-piliclient.com-informational?logo=googlechrome&logoColor=white" alt="Website" /></a>
    <a href="https://docs.piliclient.com/"><img src="https://img.shields.io/badge/Docs-docs.piliclient.com-blue?logo=gitbook&logoColor=white" alt="Dokumentation" /></a>
    <a href="https://marketplace.visualstudio.com/items?itemName=PiliClient.pili-client"><img src="https://img.shields.io/badge/VS%20Marketplace-Pili%20Client-blue?logo=visual-studio-code" alt="Visual Studio Marketplace" /></a>
    <a href="https://open-vsx.org/extension/PiliClient/pili-client"><img src="https://img.shields.io/badge/Open%20VSX-Pili%20Client-purple?logo=eclipseide" alt="Open VSX" /></a>
    <a href="https://github.com/Pili-Tools/pili-client-support/releases"><img src="https://img.shields.io/badge/Release-v1.0.2-green" alt="Aktuelle Version" /></a>
    <a href="LICENSE"><img src="https://img.shields.io/badge/Lizenz-Freeware-informational" alt="Lizenz" /></a>
  </p>
</div>

---

## ⚡ Übersicht

**Pili Client** ist ein leichtgewichtiger, moderner REST-API-Client für Entwickler, der direkt in **VS Code**, **Cursor**, **VSCodium**, **Windsurf** und **Eclipse Theia** integriert ist.

Im Gegensatz zu herkömmlichen API-Clients, die Anfragen in proprietären Cloud-Diensten speichern, bietet Pili Client eine vielseitige hybride Architektur aus **globalem persönlichem Speicher** und **Git-freundlichem Workspace-Speicher (`.pili-client/`)** direkt auf Ihrem lokalen Rechner. Dies garantiert 100% Datenschutz, strikte Geheimnistrennung, nahtlose Teamzusammenarbeit über Git und keinerlei Cloud-Leaks.

<div align="center">
  <img src="assets/images/pili-client-home.png" alt="Pili Client Benutzeroberfläche" width="100%" />
</div>

---

## ✨ Hauptfunktionen

* 🚀 **Hybrider Speicher & Git-Friendly:** Speichern Sie Sammlungen und Umgebungen global für den persönlichen Gebrauch oder direkt im Projekt-Repository (`.pili-client/`), um sie mit Ihrem Team über Git zu versionieren. Saubere Diffs ohne flüchtige Zeitstempel (*Diff Hygiene*).
* 🔒 **Keine Cloud-Leaks & Geheimnis-Trennung:** 100% lokal und offline. Sensible API-Schlüssel, Passwörter und Tokens liegen sicher auf Ihrem Rechner (`.secrets.json` oder OS-Schlüsselbund), ohne Cloud-Zwang oder Vendor Lock-in.
* 📜 **Fortschrittliche Scripting-Engine (`pi.*` & `pm.*`):** Pre-Request- und Test-Skripte in modernem JavaScript (`async/await`) in einer isolierten, sicheren VM-Sandbox. 100% kompatibel mit Postman-Skripten (`pm.*`-Alias) und Krypto-Dienstprogrammen (`CryptoJS`).
* 🔄 **Reibungslose Interoperabilität & Migration:** cURL-Import/-Export (`Cmd+U`), vollständiger Postman-Import/-Export (v2.1 inklusive Skripten), Thunder Client-Kompatibilität und OpenAPI 3.0 / Swagger-Export.
* 🧪 **Automatisierter Collection Runner:** Sequenzielle Ausführung, datengesteuerte Tests mit CSV/JSON, visuelle Assertionen und Export professioneller HTML- oder JUnit-XML-Berichte für CI/CD.
* 🎯 **Visueller Assertion-Builder:** Validieren Sie HTTP-Statuscodes, Antwortzeiten, Header, Antworttexte und verschachtelte JSONPath-Pfade (`data.user.id`) ganz ohne Code.
* 🔐 **Umfassende Authentifizierung & Visueller JWT-Inspector:** Vererbung, Bearer Token, Basic Auth, API Key und vollständiges OAuth 2.0 (Authorization Code, Client Credentials, Password, Implicit). Integrierter Echtzeit-JWT-Inspector (Ablaufdatum, Claims, Algorithmus).
* 🍪 **Cookie Jar & SSL/mTLS-Zertifikate:** Persistenter RFC 6265 Cookie-Speicher und dedizierter Manager für mTLS-Client-Zertifikate (PFX, PEM, CRT, KEY) mit Domain-Filterung.
* 💻 **Code- und Typengenerator:** Sofortige Code-Snippets für über 25 Sprachen/Bibliotheken (Fetch, Axios, Python Requests/HTTPX, cURL, Go, Rust, PHP usw.) und automatische Typdefinitionen (TypeScript, Python Pydantic, C#, Go, Rust, Java, Dart, Swift).
* ⚡ **Schnelle Svelte 4-Oberfläche & Undici-Engine:** Nahezu verzögerungsfreier Start, flüssige Reaktivität, minimaler Speicherverbrauch (~30MB) und nativer Node.js-HTTP-Prozess ohne CORS-Einschränkungen.
* 🔄 **Echtzeit-Synchronisierung:** Dateisystem-Watcher erkennt externe Änderungen und Git-Branch-Wechsel automatisch.
* 🌍 **Native Mehrsprachigkeit:** Verfügbar in Deutsch, Englisch, Spanisch, Französisch, Portugiesisch und vereinfachtem Chinesisch.

---

## 📦 Installation

### Über VS Code / Cursor / Windsurf
1. Erweiterungs-Ansicht öffnen (`Ctrl+Shift+X` bzw. `Cmd+Shift+X`).
2. Nach `Pili Client` suchen.
3. Auf **Installieren** klicken.

### Über VSCodium / Open VSX
1. Open VSX Erweiterungsmanager öffnen.
2. Nach `Pili Client` suchen und **Installieren** wählen.

---

## 📁 Speicherorte der Dateien

Pili Client unterstützt ein hybrides Speichermodell:

1. **Workspace-Speicher (Git-Friendly):** Gespeichert im Verzeichnis `.pili-client/` im Stammverzeichnis Ihres Projekts oder Repositories. Ideal für Teamarbeit über Git.
2. **Globaler Speicher (Persönlich):** Gespeichert im globalen VS Code-Speicherverzeichnis für private, projektunabhängige Anfragen:
   * **Windows:** `%APPDATA%\Code\User\globalStorage\PiliClient.pili-client`
   * **macOS:** `~/Library/Application Support/Code/User/globalStorage/PiliClient.pili-client`
   * **Linux:** `~/.config/Code/User/globalStorage/PiliClient.pili-client`
   * **VS Code Server (Linux / Remote):** `~/.vscode-server/data/User/globalStorage/PiliClient.pili-client`

> **Hinweis:** Bei Verwendung von Forks wie **Cursor**, **VSCodium** oder **Windsurf** ersetzt der Pfad `Code` automatisch durch den Namen des jeweiligen Editors.

---

## 🔮 Geplante Funktionen & Roadmap

Wir entwickeln **Pili Client** kontinuierlich weiter, um den schnellsten, saubersten und datenschutzfreundlichsten API-Client für deinen Editor bereitzustellen. Hier ist unsere offizielle Roadmap:

* 🚀 **Nativer GraphQL-Client:** Interaktiver Query- und Mutation-Builder, automatische Schema-Introspektion, Variablen-Editor und integrierter Dokumentations-Explorer.
* ⚡ **Echtzeit-Protokolle (WebSocket & SSE):** Live-Streaming-Analyse, interaktive `ws://`- und `wss://`-Verbindungen mit Frame-Verlauf sowie HTTP Server-Sent Events (`text/event-stream`).
* 🤖 **Pili CLI für CI/CD-Pipelines:** Headless-Kommandozeilen-Runner (`pili run`) mit JUnit/HTML-Reportern und Exit-Codes für GitHub Actions, GitLab CI, Jenkins und Docker-Container.
* 📖 **API-Dokumentationsgenerator:** Sammlungs-Export mit einem Klick in sauberes Markdown (kompatibel mit VitePress, Docusaurus, Mintlify) oder als eigenständige interaktive HTML-Dokumentation.
* 🎭 **Integrierter lokaler Mock-Server:** Eingebetteter leichtgewichtiger HTTP-Mock-Server mit konfigurierbaren Ports, simulierten Antworten und anpassbarer Netzwerklatenz für die Offline-Entwicklung von Frontend und QA.

> 💬 **Möchtest du, dass wir einer Funktion Priorität einräumen, oder hast du eine Idee?**  
> Lass es uns wissen und erstelle einen [Feature-Wunsch](https://github.com/Pili-Tools/pili-client-support/issues/new?template=feature_request.md)!

---

## 💬 Community & Support

* 🌐 **Offizielle Website:** [piliclient.com](https://piliclient.com/)
* 📖 **Dokumentation:** [docs.piliclient.com](https://docs.piliclient.com/)
* 🐛 **Fehler melden:** [Issue erstellen](https://github.com/Pili-Tools/pili-client-support/issues/new?template=bug_report.md)
* 💡 **Funktionswünsche:** [Vorschlag einreichen](https://github.com/Pili-Tools/pili-client-support/issues/new?template=feature_request.md)

---

## 👨‍💻 Autor & Credits

Pili Client wird mit ❤️ von **Misael Arroyo** ([Pili Tools](https://github.com/Pili-Tools)) entworfen und entwickelt.

---

## 📄 Lizenz

Pili Client wird als kostenlose proprietäre Software (Freeware) von **Misael Arroyo (Pili Tools)** bereitgestellt. Siehe [LICENSE](LICENSE).
