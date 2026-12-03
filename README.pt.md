<div align="center">
  <img src="assets/images/logo.svg" alt="Logotipo do Pili Client" width="128" height="128" />
  <h1>Pili Client</h1>
  <p><strong>Cliente HTTP/REST rápido, amigável ao Git e focado em privacidade para Visual Studio Code e forks.</strong></p>
  <p>
    <em>Desenvolvido com ❤️ por <strong>Misael Arroyo</strong></em><br />
    <a href="https://ko-fi.com/piliclient"><img src="https://img.shields.io/badge/pague--me%20um%20caf%C3%A9-doar-yellow" alt="Doar" /></a>
  </p>

  <p>
    <a href="README.md">English</a> •
    <a href="README.es.md">Español</a> •
    <a href="README.de.md">Deutsch</a> •
    <a href="README.fr.md">Français</a> •
    <a href="README.pt.md"><strong>Português</strong></a> •
    <a href="README.zh-CN.md">简体中文</a>
  </p>

  <p>
    <a href="https://piliclient.com/"><img src="https://img.shields.io/badge/Site%20Oficial-piliclient.com-informational?logo=googlechrome&logoColor=white" alt="Site Oficial" /></a>
    <a href="https://docs.piliclient.com/"><img src="https://img.shields.io/badge/Docs-docs.piliclient.com-blue?logo=gitbook&logoColor=white" alt="Documentação" /></a>
    <a href="https://marketplace.visualstudio.com/items?itemName=PiliClient.pili-client"><img src="https://img.shields.io/badge/VS%20Marketplace-Pili%20Client-blue?logo=visual-studio-code" alt="Visual Studio Marketplace" /></a>
    <a href="https://open-vsx.org/extension/PiliClient/pili-client"><img src="https://img.shields.io/badge/Open%20VSX-Pili%20Client-purple?logo=eclipseide" alt="Open VSX" /></a>
    <a href="https://github.com/Pili-Tools/pili-client-support/releases"><img src="https://img.shields.io/badge/Release-v1.0.2-green" alt="Versão mais recente" /></a>
    <a href="LICENSE"><img src="https://img.shields.io/badge/Licen%C3%A7a-Freeware-informational" alt="Licença" /></a>
  </p>
</div>

---

## ⚡ Visão Geral

**Pili Client** é um cliente REST moderno, rápido e feito para desenvolvedores, totalmente integrado ao **VS Code**, **Cursor**, **VSCodium**, **Windsurf** e **Eclipse Theia**.

Ao contrário de clientes de API tradicionais que armazenam seus dados em nuvens proprietárias, o Pili Client oferece uma arquitetura híbrida versátil que combina **armazenamento pessoal global** e **armazenamento local no workspace versionável com Git (`.pili-client/`)** diretamente na sua própria máquina. Isso garante 100% de privacidade dos dados, isolamento estrito de segredos, colaboração em equipe via Git e zero vazamentos na nuvem.

<div align="center">
  <img src="assets/images/pili-client-home.png" alt="Interface do Pili Client" width="100%" />
</div>

---

## ✨ Recursos Principais

