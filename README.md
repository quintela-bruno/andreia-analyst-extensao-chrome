<!-- portfolio:topo:inicio -->
<div align="center">

<a href="https://github.com/quintela-bruno"><img src="https://img.shields.io/badge/Portfolio-Bruno%20Quintela-4F46E5?style=flat-square&logo=github&logoColor=white" alt="Portfolio of Bruno Quintela"></a>
<img src="https://img.shields.io/badge/Track%204-Applied%20AI%20and%20agents-9333EA?style=flat-square" alt="Track 4: Applied AI and agents">
<img src="https://img.shields.io/badge/project-17%20of%2018-64748B?style=flat-square" alt="Project 17 of 18">
<a href="https://www.linkedin.com/in/bruno-quintela-ai-automation/"><img src="https://img.shields.io/badge/LinkedIn-Bruno%20Quintela-0A66C2?style=flat-square" alt="LinkedIn of Bruno Quintela"></a>

# 🧠 AndreIA Analyst

### AI dashboard analyst inside the browser, on top of Power BI

🇧🇷 Uma analista de dashboards com IA dentro do navegador

<p>
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.16.0/icons/chrome/chrome-original.svg" height="40" alt="Chrome (Manifest V3)" title="Chrome (Manifest V3)">&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.16.0/icons/javascript/javascript-original.svg" height="40" alt="JavaScript" title="JavaScript">&nbsp;&nbsp;
  <img src="https://upload.wikimedia.org/wikipedia/commons/8/8c/Microsoft_Entra_ID_color_icon.svg" height="40" alt="Microsoft Entra ID" title="Microsoft Entra ID">&nbsp;&nbsp;
  <img src="https://cdn.simpleicons.org/n8n" height="40" alt="n8n" title="n8n">&nbsp;&nbsp;
  <picture><source media="(prefers-color-scheme: dark)" srcset="https://cdn.jsdelivr.net/npm/@lobehub/icons-static-png@1.75.0/dark/openai.png"><img src="https://cdn.jsdelivr.net/npm/@lobehub/icons-static-png@1.75.0/light/openai.png" height="40" alt="OpenAI" title="OpenAI"></picture>&nbsp;&nbsp;
  <img src="https://upload.wikimedia.org/wikipedia/commons/c/cf/New_Power_BI_Logo.svg" height="40" alt="Power BI" title="Power BI">
</p>

<img src="https://img.shields.io/badge/status-prototype-D97706?style=for-the-badge" alt="status: prototype">
<img src="https://img.shields.io/badge/my%20role-author-4F46E5?style=for-the-badge" alt="my role: author">
<img src="https://img.shields.io/badge/snapshot-Nov%202026-475569?style=for-the-badge" alt="snapshot: Nov 2026">

