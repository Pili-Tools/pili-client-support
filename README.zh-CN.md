<div align="center">
  <img src="assets/images/logo.svg" alt="Pili Client 图标" width="128" height="128" />
  <h1>Pili Client</h1>
  <p><strong>专为 Visual Studio Code 及衍生编辑器打造的快速、Git 友好且注重隐私的 HTTP/REST 客户端。</strong></p>
  <p>
    <em>由 <strong>Misael Arroyo</strong> 用 ❤️ 开发</em><br />
    <a href="https://ko-fi.com/piliclient"><img src="https://img.shields.io/badge/%E8%AF%B7%E6%88%91%E5%96%9D%E6%9D%AF%E5%92%96%E5%95%A1-%E8%B5%9E%E5%8A%A9-yellow" alt="赞助" /></a>
  </p>

  <p>
    <a href="README.md">English</a> •
    <a href="README.es.md">Español</a> •
    <a href="README.de.md">Deutsch</a> •
    <a href="README.fr.md">Français</a> •
    <a href="README.pt.md">Português</a> •
    <a href="README.zh-CN.md"><strong>简体中文</strong></a>
  </p>

  <p>
    <a href="https://piliclient.com/"><img src="https://img.shields.io/badge/%E5%AE%98%E7%BD%91-piliclient.com-informational?logo=googlechrome&logoColor=white" alt="官方网站" /></a>
    <a href="https://docs.piliclient.com/"><img src="https://img.shields.io/badge/%E6%96%87%E6%A1%A3-docs.piliclient.com-blue?logo=gitbook&logoColor=white" alt="使用文档" /></a>
    <a href="https://marketplace.visualstudio.com/items?itemName=PiliClient.pili-client"><img src="https://img.shields.io/badge/VS%20Marketplace-Pili%20Client-blue?logo=visual-studio-code" alt="Visual Studio Marketplace" /></a>
    <a href="https://open-vsx.org/extension/PiliClient/pili-client"><img src="https://img.shields.io/badge/Open%20VSX-Pili%20Client-purple?logo=eclipseide" alt="Open VSX" /></a>
    <a href="https://github.com/Pili-Tools/pili-client-support/releases"><img src="https://img.shields.io/badge/Release-v1.0.2-green" alt="最新版本" /></a>
    <a href="LICENSE"><img src="https://img.shields.io/badge/许可-免费专有软件-informational" alt="许可证" /></a>
  </p>
</div>

---

## ⚡ 概述

**Pili Client** 是一款轻量、现代且专为开发者设计的 REST API 客户端，深度集成于 **VS Code**、**Cursor**、**VSCodium**、**Windsurf** 和 **Eclipse Theia**。

不同于将您的请求数据存储在专有云端的传统 API 工具，Pili Client 采用灵活的双模混合存储架构，将**全局个人存储**与**工作区本地代码仓库存储（`.pili-client/`）**完美结合，数据直接保存在您的本地设备上。这既能保障 100% 的数据隐私与敏感信息隔离，又能通过 Git 实现流畅的团队协作，杜绝云端泄露风险。

<div align="center">
  <img src="assets/images/pili-client-home.png" alt="Pili Client 界面预览" width="100%" />
</div>

---

## ✨ 核心特性

* 🚀 **混合存储与 Git 友好：** 支持全局个人存储与工作区本地仓库存储（`.pili-client/`）并存，便于团队通过 Git 进行版本控制与协作。严格遵循 Diff Hygiene 规范，杜绝无意义的时间戳变更污染 Git 提交。
* 🔒 **零云端泄露与安全凭证隔离：** 100% 本地离线使用。敏感 Token、密码与 API Key 本地安全隔离（`.secrets.json` 或操作系统凭证钥匙串），无外部云端同步与厂商绑定风险。
* 📜 **高级脚本引擎 (`pi.*` & `pm.*`)：** 支持使用现代 JavaScript (`async/await`) 编写请求前置脚本（Pre-Request）与响应测试断言（Tests），在隔离且安全的 Node.js VM 沙箱中运行。100% 兼容 Postman 脚本（`pm.*` 别名）及内置加密库（`CryptoJS`）。
* 🔄 **无缝互操作性与数据迁移：** 支持一键导入导出 cURL (`Cmd+U`)、完整导入导出 Postman 集合（v2.1，完整保留测试脚本）、Thunder Client 格式兼容以及导出 OpenAPI 3.0 / Swagger 规范。
* 🧪 **自动化集合测试运行器（Collection Runner）：** 支持请求批量有序执行、基于 CSV/JSON 数据的驱动测试（Data-Driven Testing）、可视化断言校验，并可一键导出交互式 HTML 报告及 CI/CD 专用的 JUnit XML 报告。
* 🎯 **可视化断言构建器：** 无需编写脚本即可轻松校验 HTTP 状态码、响应耗时、响应头、响应体内容及嵌套 JSONPath 路径值（如 `data.user.id`）。
* 🔐 **全功能认证与可视化 JWT 解析器：** 支持集合继承认证、Bearer Token、Basic Auth、API Key 以及完整的 OAuth 2.0（授权码模式、客户端凭证、密码模式与隐式模式）。内置实时 JWT 检查器，自动解码 Header/Payload 并计算过期状态与权限声明。
* 🍪 **持久化 Cookie Jar 与 SSL/mTLS 客户端证书：** 符合 RFC 6265 标准的会话 Cookie 自动管理，并提供针对 mTLS 双向认证证书（PFX、PEM、CRT、KEY）的独立管理面板与域名匹配规则。
* 💻 **代码与强类型模型生成：** 支持将请求导出为 25+ 种语言与库的代码片段（Fetch、Axios、Python Requests/HTTPX、cURL、Go、Rust、PHP 等），并支持将 JSON 响应一键生成强类型接口定义（TypeScript、Python Pydantic、C#、Go、Rust、Java、Dart、Swift）。
* ⚡ **极速 Svelte 4 界面与 Undici 网络引擎：** 秒级即时启动，极致流畅响应，超低内存占用（约 30MB，远低于传统基于 Electron 的 500MB+ 客户端），基于 Node.js 原生 HTTP 引擎直接请求，彻底免除 CORS 跨域限制。
* 🔄 **文件系统实时监听同步：** 自动监听磁盘文件变更与 Git 分支切换，无需刷新窗口即可实时同步更新集合树与环境配置。
* 🌍 **全功能原生多语言支持：** 完整支持 6 种语言：简体中文、英语、西班牙语、德语、法语及葡萄牙语。

