<div align="center">
  <img src="assets/images/logo.svg" alt="Logo de Pili Client" width="128" height="128" />
  <h1>Pili Client</h1>
  <p><strong>Cliente HTTP/REST rápido, amigable con Git y respetuoso de la privacidad para Visual Studio Code y forks.</strong></p>
  <p>
    <em>Desarrollado con ❤️ por <strong>Misael Arroyo</strong></em><br />
    <a href="https://ko-fi.com/piliclient"><img src="https://img.shields.io/badge/inv%C3%ADtame%20un%20caf%C3%A9-donar-yellow" alt="Donar" /></a>
  </p>

  <p>
    <a href="README.md">English</a> •
    <a href="README.es.md"><strong>Español</strong></a> •
    <a href="README.de.md">Deutsch</a> •
    <a href="README.fr.md">Français</a> •
    <a href="README.pt.md">Português</a> •
    <a href="README.zh-CN.md">简体中文</a>
  </p>

  <p>
    <a href="https://piliclient.com/"><img src="https://img.shields.io/badge/Sitio%20Web-piliclient.com-informational?logo=googlechrome&logoColor=white" alt="Sitio Web" /></a>
    <a href="https://docs.piliclient.com/"><img src="https://img.shields.io/badge/Docs-docs.piliclient.com-blue?logo=gitbook&logoColor=white" alt="Documentación" /></a>
    <a href="https://marketplace.visualstudio.com/items?itemName=PiliClient.pili-client"><img src="https://img.shields.io/badge/VS%20Marketplace-Pili%20Client-blue?logo=visual-studio-code" alt="Visual Studio Marketplace" /></a>
    <a href="https://open-vsx.org/extension/PiliClient/pili-client"><img src="https://img.shields.io/badge/Open%20VSX-Pili%20Client-purple?logo=eclipseide" alt="Open VSX" /></a>
    <a href="https://github.com/Pili-Tools/pili-client-support/releases"><img src="https://img.shields.io/badge/Release-v1.0.1-green" alt="Última versión" /></a>
    <a href="LICENSE"><img src="https://img.shields.io/badge/Licencia-Freeware-informational" alt="Licencia" /></a>
  </p>
</div>

---

## ⚡ Visión General

**Pili Client** es un cliente de APIs REST ligero, moderno y pensado para desarrolladores, integrado directamente en **VS Code**, **Cursor**, **VSCodium**, **Windsurf** y **Eclipse Theia**.

A diferencia de los clientes de APIs tradicionales que almacenan tus peticiones en cuentas propietarias en la nube, Pili Client te ofrece una versátil arquitectura híbrida que combina **almacenamiento personal global** y **almacenamiento local en tu workspace versionable en Git (`.pili-client/`)** en tu propia máquina. Esto garantiza 100% privacidad de datos, estricto aislamiento de secretos, colaboración en equipo fluida vía Git y cero fugas a la nube.

<div align="center">
  <img src="assets/images/pili-client-home.png" alt="Interfaz de Pili Client" width="100%" />
</div>

---

## ✨ Características Principales

