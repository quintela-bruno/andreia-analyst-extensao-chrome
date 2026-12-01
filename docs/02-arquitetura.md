# 02 · Arquitetura

Retrato de novembro de 2026, sobre a última revisão do repositório (março de 2026).

## Visão de contexto

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart LR
    pessoa["Pessoa da empresa no navegador"]
    subgraph chrome["Google Chrome   "]
        pbi["Aba do Power BI"]
        andreia["Extensão AndreIA Analyst"]
    end
    entra["Microsoft Entra ID e Microsoft Graph"]
    n8n["Fluxo n8n (webhook)"]
    openai["OpenAI: visão e chat"]

    pessoa --> andreia
    andreia -->|"captura a aba visível"| pbi
    andreia -->|"login OAuth2 e perfil"| entra
    andreia -->|"pergunta, imagem e contexto"| n8n
    n8n --> openai
    n8n -->|"resposta em texto"| andreia

    class pessoa canal
    class pbi ext
    class andreia destaque
    class entra seg
    class n8n app
    class openai ia
    style chrome fill:#F1F5F9,stroke:#475569,stroke-width:1.5px,color:#0F172A
    classDef canal fill:#E0F2FE,stroke:#0284C7,color:#0C4A6E,stroke-width:1.5px
    classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
    classDef ia fill:#F3E8FF,stroke:#9333EA,color:#581C87,stroke-width:1.5px
    classDef seg fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D,stroke-width:1.5px
    classDef ext fill:#F5F5F4,stroke:#78716C,color:#1C1917,stroke-dasharray:4 3
    classDef destaque fill:#4F46E5,stroke:#312E81,color:#FFFFFF,stroke-width:2px
```

A extensão não tem backend próprio. Ela cuida de identidade, captura e interface; toda a análise acontece num fluxo
n8n chamado por webhook, que por sua vez chama os modelos da OpenAI. Isso mantém a extensão leve (JavaScript puro,
sem dependências) e permite trocar prompt, modelo e etapas do fluxo sem republicar a extensão.

## Componentes

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart TB
    subgraph extensao["Extensão Chrome (Manifest V3)   "]
        sw["Service worker: abre o painel por aba, captura a tela, gera o ícone"]
        subgraph painel["Painel lateral   "]
            auth["Autenticação Microsoft"]
            ctx["Leitura do contexto do relatório"]
            chat["Chat: envio, histórico, efeito de digitação"]
            extras["Exportar PDF, copiar resposta, tema escuro, notificações"]
        end
        storage[("chrome.storage.local: usuário e preferências")]
    end
    subgraph orquestracao["n8n   "]
        wh["Webhook POST"]
        prep["Preparação dos campos"]
        vis["Análise da imagem (modelo multimodal)"]
        agent["Agente de IA (modelo de chat)"]
    end

    painel <--> sw
    auth --> storage
    chat --> wh --> prep --> vis --> agent
    agent -->|"resposta do último nó"| chat

    class sw,ctx,chat,extras,wh,prep app
    class auth seg
    class storage dados
    class vis ia
    class agent destaque
    style extensao fill:#F0FDF4,stroke:#16A34A,stroke-width:1.5px,color:#14532D
    style painel fill:#F0FDF4,stroke:#16A34A,stroke-width:1.5px,color:#14532D
    style orquestracao fill:#FAF5FF,stroke:#9333EA,stroke-width:1.5px,color:#581C87
    classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
    classDef dados fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:1.5px
    classDef ia fill:#F3E8FF,stroke:#9333EA,color:#581C87,stroke-width:1.5px
    classDef seg fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D,stroke-width:1.5px
    classDef destaque fill:#4F46E5,stroke:#312E81,color:#FFFFFF,stroke-width:2px
```

