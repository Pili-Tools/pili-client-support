<div align="center">
  <img src="assets/images/logo.svg" alt="Logo de Pili Client" width="128" height="128" />
  <h1>Pili Client</h1>
  <p><strong>Client HTTP/REST rapide, compatible Git et respectueux de la vie privée pour Visual Studio Code et ses dérivés.</strong></p>
  <p>
    <em>Développé avec ❤️ par <strong>Misael Arroyo</strong></em><br />
    <a href="https://ko-fi.com/piliclient"><img src="https://img.shields.io/badge/offrez--moi%20un%20caf%C3%A9-soutenir-yellow" alt="Soutenir" /></a>
  </p>

  <p>
    <a href="README.md">English</a> •
    <a href="README.es.md">Español</a> •
    <a href="README.de.md">Deutsch</a> •
    <a href="README.fr.md"><strong>Français</strong></a> •
    <a href="README.pt.md">Português</a> •
    <a href="README.zh-CN.md">简体中文</a>
  </p>

  <p>
    <a href="https://piliclient.com/"><img src="https://img.shields.io/badge/Site%20Web-piliclient.com-informational?logo=googlechrome&logoColor=white" alt="Site Web" /></a>
    <a href="https://docs.piliclient.com/"><img src="https://img.shields.io/badge/Docs-docs.piliclient.com-blue?logo=gitbook&logoColor=white" alt="Documentation" /></a>
    <a href="https://marketplace.visualstudio.com/items?itemName=PiliClient.pili-client"><img src="https://img.shields.io/badge/VS%20Marketplace-Pili%20Client-blue?logo=visual-studio-code" alt="Visual Studio Marketplace" /></a>
    <a href="https://open-vsx.org/extension/PiliClient/pili-client"><img src="https://img.shields.io/badge/Open%20VSX-Pili%20Client-purple?logo=eclipseide" alt="Open VSX" /></a>
    <a href="https://github.com/Pili-Tools/pili-client-support/releases"><img src="https://img.shields.io/badge/Release-v1.0.1-green" alt="Dernière version" /></a>
    <a href="LICENSE"><img src="https://img.shields.io/badge/Licence-Freeware-informational" alt="Licence" /></a>
  </p>
</div>

---

## ⚡ Présentation

**Pili Client** est un client d'API REST moderne, rapide et conçu pour les développeurs, intégré à **VS Code**, **Cursor**, **VSCodium**, **Windsurf** et **Eclipse Theia**.

Contrairement aux clients d'API traditionnels qui stockent vos données sur des serveurs cloud propriétaires, Pili Client propose une architecture hybride polyvalente combinant **stockage personnel global** et **stockage de workspace local versionable avec Git (`.pili-client/`)** directement sur votre machine. Cela garantit 100% de confidentialité des données, une isolation stricte des secrets, une collaboration d'équipe fluide via Git et aucune fuite vers le cloud.

<div align="center">
  <img src="assets/images/pili-client-home.png" alt="Interface de Pili Client" width="100%" />
</div>

---

## ✨ Fonctionnalités Principales

* 🚀 **Stockage Hybride & Compatible Git :** Sauvegardez vos collections et environnements de manière globale pour un usage personnel ou directement dans le dépôt de votre projet (`.pili-client/`) pour le versionnement en équipe via Git. Des diffs propres sans horodatages volatils polluants (*Diff Hygiene*).
* 🔒 **Zéro Fuite Cloud & Isolation des Secrets :** 100% hors ligne et axé sur la confidentialité. Vos jetons sensibles, mots de passe et clés d'API restent stockés localement (`.secrets.json` ou trousseau de clés de l'OS) sans synchronisation externe ni verrouillage propriétaire.
* 📜 **Moteur de Scripts Avancé (`pi.*` & `pm.*`) :** Scripting complet avant requête (Pre-Request) et après réponse (Tests) en JavaScript moderne (`async/await`) dans un bac à sable VM sécurisé et isolé. 100% compatible avec les scripts Postman (alias `pm.*`) et fonctions cryptographiques (`CryptoJS`).
* 🔄 **Interopérabilité & Migration Fluides :** Import/export instantané de cURL (`Cmd+U`), import/export complet de collections Postman (v2.1 avec scripts), compatibilité Thunder Client et export OpenAPI 3.0 / Swagger.
* 🧪 **Exécuteur de Collections Automatisé (Collection Runner) :** Exécutez des suites de requêtes séquentielles, des tests pilotés par les données (Data-Driven Testing) avec des fichiers CSV/JSON, des assertions visuelles et exportez des rapports HTML ou JUnit XML pour l'intégration continue.
* 🎯 **Constructeur Visuel d'Assertions :** Validez les codes de statut HTTP, temps de réponse, en-têtes, corps de réponse et valeurs JSONPath spécifiques (`data.user.id`) sans écrire de code.
* 🔐 **Authentification Complète & Inspecteur Visuel de JWT :** Authentification héritée, Bearer Token, Basic Auth, API Key et OAuth 2.0 complet (Authorization Code, Client Credentials, Password, Implicit). Inclut un inspecteur visuel de JWT en temps réel (expiration, permissions, en-têtes).
* 🍪 **Cookie Jar & Certificats SSL/mTLS :** Gestionnaire de cookies conforme au standard RFC 6265 et gestionnaire dédié pour certificats mTLS clients (PFX, PEM, CRT, KEY) avec filtrage par domaine.
* 💻 **Générateur de Code et de Types :** Génération instantanée d'extraits de code pour plus de 25 langages/bibliothèques (Fetch, Axios, Python Requests/HTTPX, cURL, Go, Rust, PHP, etc.) et modèles fortement typés automatiques (TypeScript, Python Pydantic, C#, Go, Rust, Java, Dart, Swift).
* ⚡ **Interface Rapide en Svelte 4 & Moteur Undici :** Démarrage instantané, réactivité fluide, empreinte mémoire minimale (~30Mo) et moteur d'exécution HTTP natif Node.js sans restrictions CORS.
* 🔄 **Synchronisation en Direct du Système de Fichiers :** Surveillance automatique des modifications externes et des changements de branches Git avec actualisation immédiate de l'arborescence.
* 🌍 **Support Multilingue Natif (i18n) :** Entièrement traduit en 6 langues : Français, Anglais, Espagnol, Allemand, Portugais et Chinois simplifié.