* 🚀 **Almacenamiento Híbrido y Git-Friendly:** Guarda tus colecciones y entornos de forma global para uso personal o directamente en tu repositorio (`.pili-client/`) para versionar en equipo mediante Git. Cero contaminación de marcas de tiempo volátiles en tus commits (*Diff Hygiene*).
* 🔒 **Cero fugas a la nube y aislamiento de secretos:** 100% local y fuera de línea. Las credenciales sensibles, tokens y claves API se aíslan localmente (`.secrets.json` o en el llavero seguro del sistema operativo) sin sincronizaciones externas ni dependencias de cuentas en la nube.
* 📜 **Motor Avanzado de Scripts (`pi.*` & `pm.*`):** Automatización completa antes del envío (Pre-Request) y validación posterior (Tests) en JavaScript moderno (`async/await`) dentro de un entorno seguro y aislado (Node.js VM). 100% compatible con scripts de Postman (`alias pm.*`) y utilidades criptográficas (`CryptoJS`).
* 🔄 **Interoperabilidad y Migración sin Fricción:** Importación y exportación instantánea de cURL (`Cmd+U`), importación/exportación de colecciones Postman (v2.1 conservando scripts), compatibilidad con Thunder Client y exportación a especificación OpenAPI 3.0 / Swagger.
* 🧪 **Collection Runner Automatizado:** Ejecuta baterías de peticiones en secuencia, realiza pruebas basadas en datos (Data-Driven Testing) con archivos CSV o JSON, evalúa aserciones visuales y exporta reportes interactivos en HTML o JUnit XML para integración continua.
* 🎯 **Constructor Visual de Aserciones:** Valida códigos de estado HTTP, tiempos de respuesta, cabeceras, cuerpo de respuesta y valores específicos vía JSONPath (`data.user.id`) con operadores visuales sin necesidad de programar.
* 🔐 **Autenticación Integral e Inspector Visual de JWT:** Soporte para autenticación heredada, Bearer Token, Basic Auth, API Key y OAuth 2.0 completo (Authorization Code, Client Credentials, Password, Implicit). Incluye inspector visual de JWT en tiempo real con decodificación de cabeceras, payload, validación de caducidad y claims.
* 🍪 **Cookie Jar Persistente y Certificados SSL/mTLS:** Gestión transparente de cookies de sesión RFC 6265 y administrador dedicado para certificados de cliente mTLS (PFX, PEM, CRT, KEY) con asociación por máscara de dominio.
* 💻 **Generador de Código y Tipos Fuertes:** Exporta peticiones a snippets de código en más de 25 combinaciones de lenguajes y librerías (Fetch, Axios, Python Requests/HTTPX, cURL, Go, Rust, PHP, etc.) y genera modelos e interfaces fuertemente tipadas (TypeScript, Python Pydantic, C#, Go, Rust, Java, Dart, Swift).
* ⚡ **Interfaz de Alto Rendimiento en Svelte 4 y Motor Undici:** Arranque casi instantáneo, reactividad total, consumo ultrabajo de memoria (~30MB frente a más de 500MB en clientes basados en Electron) y ejecución HTTP nativa en Node.js sin bloqueos de CORS.
* 🔄 **Sincronización en Vivo del Sistema de Archivos:** Observador automático que detecta cambios externos y alternancias de ramas en Git, actualizando el árbol de colecciones y entornos en tiempo real.
* 🌍 **Soporte Multilingüe Nativo (i18n):** Traducido al 100% a 6 idiomas: Español, Inglés, Alemán, Francés, Portugués y Chino Simplificado.

---

## 📦 Instalación

### Desde VS Code / Cursor / Windsurf
1. Abre la vista de Extensiones (`Ctrl+Shift+X` o `Cmd+Shift+X`).
2. Busca `Pili Client`.
3. Haz clic en **Instalar**.

### Desde VSCodium / Open VSX
1. Abre el gestor de extensiones.
2. Busca `Pili Client` desde el registro de Open VSX.
3. Haz clic en **Instalar**.

### Instalación Manual (.VSIX)
1. Descarga el paquete `.vsix` más reciente desde [Releases](https://github.com/Pili-Tools/pili-client-support/releases).
2. Ejecuta en tu terminal:
   ```bash
   code --install-extension pili-client-1.0.1.vsix
   ```
   *(O arrastra el archivo `.vsix` hacia la vista de Extensiones de tu editor).*

---

## 🚀 Inicio Rápido

1. Abre cualquier carpeta o proyecto (o una ventana vacía) en VS Code o tu editor favorito.
2. Haz clic en el icono de **Pili Client** en la Barra de Actividad (barra lateral izquierda).
3. Haz clic en **Nueva Petición** (`+`) o abre la paleta de comandos (`Ctrl+Shift+P` / `Cmd+Shift+P`):
   ```
   Pili Client: Abrir Cliente HTTP
   ```
4. Escribe la URL, selecciona el método HTTP (`GET`, `POST`, `PUT`, `DELETE`), configura cabeceras o cuerpo y presiona **Enviar** (`Ctrl+Enter` / `Cmd+Enter`).

---

## 📁 Ubicación de Archivos y Almacenamiento

Pili Client admite un modelo de almacenamiento híbrido:

1. **Almacenamiento de Workspace (Git-Friendly):** Guardado en la carpeta `.pili-client/` en la raíz de tu proyecto o repositorio. Ideal para versionar y compartir colecciones, peticiones y entornos con tu equipo mediante Git.
2. **Almacenamiento Global (Personal):** Almacenado en el directorio oficial de almacenamiento global de extensiones de VS Code para pruebas privadas e independientes:
   * **Windows:** `%APPDATA%\Code\User\globalStorage\PiliClient.pili-client`
   * **macOS:** `~/Library/Application Support/Code/User/globalStorage/PiliClient.pili-client`
   * **Linux:** `~/.config/Code/User/globalStorage/PiliClient.pili-client`
   * **VS Code Server (Linux / Remoto):** `~/.vscode-server/data/User/globalStorage/PiliClient.pili-client`

> **Nota:** Si utilizas forks como **Cursor**, **VSCodium** o **Windsurf**, la ruta reemplaza automáticamente `Code` por `Cursor`, `VSCodium`, etc.

### Estructura Interna de Carpetas

```text
.pili-client/ o PiliClient.pili-client/
├── environments/         # Entornos compartidos (global.env.json, .env, JSON)
├── .secrets.json         # Valores sensibles y tokens locales (aislados en .gitignore)
├── .cookies.json         # Gestor persistente de Cookies (Cookie Jar)
├── .certificates.json    # Configuración de certificados SSL/mTLS
└── [Nombre_Colección]/   # Tus colecciones y subcarpetas
    ├── _collection.json  # Ajustes de colección (headers, scripts, auth)
    ├── Obtener_Usuarios.pili.json
    └── Crear_Usuario.pili.json
```

---

## 🔮 Próximas Novedades y Roadmap

Trabajamos de forma constante para que **Pili Client** sea el cliente API más rápido, limpio y privado para tu editor. Esta es nuestra hoja de ruta oficial:

* 🚀 **Soporte Nativo para GraphQL:** Constructor interactivo de queries y mutations, introspección automática de esquemas, editor de variables y explorador de documentación integrada.
* ⚡ **Protocolos en Tiempo Real (WebSocket & SSE):** Inspección de streaming en vivo, conexiones interactivas `ws://` y `wss://` con historial de frames y eventos HTTP Server-Sent Events (`text/event-stream`).
* 🤖 **Pili CLI para Pipelines de CI/CD:** Ejecutor por línea de comandos sin interfaz gráfica (`pili run`) con reportes JUnit/HTML y códigos de salida para GitHub Actions, GitLab CI, Jenkins y contenedores Docker.
* 📖 **Generador de Documentación de APIs:** Exportación a 1 clic de colecciones a Markdown limpio (compatible con VitePress, Docusaurus, Mintlify) o a páginas web HTML interactivas autónomas.
* 🎭 **Servidor de Mocks Local Integrado:** Servidor HTTP local ligero embebido con puerto configurable, respuestas simuladas y latencia de red ajustable para desarrollo frontend/QA offline.

> 💬 **¿Quieres que prioricemos alguna de estas funciones o tienes una sugerencia?**  
> ¡Cuéntanos abriendo una [Solicitud de Funcionalidad](https://github.com/Pili-Tools/pili-client-support/issues/new?template=feature_request.md)!

---

## 💬 Comunidad y Soporte

Este repositorio (`Pili-Tools/pili-client-support`) es el canal oficial para soporte al usuario, feedback y seguimiento de problemas.

* 🌐 **Sitio Web Oficial:** [piliclient.com](https://piliclient.com/)
* 📖 **Documentación:** [docs.piliclient.com](https://docs.piliclient.com/)
* 🐛 **Reportar un Error:** ¿Encontraste un problema? [Abre un Reporte de Error](https://github.com/Pili-Tools/pili-client-support/issues/new?template=bug_report.md).
* 💡 **Solicitar Funcionalidades:** ¿Tienes una sugerencia de mejora? [Envía una Solicitud](https://github.com/Pili-Tools/pili-client-support/issues/new?template=feature_request.md).
* 📢 **Novedades y Versiones:** Sigue este repositorio para recibir notificaciones sobre nuevas versiones y actualizaciones.

---

## ☕ Soporte y Donaciones

Pili Client es completamente gratuito tanto para uso personal como educativo y comercial.

Si Pili Client te resulta útil y agiliza tu desarrollo diario de APIs, puedes apoyar su mantenimiento continuo:

* ☕ **Buy Me a Coffee / Ko-fi:** *(Enlace disponible próximamente)*
* ⭐ **Dale una estrella a este repositorio** para dar a conocer Pili Client a otros desarrolladores.

---

## 👨‍💻 Autor y Créditos

Pili Client es diseñado y desarrollado con ❤️ por **Misael Arroyo** ([Pili Tools](https://github.com/Pili-Tools)).

---

## 📄 Licencia

Pili Client se distribuye bajo una licencia de software propietario gratuito (Freeware) desarrollado por **Misael Arroyo (Pili Tools)**. Para consultar los términos completos, consulta [LICENSE](LICENSE).
