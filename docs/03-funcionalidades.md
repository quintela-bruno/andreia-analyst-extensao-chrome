# 03 · Funcionalidades

Catálogo do que a extensão, o fluxo n8n e o agente fazem, na última revisão do repositório (março de 2026). Retrato de
novembro de 2026.

## Extensão

### Telas do painel

| Tela | Quando aparece | O que tem |
|---|---|---|
| Login | sem usuário salvo ou com token expirado | botão de entrar com a conta Microsoft |
| Aviso de domínio | a aba não é do Power BI | mensagem dizendo que a analista só lê dashboards do Power BI |
| Boas-vindas | primeira vez numa aba do Power BI | saudação pelo primeiro nome, aviso de produto beta e botão de captura em destaque |
| Chat | depois do primeiro envio | bolhas de mensagem, prévia da captura, campo de texto que cresce com o conteúdo, botão de captura discreto |

### Funções

| Função | O que faz |
|---|---|
| Painel por aba | o painel fica desligado em todas as abas e é ligado só na aba em que o ícone foi clicado |
| Captura de tela | captura a área visível da aba em PNG, depois de conferir que a aba é do Power BI; mostra prévia com opção de remover antes de enviar. A aba capturada sai, na ordem, da aba do painel, da última janela ativa ou da aba em foco |
| Primeira mensagem com imagem | o envio é bloqueado até haver captura, com uma dica na tela |
| Contexto do relatório | extrai da URL os identificadores do workspace, do relatório e do painel (validados como UUID) e tira do título da aba o nome do relatório |
| Envio ao webhook | monta o payload com pergunta, imagem, conversa, contexto e identificação do usuário; mostra indicador de digitação enquanto espera |
| Resposta | aceita a resposta em quatro nomes de campo usuais; renderiza como texto puro com efeito de máquina de escrever |
| Histórico | a conversa fica em memória enquanto o painel está aberto; um botão reinicia a conversa |
| Exportar PDF | gera uma página estilizada com a conversa, o nome do usuário, a data e a URL do dashboard, pronta para imprimir em PDF |
| Compartilhar análise | ao passar o mouse numa resposta, copia o texto com formatação rica (HTML e texto puro) e um cabeçalho com o nome do dashboard |
| Tema escuro | alternância claro/escuro, com a preferência salva |
| Notificações | som sintetizado e notificação de desktop quando a resposta chega |
| Ícone dinâmico | o ícone é desenhado em tempo de execução, em três tamanhos, no service worker |

## Fluxo n8n

O fluxo exportado no repositório tem cinco nós:

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart LR
    wh["Webhook POST, responde com a saída do último nó"] --> set["Preparação: separa imagem e texto"]
    set --> img["Análise de imagem: modelo multimodal da OpenAI, entrada em base64"]
    img --> agent["Agente de IA: pergunta e descrição da imagem"]
    llm["Modelo de chat da OpenAI"] -.->|"modelo de linguagem do agente"| agent

    class wh,set app
    class img,llm ia
    class agent destaque
    classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
    classDef ia fill:#F3E8FF,stroke:#9333EA,color:#581C87,stroke-width:1.5px
    classDef destaque fill:#4F46E5,stroke:#312E81,color:#FFFFFF,stroke-width:2px
```

| Nó | Papel |
|---|---|
| Webhook | recebe o POST da extensão; o modo de resposta devolve a saída do último nó executado, então a chamada HTTP espera a análise |
| Preparação | põe a imagem num campo binário e mantém o texto da pergunta |
| Análise de imagem | descreve o dashboard a partir da imagem em base64 |
| Agente de IA | recebe a pergunta e a descrição da imagem; no fluxo exportado tem uma mensagem de sistema curta, e o documento do agente (abaixo) traz a versão completa para colar no nó |
| Modelo de chat | o modelo de linguagem que o agente usa |

As credenciais da OpenAI ficam no n8n. O fluxo não usa memória de conversa: cada chamada traz o que o agente precisa.

## O agente "AndreIA Analyst"

O repositório guarda um documento com a mensagem de sistema completa do agente e as notas de implantação no n8n.
Resumo do comportamento definido:

### Persona

Analista sênior de dados e BI, especializada em dashboards do Power BI. Comunicativa, didática e proativa; linguagem
profissional e acessível; sempre tenta agregar algo além do que foi perguntado.

### Roteiro de análise

| Situação | O que a analista faz |
|---|---|
| Imagem sem pergunta | resumo do dashboard (tema, KPIs, período) → números-chave → tendências e padrões → insights (anomalias, destaques, pontos de atenção) → sugestão de próximos passos |
| Imagem com pergunta | responde direto primeiro, depois complementa com contexto dos dados visíveis e sugere desdobramentos |

### Diretrizes de resposta

- usar os números reais que consegue ler: valores, percentuais e datas;
- estruturar em seções curtas, com destaques;
- relacionar métricas entre si quando possível;
- sinalizar riscos de forma construtiva;
- sugerir filtros do próprio Power BI para aprofundar;
- terminar com uma ou duas perguntas que levem a pessoa a explorar mais os dados.

### Formato padrão

Cinco seções fixas quando não há pergunta específica: visão geral, indicadores principais, tendências e observações,
insights e sugestão para avançar.

### Limites

- se não consegue ler um valor na imagem, diz isso em vez de inventar;
- lembra que é um produto beta e orienta a validar análises críticas;
- não afirma causalidade: sugere hipóteses;
- responde sempre em português do Brasil.

## Mensagens fixas da interface

| Mensagem | Conteúdo |
|---|---|
| Boas-vindas | apresenta a analista como "uma analista 24/7", diz que é um produto em teste do time de dados e que toda análise deve ser validada |
| Domínio errado | explica que, por enquanto, só analisa dashboards do Power BI |
| Erro | mensagem genérica de tentar de novo, sem expor detalhe técnico |