* 🚀 **Armazenamento Híbrido & Git-Friendly:** Salve coleções e ambientes globalmente para uso pessoal ou diretamente dentro do repositório do seu projeto (`.pili-client/`) para controle de versão com a sua equipe via Git. Diffs limpos sem poluição de timestamps voláteis (*Diff Hygiene*).
* 🔒 **Zero Vazamentos na Nuvem & Isolamento de Segredos:** 100% offline e focado em privacidade. Credenciais sensíveis, senhas e chaves de API ficam guardadas com segurança no seu dispositivo (`.secrets.json` ou chaveiro do SO), sem sincronização externa ou dependência de nuvem.
* 📜 **Motor Avançado de Scripts (`pi.*` & `pm.*`):** Automação completa antes do envio (Pre-Request) e validação pós-resposta (Tests) em JavaScript moderno (`async/await`) em sandbox VM isolada e segura. 100% compatível com scripts do Postman (alias `pm.*`) e funções criptográficas (`CryptoJS`).
* 🔄 **Interoperabilidade e Migração Sem Atrito:** Importação/exportação instantânea de cURL (`Cmd+U`), importação e exportação de coleções do Postman (v2.1 com scripts preservados), compatibilidade com Thunder Client e exportação para especificações OpenAPI 3.0 / Swagger.
* 🧪 **Executor de Coleções Automatizado (Collection Runner):** Execuções sequenciais, testes orientados a dados (Data-Driven Testing) com arquivos CSV ou JSON, asserções visuais e exportação de relatórios em HTML ou JUnit XML para pipelines de CI/CD.
* 🎯 **Construtor Visual de Asserções:** Valide códigos de status HTTP, tempos de resposta, headers, corpo de resposta e propriedades via JSONPath (`data.user.id`) sem precisar programar scripts complexos.
* 🔐 **Autenticação Completa & Inspetor Visual de JWT:** Suporte a autenticação herdada, Bearer Token, Basic Auth, API Key e OAuth 2.0 completo (Authorization Code, Client Credentials, Password, Implicit). Inclui inspetor visual de JWT em tempo real com decodificação de cabeçalho, payload, cálculo de expiração e permissões.
* 🍪 **Cookie Jar & Certificados SSL/mTLS:** Gerenciador persistente de cookies em conformidade com a RFC 6265 e painel dedicado para certificados de cliente mTLS (PFX, PEM, CRT, KEY) com filtro por domínio.
* 💻 **Gerador de Código e Tipos Fortes:** Geração imediata de snippets de requisição para mais de 25 linguagens/bibliotecas (Fetch, Axios, Python Requests/HTTPX, cURL, Go, Rust, PHP, etc.) e criação automática de modelos fortemente tipados (TypeScript, Python Pydantic, C#, Go, Rust, Java, Dart, Swift).
* ⚡ **Interface de Alto Desempenho em Svelte 4 & Motor Undici:** Inicialização quase instantânea, reatividade fluida, consumo mínimo de memória (~30MB) e motor de requisições nativo em Node.js sem bloqueios de CORS.
* 🔄 **Sincronização em Tempo Real:** Observador de sistema de arquivos que detecta alterações externas e troca de branches no Git, atualizando as coleções instantaneamente.
* 🌍 **Suporte Multilíngue Nativo (i18n):** Totalmente disponível em 6 idiomas: Português, Inglês, Espanhol, Alemão, Francês e Chinês Simplificado.

---

## 📦 Instalação

### Via VS Code / Cursor / Windsurf
1. Abra a aba de Extensões (`Ctrl+Shift+X` ou `Cmd+Shift+X`).
2. Pesquise por `Pili Client`.
3. Clique em **Instalar**.

### Via VSCodium / Open VSX
1. Abra o gerenciador de extensões do Open VSX.
2. Pesquise por `Pili Client` e instale.

---

## 📁 Localização dos Arquivos e Armazenamento

O Pili Client suporta um modelo de armazenamento híbrido:

1. **Armazenamento de Workspace (Git-Friendly):** Salvo no diretório `.pili-client/` na raiz do seu projeto ou repositório. Ideal para compartilhamento com a equipe via Git.
2. **Armazenamento Global (Pessoal):** Salvo no diretório de armazenamento global do VS Code para requisições pessoais e independentes:
   * **Windows:** `%APPDATA%\Code\User\globalStorage\PiliClient.pili-client`
   * **macOS:** `~/Library/Application Support/Code/User/globalStorage/PiliClient.pili-client`
   * **Linux:** `~/.config/Code/User/globalStorage/PiliClient.pili-client`
   * **VS Code Server (Linux / Remoto):** `~/.vscode-server/data/User/globalStorage/PiliClient.pili-client`

> **Nota:** Caso utilize forks como **Cursor**, **VSCodium** ou **Windsurf**, o caminho substitui automaticamente `Code` pelo nome do editor correspondente.

---

## 🔮 Próximos Recursos & Roadmap

Estamos continuamente aprimorando o **Pili Client** para ser o cliente de API mais rápido, limpo e focado em privacidade para o seu editor. Veja nossa folha de rota oficial:

* 🚀 **Cliente GraphQL Nativo:** Construtor interativo de queries e mutações, introspecção automática de esquemas, editor de variáveis e explorador de documentação de tipos integrado.
* ⚡ **Protocolos em Tempo Real (WebSocket & SSE):** Inspeção de mensagens em streaming ao vivo, conexões interativas `ws://` e `wss://` com histórico cronológico de frames e eventos HTTP Server-Sent Events (`text/event-stream`).
* 🤖 **Pili CLI para Pipelines de CI/CD:** Executor em linha de comando headless (`pili run`) com relatórios JUnit/HTML e códigos de saída para GitHub Actions, GitLab CI, Jenkins e contêineres Docker.
* 📖 **Gerador de Documentação de API:** Exportação com um clique de coleções para arquivos Markdown limpos (compatíveis com VitePress, Docusaurus, Mintlify) ou páginas web interativas HTML autônomas.
* 🎭 **Servidor de Mocks Local Integrado:** Servidor HTTP local leve integrado com porta configurável, respostas simuladas e latência de rede ajustável para desenvolvimento frontend/QA offline.

> 💬 **Gostaria que priorizássemos algum recurso ou tem uma sugestão?**  
> Compartilhe sua ideia abrindo uma [Solicitação de Recurso](https://github.com/Pili-Tools/pili-client-support/issues/new?template=feature_request.md)!

---

## 💬 Comunidade & Suporte

* 🌐 **Site Oficial:** [piliclient.com](https://piliclient.com/)
* 📖 **Documentação:** [docs.piliclient.com](https://docs.piliclient.com/)
* 🐛 **Reportar um Erro:** [Abrir chamado](https://github.com/Pili-Tools/pili-client-support/issues/new?template=bug_report.md)
* 💡 **Sugerir Funcionalidades:** [Enviar sugestão](https://github.com/Pili-Tools/pili-client-support/issues/new?template=feature_request.md)

---

## 👨‍💻 Autor & Créditos

O Pili Client foi criado e desenvolvido com ❤️ por **Misael Arroyo** ([Pili Tools](https://github.com/Pili-Tools)).

---

## 📄 Licença

O Pili Client é distribuído como software proprietário gratuito (Freeware) desenvolvido por **Misael Arroyo (Pili Tools)**. Consulte [LICENSE](LICENSE).