---

## 📦 安装方式

### 在 VS Code / Cursor / Windsurf 中安装
1. 打开扩展面板（快捷键 `Ctrl+Shift+X` 或 `Cmd+Shift+X`）。
2. 搜索 `Pili Client`。
3. 点击 **安装**。

### 在 VSCodium / Open VSX 中安装
1. 打开 Open VSX 插件市场。
2. 搜索 `Pili Client` 并点击安装。

---

## 📁 文件与数据存储位置

Pili Client 支持混合存储模式：

1. **工作区存储（Git 友好）：** 保存于项目或仓库根目录下的 `.pili-client/` 文件夹中。适合通过 Git 与团队共同管理和版本化集合与环境。
2. **全局存储（个人使用）：** 保存于编辑器的全局扩展存储目录中，用于与项目解耦的独立私有请求：
   * **Windows:** `%APPDATA%\Code\User\globalStorage\PiliClient.pili-client`
   * **macOS:** `~/Library/Application Support/Code/User/globalStorage/PiliClient.pili-client`
   * **Linux:** `~/.config/Code/User/globalStorage/PiliClient.pili-client`
   * **VS Code Server (Linux / 远程):** `~/.vscode-server/data/User/globalStorage/PiliClient.pili-client`

> **注意：** 如果使用 **Cursor**、**VSCodium** 或 **Windsurf** 等分支编辑器，路径中的 `Code` 将自动替换为对应编辑器的名称。

---

## 🔮 未来规划与路线图 (Roadmap)

我们一直在持续优化 **Pili Client**，致力于为您的编辑器打造最快速、整洁且注重隐私的 API 调试工具。以下是我们的官方路线图规划：

* 🚀 **原生 GraphQL 客户端：** 交互式 Query 与 Mutation 构建器、Schema 自动自省（Introspection）、变量编辑器以及内嵌类型文档浏览面板。
* ⚡ **实时流式协议支持 (WebSocket & SSE)：** 实时流式消息检查、支持帧历史记录与双向收发的可交互 `ws://` 与 `wss://` 连接，以及 HTTP Server-Sent Events (`text/event-stream`) 事件流监听。
* 🤖 **Pili CLI 命令行工具（适配 CI/CD 流水线）：** 轻量级无头（Headless）命令行执行器（`pili run`），生成 JUnit/HTML 测试报告与标准退出码，无缝集成 GitHub Actions、GitLab CI、Jenkins 与 Docker 容器环境。
* 📖 **API 文档生成器：** 一键将集合导出为规范的 Markdown 文档（完美兼容 VitePress、Docusaurus、Mintlify）或独立的交互式 HTML 静态文档站点。
* 🎭 **内置本地 Mock 服务器：** 内置轻量级本地 HTTP 模拟服务器，支持端口配置、基于集合请求的 Mock 响应模拟以及自定义网络延迟，助力前端与测试团队无网/离线独立开发。

> 💬 **希望我们优先实现某项功能，或者有新想法？**  
> 欢迎通过提交 [功能建议 (Feature Request)](https://github.com/Pili-Tools/pili-client-support/issues/new?template=feature_request.md) 告诉我们！

---

## 💬 社区与技术支持

本仓库（`Pili-Tools/pili-client-support`）为官方公开支持与反馈渠道：

* 🌐 **官方网站：** [piliclient.com](https://piliclient.com/)
* 📖 **使用文档：** [docs.piliclient.com](https://docs.piliclient.com/)
* 🐛 **报告缺陷：** [提交 Bug](https://github.com/Pili-Tools/pili-client-support/issues/new?template=bug_report.md)
* 💡 **需求建议：** [提出功能建议](https://github.com/Pili-Tools/pili-client-support/issues/new?template=feature_request.md)

---

## 👨‍💻 作者与致谢

Pili Client 由 **Misael Arroyo** ([Pili Tools](https://github.com/Pili-Tools)) 倾心设计与开发。

---

## 📄 许可证

Pili Client 作为由 **Misael Arroyo (Pili Tools)** 开发的免费专有软件（Freeware）分发。详见 [LICENSE](LICENSE)。