---

## 📦 Installation

### Depuis VS Code / Cursor / Windsurf
1. Ouvrez le panneau des extensions (`Ctrl+Shift+X` ou `Cmd+Shift+X`).
2. Recherchez `Pili Client`.
3. Cliquez sur **Installer**.

### Depuis VSCodium / Open VSX
1. Ouvrez le gestionnaire d'extensions.
2. Recherchez `Pili Client` sur Open VSX et installez-le.

---

## 📁 Emplacement des Fichiers et Stockage

Pili Client prend en charge un modèle de stockage hybride :

1. **Stockage de Workspace (Compatible Git) :** Enregistré dans le dossier `.pili-client/` à la racine de votre projet ou dépôt. Idéal pour le travail en équipe avec Git.
2. **Stockage Global (Personnel) :** Enregistré dans le répertoire de stockage global de VS Code pour des requêtes privées et indépendantes de tout projet :
   * **Windows :** `%APPDATA%\Code\User\globalStorage\PiliClient.pili-client`
   * **macOS :** `~/Library/Application Support/Code/User/globalStorage/PiliClient.pili-client`
   * **Linux :** `~/.config/Code/User/globalStorage/PiliClient.pili-client`
   * **VS Code Server (Linux / Remote) :** `~/.vscode-server/data/User/globalStorage/PiliClient.pili-client`

> **Remarque :** Si vous utilisez des forks comme **Cursor**, **VSCodium** ou **Windsurf**, le chemin remplace automatiquement `Code` par le nom de l'éditeur correspondant.

---

## 🔮 Prochaines Fonctionnalités & Roadmap

Nous développons continuellement **Pili Client** pour en faire le client API le plus rapide, propre et respectueux de la vie privée pour votre éditeur. Voici notre feuille de route officielle :

* 🚀 **Client GraphQL Natif :** Constructeur interactif de requêtes et mutations, introspection automatique de schémas, éditeur de variables et explorateur de documentation intégré.
* ⚡ **Protocoles Temps Réel (WebSocket & SSE) :** Inspection de flux en direct, connexions interactives `ws://` et `wss://` avec historique des frames et événements HTTP Server-Sent Events (`text/event-stream`).
* 🤖 **Pili CLI pour Pipelines de CI/CD :** Exécuteur en ligne de commande headless (`pili run`) avec rapports JUnit/HTML et codes de sortie pour GitHub Actions, GitLab CI, Jenkins et conteneurs Docker.
* 📖 **Générateur de Documentation API :** Exportation en un clic de vos collections vers du Markdown propre (compatible VitePress, Docusaurus, Mintlify) ou vers des sites web de documentation HTML interactifs autonomes.
* 🎭 **Serveur de Mocks Local Intégré :** Serveur HTTP local léger intégré avec ports configurables, réponses simulées et latence réseau personnalisable pour le développement frontend/QA hors ligne.

> 💬 **Vous souhaitez que nous priorisions une fonctionnalité ou avez une idée ?**  
> Faites-le nous savoir en ouvrant une [Demande de fonctionnalité](https://github.com/Pili-Tools/pili-client-support/issues/new?template=feature_request.md) !

---

## 💬 Communauté & Support

* 🌐 **Site Web Officiel :** [piliclient.com](https://piliclient.com/)
* 📖 **Documentation :** [docs.piliclient.com](https://docs.piliclient.com/)
* 🐛 **Signaler un bug :** [Ouvrir un rapport](https://github.com/Pili-Tools/pili-client-support/issues/new?template=bug_report.md)
* 💡 **Proposer une amélioration :** [Soumettre une idée](https://github.com/Pili-Tools/pili-client-support/issues/new?template=feature_request.md)

---

## 👨‍💻 Auteur & Crédits

Pili Client est conçu et développé avec ❤️ par **Misael Arroyo** ([Pili Tools](https://github.com/Pili-Tools)).

---

## 📄 Licence

Pili Client est distribué en tant que logiciel propriétaire gratuit (Freeware) développé par **Misael Arroyo (Pili Tools)**. Voir [LICENSE](LICENSE).