**[👀 Quick view](#quick-view--visão-rápida)** &nbsp;·&nbsp; **[🛠️ Technical view](#technical-view--visão-técnica)** &nbsp;·&nbsp; **[📚 Docs](#full-documentation--documentação-completa)** &nbsp;·&nbsp; **[🧭 Other projects](#keep-exploring--continue-navegando)**

</div>

> [!NOTE]
> This repository documents the project: what it does, how it was built and what my role was. The source code is
> proprietary and not published; identifiers, secrets and personal data were removed.
>
> 🇧🇷 Este repositório documenta o projeto: o que ele faz, como foi construído e qual foi o meu papel. O código-fonte
> é proprietário e não é publicado; identificadores, segredos e dados pessoais foram removidos.

<!-- portfolio:topo:fim -->
## Quick view · Visão rápida

### What it is · O que é

A Chrome extension (Manifest V3) that adds an AI data analyst to Power BI dashboards: it reads the report on screen
with a multimodal LLM and answers questions about it in a side panel. Built at Descomplica, the Brazilian edtech where
I work as Lead AI Engineer.

🇧🇷 Extensão Chrome (Manifest V3) que coloca uma analista de dados com IA ao lado dos dashboards do Power BI: lê o
relatório na tela com um LLM multimodal e responde perguntas sobre ele num painel lateral. Construída na Descomplica,
edtech onde atuo como Lead AI Engineer.

### The problem · Que problema resolve

Reading a dashboard takes time and analytical experience, and the data team is not always available to explain what
the numbers say, so simple questions turned into messages and meetings. AndreIA gives anyone in the company an instant
first-pass analysis of the report they are looking at, without leaving the screen.

🇧🇷 Ler um dashboard exige tempo e repertório analítico, e o time de dados nem sempre está disponível para explicar o
que os números dizem; perguntas simples viravam mensagens e reuniões. A AndreIA dá a qualquer pessoa da empresa uma
primeira análise imediata do relatório que ela está vendo, sem sair da tela.

### How it works · Como funciona

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart LR
    n1["📊 User opens a<br/>Power BI report"] --> n2["📸 Tab capture<br/>+ question"]
    n2 --> n3["🤖 Multimodal LLM<br/>+ AI agent"]
    n3 --> n4["💡 KPIs, trends,<br/>next steps"]
    n4 --> n5["💬 Follow-up<br/>questions"]

    class n1,n5 canal
    class n2,n4 app
    class n3 destaque
    classDef canal fill:#E0F2FE,stroke:#0284C7,color:#0C4A6E,stroke-width:1.5px
    classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
    classDef destaque fill:#4F46E5,stroke:#312E81,color:#FFFFFF,stroke-width:2px
```

The user signs in with the corporate Microsoft account (single sign-on through Microsoft Entra ID), opens the
extension's side panel and captures the report. An n8n workflow sends the screenshot to an OpenAI multimodal model and
hands the description to an AI agent that answers in a fixed analyst format: overview, key metrics, trends,
observations and suggested next steps. Answers can be copied or exported to PDF.

🇧🇷 A pessoa entra com a conta corporativa Microsoft (login único pelo Microsoft Entra ID), abre o painel lateral da
extensão e captura o relatório. Um fluxo n8n envia a captura a um modelo multimodal da OpenAI e passa a descrição a um
agente de IA que responde num formato fixo de analista: visão geral, indicadores principais, tendências, observações e
próximos passos sugeridos. A resposta pode ser copiada ou exportada em PDF.

### Results · Resultados

- Full working prototype designed and built in three days.<br>🇧🇷 Protótipo funcional completo desenhado e construído em três dias.
- Works on any report the user can already open, with no Power BI API access, tenant permission or per-report integration.<br>🇧🇷 Funciona em qualquer relatório que a pessoa já consegue abrir, sem acesso à API do Power BI, permissão no tenant ou integração por relatório.
- Corporate SSO and data minimization: only the fields the workflow actually uses leave the browser.<br>🇧🇷 Login corporativo (SSO) e minimização de dados: só os campos que o fluxo de fato usa saem do navegador.

### My role · Meu papel

I conceived the product and wrote the specification that drove development. I led the AI-assisted build with Claude
Code, with every change on its own branch and merged through pull requests, refined the extension's runtime behavior,
built the n8n workflow that orchestrates the models and designed the analyst agent's behavior and prompt. I also drove
a dedicated security-hardening pass before the extension was opened to more users.

🇧🇷 Concebi o produto e escrevi a especificação que guiou o desenvolvimento. Conduzi a construção assistida por IA com
o Claude Code, com cada mudança numa branch própria e integrada por pull request, refinei o funcionamento da extensão,
montei o fluxo n8n que orquestra os modelos e desenhei o comportamento e o prompt do agente analista. Também conduzi uma
rodada dedicada de endurecimento de segurança antes de abrir a extensão para mais pessoas.

### Skills · Habilidades demonstradas

- Applied generative AI with multimodal LLMs.<br>🇧🇷 IA generativa aplicada com LLMs multimodais.
- Prompt engineering and AI agent design.<br>🇧🇷 Engenharia de prompt e desenho de agentes de IA.
- Workflow automation with n8n.<br>🇧🇷 Automação de processos com n8n.
- Browser extension development (Chrome Manifest V3).<br>🇧🇷 Desenvolvimento de extensão de navegador (Chrome Manifest V3).
- Identity and access: OAuth2 and SSO with Microsoft Entra ID.<br>🇧🇷 Identidade e acesso: OAuth2 e SSO com Microsoft Entra ID.
- Application security and data minimization (LGPD).<br>🇧🇷 Segurança de aplicações e minimização de dados (LGPD).
- Business Intelligence with Power BI.<br>🇧🇷 Business Intelligence com Power BI.
- AI-assisted software development (Claude Code).<br>🇧🇷 Desenvolvimento de software assistido por IA (Claude Code).

### Status · Status

**Prototype** (beta, version 0.2.0), tested internally in March 2026. Snapshot: November 2026.

🇧🇷 **Protótipo** (beta, versão 0.2.0), testado internamente em março de 2026. Retrato de novembro de 2026.

---

## Technical view · Visão técnica

### Technical summary · Resumo técnico

Chrome Manifest V3 extension in plain JavaScript (no dependencies, no build), with a side panel enabled per tab by the
service worker. Authentication against Microsoft Entra ID through `chrome.identity.launchWebAuthFlow` (OAuth2, scopes
`openid profile email User.Read`) and profile from Microsoft Graph. Capture uses `chrome.tabs.captureVisibleTab`,
restricted to the Power BI domain; the tab URL is parsed into workspace, report and page, with strict UUID validation.
The panel sends the question, a base64 image, the report context and minimal user identification to an n8n webhook,
whose workflow describes the image with an OpenAI multimodal model and passes the description to an AI agent backed by
a chat model; the last node's output is the HTTP response. The extension ships a CSP restricted to three network
destinations, host permission only for Power BI, a minimum interval between messages and plain-text rendering.

🇧🇷 Extensão Chrome Manifest V3 em JavaScript puro (sem dependências nem build), com painel lateral habilitado por aba
pelo service worker. Autenticação no Microsoft Entra ID por `chrome.identity.launchWebAuthFlow` (OAuth2, escopos
`openid profile email User.Read`) e perfil pelo Microsoft Graph. A captura usa `chrome.tabs.captureVisibleTab`,
restrita ao domínio do Power BI; a URL da aba é parseada para workspace, relatório e painel, com validação estrita de
UUID. O painel envia pergunta, imagem em base64, contexto do relatório e identificação mínima do usuário a um webhook
n8n, cujo fluxo descreve a imagem com um modelo multimodal da OpenAI e passa a descrição a um agente de IA com modelo
de chat; a saída do último nó é a resposta HTTP. A extensão tem CSP restrita a três destinos de rede, host permission
só para o Power BI, intervalo mínimo entre mensagens e renderização de texto puro.

### Architecture · Arquitetura completa

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart TB
    subgraph USR["👤 User   "]
        pessoa["Employee viewing<br/>a Power BI report"]
    end

    subgraph APP["🧩 Chrome extension · MV3   "]
        sp["Side panel<br/>login, chat, context, PDF"]
        sw["Service worker<br/>per-tab panel, capture, icon"]
        st[("chrome.storage.local<br/>profile and theme")]
    end

    subgraph SEG["🔐 Security controls   "]
        csp["Strict CSP, host<br/>permission for Power BI only"]
        min["Minimal payload,<br/>no tokens"]
        rl["Minimum interval<br/>between messages"]
    end

    subgraph MS["🌐 Microsoft   "]
        pbi["Power BI<br/>(browser tab)"]
        entra["Entra ID<br/>and Graph"]
    end

    subgraph ORQ["⚙️ AI orchestration · n8n   "]
        wh["Webhook POST"]
        prep["Field preparation<br/>(image vs text)"]
    end

    subgraph IA["🤖 OpenAI models   "]
        vis["Multimodal model<br/>describes the dashboard"]
        ag["AI agent<br/>(chat model)"]
    end

    USR --> APP
    APP -->|"tab capture, SSO"| MS
    APP <-->|"question + screenshot / JSON answer"| ORQ
    ORQ -->|"image, then description"| IA
    SEG -.-|"enforced in"| APP

    class pessoa canal
    class sw,sp,wh,prep app
    class st dados
    class csp,min,rl seg
    class pbi,entra ext
    class vis ia
    class ag destaque
    style USR fill:#F0F9FF,stroke:#0284C7,stroke-width:1.5px,color:#0C4A6E
    style APP fill:#F0FDF4,stroke:#16A34A,stroke-width:1.5px,color:#14532D
    style SEG fill:#FEF2F2,stroke:#DC2626,stroke-width:1.5px,color:#7F1D1D
    style MS fill:#FAFAF9,stroke:#78716C,stroke-width:1.5px,color:#1C1917
    style ORQ fill:#F0FDF4,stroke:#16A34A,stroke-width:1.5px,color:#14532D
    style IA fill:#FAF5FF,stroke:#9333EA,stroke-width:1.5px,color:#581C87
    classDef canal fill:#E0F2FE,stroke:#0284C7,color:#0C4A6E,stroke-width:1.5px
    classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
    classDef dados fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:1.5px
    classDef ia fill:#F3E8FF,stroke:#9333EA,color:#581C87,stroke-width:1.5px
    classDef seg fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D,stroke-width:1.5px
    classDef ext fill:#F5F5F4,stroke:#78716C,color:#1C1917,stroke-dasharray:4 3
    classDef destaque fill:#4F46E5,stroke:#312E81,color:#FFFFFF,stroke-width:2px
```

### Main pipeline · Pipeline principal

A question follows the path below: the extension only captures Power BI tabs, sends a minimal payload to the webhook,
and the n8n workflow separates visual reading (multimodal model) from reasoning (agent with a chat model) before
returning the answer.

🇧🇷 Uma pergunta percorre o caminho abaixo: a extensão só captura abas do Power BI, envia um payload mínimo ao webhook,
e o fluxo n8n separa a leitura visual (modelo multimodal) do raciocínio (agente com modelo de chat) antes de devolver a
resposta.

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart TB
    subgraph EXTN["🧩 Browser extension   "]
        c1["Capture click<br/>(side panel)"]
        c2{"Is the tab<br/>Power BI?"}
        c0["Domain warning"]
        c3["captureVisibleTab<br/>(PNG of visible tab)"]
        c4["Context from URL<br/>(workspace, report, page,<br/>validated UUID)"]
        c5["Minimal payload<br/>(question, base64 image,<br/>context, identification)"]
        c9["Plain-text answer<br/>(copy or export PDF)"]
    end

    subgraph FLX["⚙️ n8n workflow   "]
        c6["Webhook and preparation<br/>(splits image and text)"]
        c7["Multimodal model<br/>describes the dashboard"]
        c8["AI agent answers<br/>from the description"]
    end

    c1 --> c2
    c2 -->|"no"| c0
    c2 -->|"yes"| c3 --> c4 --> c5
    c5 -->|"POST"| c6 --> c7 --> c8
    c8 -->|"last node JSON"| c9

    class c1,c9 canal
    class c2,c0,c5 seg
    class c3,c4,c6 app
    class c7 ia
    class c8 destaque
    style EXTN fill:#F0FDF4,stroke:#16A34A,stroke-width:1.5px,color:#14532D
    style FLX fill:#FAF5FF,stroke:#9333EA,stroke-width:1.5px,color:#581C87
    classDef canal fill:#E0F2FE,stroke:#0284C7,color:#0C4A6E,stroke-width:1.5px
    classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
    classDef ia fill:#F3E8FF,stroke:#9333EA,color:#581C87,stroke-width:1.5px
    classDef seg fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D,stroke-width:1.5px
    classDef destaque fill:#4F46E5,stroke:#312E81,color:#FFFFFF,stroke-width:2px
```

### Stack · Stack

| Layer · Camada | Technologies · Tecnologias | Purpose · Para quê |
|---|---|---|
| Extension<br>🇧🇷 Extensão | Chrome Manifest V3, plain JavaScript, HTML and CSS | UI and logic with no build and no dependencies<br>🇧🇷 interface e lógica sem build nem dependências |
| Browser APIs<br>🇧🇷 APIs do navegador | Side Panel, Tabs, Identity, Storage, Notifications, Web Audio, Clipboard, OffscreenCanvas | Per-tab panel, capture, login, preferences, notifications, rich copy, icon<br>🇧🇷 painel por aba, captura, login, preferências, avisos, cópia rica, ícone |
| Identity<br>🇧🇷 Identidade | Microsoft Entra ID (OAuth2), Microsoft Graph | Corporate login and profile<br>🇧🇷 login corporativo e perfil |
| Orchestration<br>🇧🇷 Orquestração | n8n (webhook, preparation node, image analysis node, AI agent) | All AI logic outside the extension<br>🇧🇷 toda a lógica de IA fora da extensão |
| Models<br>🇧🇷 Modelos | OpenAI: multimodal model for the image, chat model for the agent | Read the dashboard and answer as an analyst<br>🇧🇷 ler o dashboard e responder como analista |
| Development<br>🇧🇷 Desenvolvimento | Claude Code, branches and pull requests | AI-assisted development driven by a specification document<br>🇧🇷 desenvolvimento assistido por IA guiado por um documento de especificação |

### Engineering highlights · Destaques de engenharia

- **Screen capture instead of the Power BI API** → no tenant permission and no per-report integration → works on any report the user can already see.<br>🇧🇷 **Captura de tela em vez de API do Power BI** → sem permissão no tenant nem integração por relatório → funciona em qualquer relatório que a pessoa já vê.
- **AI logic in n8n** → prompt, model and steps change without republishing the extension, and the OpenAI key never leaves the server → the extension only handles identity, capture and UI.<br>🇧🇷 **Lógica de IA no n8n** → prompt, modelo e etapas mudam sem republicar a extensão, e a chave da OpenAI não sai do servidor → a extensão fica só com identidade, captura e interface.
- **Vision and reasoning as separate steps** → image reading and analysis can switch models independently → cost and quality tunable per step.<br>🇧🇷 **Visão e raciocínio em etapas separadas** → a leitura da imagem e a análise podem trocar de modelo de forma independente → custo e qualidade ajustáveis por etapa.
- **Per-tab panel enabled by the service worker** → the panel stays bound to the analyzed report → no capture of the wrong tab.<br>🇧🇷 **Painel habilitado por aba no service worker** → o painel fica preso ao relatório analisado → nenhuma captura de aba errada.
- **First message must include an image** → the agent always has context → no empty answer on open.<br>🇧🇷 **Primeira mensagem obrigatoriamente com imagem** → o agente sempre tem contexto → sem resposta vazia na abertura.
- **Report context in the payload** (workspace, report, page, name) with strict UUID validation → the workflow knows which report the question is about → no arbitrary URL value is sent.<br>🇧🇷 **Contexto do relatório no payload** (workspace, relatório, painel, nome) com validação estrita de UUID → o fluxo sabe sobre qual relatório é a pergunta → nenhum valor arbitrário da URL trafega.
- **Least privilege from the prototype stage** → a dedicated security review set host permission to Power BI only, the CSP to three network destinations and kept tokens out of the payload → minimal attack surface before wider rollout.<br>🇧🇷 **Menor privilégio desde o protótipo** → uma revisão de segurança dedicada deixou host permission só para o Power BI, CSP com três destinos de rede e tokens fora do payload → superfície mínima antes de abrir para mais pessoas.
- **Prompt versioned as a document** → persona, analysis script, output format and limits reviewable in the repository → consistent answers that are honest about what could not be read.<br>🇧🇷 **Prompt versionado como documento** → persona, roteiro de análise, formato e limites revisáveis no repositório → a resposta é consistente e honesta sobre o que não conseguiu ler.

### Technical figures · Números técnicos

| Metric · Métrica | Value · Valor |
|---|---|
| Prototype build time<br>🇧🇷 Tempo de construção do protótipo | 3 days (March 2026)<br>🇧🇷 3 dias (março de 2026) |
| Extension size<br>🇧🇷 Tamanho da extensão | ~2,000 lines of JavaScript, HTML and CSS, zero dependencies<br>🇧🇷 cerca de 2 mil linhas entre JavaScript, HTML e CSS, zero dependências |
| Nodes in the n8n workflow<br>🇧🇷 Nós no fluxo n8n | 5 |
| Network destinations allowed by the CSP<br>🇧🇷 Destinos de rede permitidos pela CSP | 3 |
| Minimum interval between messages<br>🇧🇷 Intervalo mínimo entre mensagens | 2 s |

### Challenges solved · Desafios resolvidos

- **Capturing the right tab.** The side panel is not a tab, so "the active tab" may be a different one. Solution: the service worker stores the tab where the icon was clicked and the last active window, and capture follows that priority order, always checking the Power BI domain.<br>🇧🇷 **Capturar a aba certa.** O painel lateral não é uma aba, então "a aba ativa" pode ser outra. Solução: o service worker guarda a aba onde o ícone foi clicado e a última janela ativa, e a captura segue essa ordem de prioridade, sempre conferindo o domínio do Power BI.
- **Corporate login inside an extension.** An extension has no server to receive the OAuth callback. Solution: the Chrome identity API's web auth flow, redirecting to the extension's own domain, with the profile read from Microsoft Graph.<br>🇧🇷 **Login corporativo numa extensão.** Extensão não tem servidor para receber o retorno do OAuth. Solução: o fluxo web de autenticação da API de identidade do Chrome, com redirecionamento para o domínio da própria extensão, e o perfil lido do Microsoft Graph.
- **Data minimization by design.** Requirement: only what the workflow actually uses may leave the browser. Solution: a dedicated security review mapped the fields the workflow consumes, set the payload to that minimum (no tokens, no phone numbers or office location) and narrowed permissions and CSP.<br>🇧🇷 **Minimização de dados por desenho.** Requisito: só sai do navegador o que o fluxo de fato usa. Solução: uma revisão de segurança dedicada mapeou os campos que o fluxo consome, fixou o payload nesse mínimo (sem tokens, telefones nem localização de escritório) e restringiu permissões e CSP.

## Full documentation · Documentação completa

| Document · Documento | What the specialist will find · O que o especialista encontra |
|---|---|
| [01 · Overview and scope · Visão geral e escopo](docs/01-visao-geral-e-escopo.md) | Context, problem, goals, audience, in and out of scope, requirements<br>🇧🇷 contexto, problema, objetivos, público, escopo dentro e fora, requisitos |
| [02 · Architecture · Arquitetura](docs/02-arquitetura.md) | Context and component diagrams, login and question sequences, webhook contract, decisions<br>🇧🇷 diagramas de contexto e componentes, sequência do login e da pergunta, contrato do webhook, decisões |
| [03 · Features · Funcionalidades](docs/03-funcionalidades.md) | Extension screens and functions, n8n workflow nodes and the agent's behavior<br>🇧🇷 telas e funções da extensão, nós do fluxo n8n e o comportamento do agente |
| [06 · Security and privacy · Segurança e privacidade](docs/06-seguranca-e-privacidade.md) | Authentication, permissions, CSP, payload minimization, UI robustness, secrets<br>🇧🇷 autenticação, permissões, CSP, minimização do payload, robustez da interface, segredos |
| [09 · Decisions and lessons · Decisões e aprendizados](docs/09-decisoes-e-aprendizados.md) | How it was built, decisions with discarded alternatives, lessons<br>🇧🇷 como foi construído, decisões com alternativas descartadas, aprendizados |

<!-- portfolio:rodape:inicio -->

---

<div align="center">

## Keep exploring · Continue navegando

<a href="https://github.com/quintela-bruno/matrix-simulacao-de-publico">⬅️ 🧪 <b>Matrix</b></a> &nbsp;&nbsp;|&nbsp;&nbsp; <a href="https://github.com/quintela-bruno">🏠 <b>Full portfolio · Portfólio completo</b></a> &nbsp;&nbsp;|&nbsp;&nbsp; <a href="https://www.linkedin.com/in/bruno-quintela-ai-automation/">💼 <b>LinkedIn</b></a> &nbsp;&nbsp;|&nbsp;&nbsp; <a href="https://github.com/quintela-bruno/brand-kit-design-system-para-ia"><b>Brand kit para IA</b> 🎨 ➡️</a>

</div>

| 🚀 **Product platforms**<br>🇧🇷 Plataformas de produto | 📊 **Data, BI and governance**<br>🇧🇷 Dados, BI e governança | ⚙️ **Automation and infrastructure**<br>🇧🇷 Automação e infraestrutura | 🤖 **Applied AI and agents**<br>🇧🇷 IA aplicada e agentes |
|:--|:--|:--|:--|
| [💬 DescoFlow](https://github.com/quintela-bruno/descoflow-atendimento-omnichannel-ia) | [🗄️ Dataverse](https://github.com/quintela-bruno/dataverse-plataforma-de-dados) | [☸️ n8n no Amazon EKS](https://github.com/quintela-bruno/n8n-queue-mode-eks) | [📣 HQ Agents](https://github.com/quintela-bruno/agentes-marketing-social) |
| [📈 Desco Business](https://github.com/quintela-bruno/desco-business-plataforma-kpis) | [📊 CLI do Power BI](https://github.com/quintela-bruno/power-bi-cli-e-migracao) | [⚡ Catálogo de automações n8n](https://github.com/quintela-bruno/n8n-automacoes-catalogo) | [🔎 Auditoria SEO, GEO e AEO](https://github.com/quintela-bruno/agentes-auditoria-seo-geo-aeo) |
| [🎯 Zé Spot](https://github.com/quintela-bruno/zespot-crm-e-analytics) | [💸 Lens](https://github.com/quintela-bruno/lens-finops-ia) | [✍️ Blog automático](https://github.com/quintela-bruno/n8n-blog-postagem-automatica) | [🧪 Matrix](https://github.com/quintela-bruno/matrix-simulacao-de-publico) |
| [📝 MeuCurri](https://github.com/quintela-bruno/meucurri-curriculo-com-ia) | [🔐 Automação LGPD](https://github.com/quintela-bruno/n8n-lgpd-anonimizacao) | [📱 Agente da Meta](https://github.com/quintela-bruno/meta-business-agente-operacional) | 📍 **🧠 AndreIA Analyst** |
| [🏆 Arena](https://github.com/quintela-bruno/arena-jogo-educacional) |   |   | [🎨 Brand kit para IA](https://github.com/quintela-bruno/brand-kit-design-system-para-ia) |

<p align="center"><sub>Portfolio documentation by Bruno Quintela · proprietary source code, publication authorized by the company · snapshot of Nov 2026<br>🇧🇷 Documentação de portfólio de Bruno Quintela · código-fonte proprietário, publicação autorizada pela empresa · retrato de nov/2026</sub></p>

<!-- portfolio:rodape:fim -->
