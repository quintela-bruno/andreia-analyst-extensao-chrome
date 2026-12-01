# 01 · Visão geral e escopo

Retrato de novembro de 2026. O desenvolvimento aconteceu em três dias, em março de 2026.

## Contexto

Na empresa, os indicadores de negócio são publicados em dashboards do Power BI. Ler um dashboard bem exige tempo e
repertório: identificar os KPIs que importam, notar a tendência de um gráfico, relacionar uma métrica com outra e
saber que filtro aplicar para aprofundar. Quem consome o dashboard nem sempre tem esse repertório, e o time de dados
não consegue sentar ao lado de cada pessoa.

## Problema

- A leitura de dashboard depende de alguém do time de dados disponível.
- Perguntas simples ("o que esse gráfico está dizendo?", "isso caiu ou subiu em relação ao mês passado?") viram
  mensagens e reuniões.
- O dashboard mostra o número, mas não sugere o próximo passo da análise.

## Solução

A **AndreIA Analyst** é uma extensão do Google Chrome que abre um painel lateral ao lado do dashboard. A pessoa captura
a tela do relatório aberto, escreve uma pergunta (ou nenhuma) e recebe, no mesmo painel, uma leitura do dashboard feita
por um agente de IA: visão geral, indicadores principais, tendências, insights e sugestões de como continuar a
análise. A conversa continua no mesmo painel, com ou sem novas capturas.

## Objetivos

| Objetivo | Como o produto responde |
|---|---|
| Dar uma "analista 24/7" a quem lê dashboards | agente de IA que interpreta a captura de tela e responde em português |
| Não exigir integração com o Power BI | a entrada é a imagem do que a pessoa está vendo; nenhuma API do Power BI é chamada |
| Ficar onde a pessoa já trabalha | painel lateral do navegador, aberto na própria aba do relatório |
| Saber quem perguntou e sobre qual relatório | login corporativo Microsoft e contexto do relatório enviados junto com a pergunta |
| Deixar o raciocínio do agente evoluir sem republicar a extensão | toda a inteligência mora num fluxo n8n chamado por webhook |

## Público

Pessoas da empresa que consomem dashboards do Power BI e têm conta corporativa Microsoft.

## Escopo

**Dentro:**

- extensão Chrome (Manifest V3) com painel lateral por aba;
- login corporativo Microsoft (Entra ID) e leitura do perfil pelo Microsoft Graph;
- captura da aba visível, restrita ao domínio do Power BI;
- chat com o agente, histórico em memória, exportação da conversa para PDF e cópia da resposta formatada;
- fluxo n8n com análise de imagem e agente de IA;
- documento de comportamento do agente (persona, roteiro de análise, formato e limites).

**Fora:**

- leitura de dados do Power BI por API ou conexão com o modelo semântico: o agente só vê o que está na imagem;
- outros sites além do Power BI: a extensão mostra um aviso;
- histórico persistente de conversas no servidor;
- publicação na Chrome Web Store: a instalação é em modo desenvolvedor.

## Requisitos

| Requisito | Regra no produto |
|---|---|
| Domínio | só funciona em páginas do serviço web do Power BI; em outro site, aviso e nenhuma captura |
| Autenticação | login Microsoft obrigatório antes de qualquer interação; token com expiração conferida ao abrir |
| Primeira mensagem | a captura de tela é obrigatória; o botão de captura fica em destaque |
| Mensagens seguintes | a captura é opcional; o botão fica discreto |
| Transparência | a mensagem de boas-vindas avisa que o produto é beta e que toda análise deve ser validada |
| Painel por aba | o painel abre só na aba em que a pessoa clicou no ícone |

## Estado

Protótipo funcional em teste interno (beta), versão 0.2.0. Retrato de novembro de 2026; a última alteração no
repositório é de março de 2026.