| Componente | Responsabilidade |
|---|---|
| Service worker | desliga o painel globalmente e o habilita só na aba em que o ícone foi clicado; guarda a última janela e aba ativas; captura a aba visível em PNG depois de conferir o domínio; responde a URL da aba do painel; desenha o ícone da extensão em tempo de execução |
| Painel lateral | telas de login, aviso de domínio, boas-vindas e chat; monta o payload, chama o webhook e mostra a resposta |
| Armazenamento local | o perfil do usuário autenticado e a preferência de tema; nada da conversa é persistido |
| Fluxo n8n | recebe a mensagem, separa imagem e texto, descreve a imagem com um modelo multimodal e passa a descrição a um agente de IA, cuja saída é a resposta HTTP |

## Fluxos

### Login

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
sequenceDiagram
    autonumber
    box rgb(224,242,254) Pessoa
        participant U as Pessoa
    end
    box rgb(220,252,231) Extensão no Chrome
        participant P as Painel lateral
        participant I as chrome.identity
    end
    box rgb(254,226,226) Identidade corporativa
        participant E as Microsoft Entra ID
        participant G as Microsoft Graph
    end
    U->>P: abre o painel
    P->>P: confere se há usuário salvo e se o token expirou
    P->>I: inicia o fluxo web de autenticação
    I->>E: OAuth2 com escopos openid, profile, email e User.Read
    E-->>I: tokens no redirecionamento da extensão
    I-->>P: tokens
    P->>G: lê o perfil do usuário
    G-->>P: nome, e-mail, cargo, identificadores
    P->>P: salva o perfil localmente e mostra boas-vindas pelo primeiro nome
```

### Pergunta sobre um dashboard

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
sequenceDiagram
    autonumber
    box rgb(224,242,254) Pessoa
        participant U as Pessoa
    end
    box rgb(220,252,231) Extensão no Chrome
        participant P as Painel lateral
        participant S as Service worker
    end
    box rgb(226,232,240) Fluxo n8n
        participant W as Webhook n8n
    end
    box rgb(243,232,255) Modelos da OpenAI
        participant V as Análise de imagem
        participant A as Agente de IA
    end
    U->>P: clica em capturar
    P->>S: pede a captura
    S->>S: confere que a aba é do Power BI
    S-->>P: imagem PNG e URL da aba
    U->>P: escreve a pergunta e envia
    P->>P: extrai workspace, relatório e painel da URL e o nome do relatório do título
    P->>W: texto, imagem, conversa, contexto do relatório e identificação do usuário
    W->>V: imagem em base64
    V-->>A: descrição do dashboard
    A-->>W: análise em texto
    W-->>P: resposta JSON
    P-->>U: resposta com efeito de digitação, som e notificação
```

### Contrato do webhook

| Direção | Conteúdo |
|---|---|
| Requisição (JSON) | identificador da conversa; texto da pergunta; imagem em base64 quando houver; URL da página; identificadores do workspace, do relatório e do painel do Power BI e o nome do relatório; nome, e-mail, cargo, idioma e identificadores de diretório do usuário |
| Resposta (JSON) | um campo de texto; a extensão aceita quatro nomes de campo usuais de saída de fluxo, para não depender da forma exata do último nó |

## Decisões estruturais

| Decisão | Por quê |
|---|---|
| Captura de tela em vez de API do Power BI | não exige permissão no tenant do Power BI nem acesso ao modelo semântico; funciona em qualquer relatório que a pessoa já consegue ver |
| Painel lateral por aba | o painel fica ao lado do relatório analisado e não aparece em outras abas |
| Backend em n8n | prompt, modelo e etapas mudam sem republicar a extensão; credenciais da OpenAI ficam no servidor, nunca na extensão |
| Duas etapas de modelo | separa a leitura visual (um modelo multimodal descreve a imagem) do raciocínio (um agente com modelo de chat responde à pergunta sobre essa descrição); no fluxo exportado as duas etapas usam modelos de porte menor, e a documentação registra que um modelo multimodal maior lê melhor os detalhes visuais, a um custo maior |
| JavaScript puro, sem dependências | extensão pequena, sem build e sem cadeia de dependências para manter |
| Login Microsoft | é a identidade corporativa de quem usa o Power BI, com SSO pelo Entra ID |
