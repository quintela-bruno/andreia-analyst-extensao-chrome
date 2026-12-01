# 09 · Decisões e aprendizados

Retrato de novembro de 2026, sobre a última revisão do repositório (março de 2026).

## Como o projeto foi construído

O protótipo foi feito em três dias (março de 2026), em sessões de desenvolvimento assistido por IA com o
Claude Code, com cada rodada de mudança numa branch própria e pull request. O documento de
instruções do repositório descreve o produto, as regras de negócio e o contrato do webhook, e foi a especificação
que as sessões seguiram.

```mermaid
timeline
    title Evolução em março de 2026
    Dia 1 : extensão criada, painel lateral, captura e chat : prompt do agente e guia de integração com o n8n : login, painel por aba, notificações, exportação em PDF
    Dia 2 : login corporativo Microsoft (Entra ID) : detecção do Power BI refinada, tema escuro, novo logotipo
    Dia 3 : ícone dinâmico, contexto do relatório no payload, botão de compartilhar : endurecimento de segurança e documentação consolidada
```

## Decisões

| Decisão | Alternativa descartada | Por quê |
|---|---|---|
| Ler o dashboard por captura de tela | API do Power BI ou conexão ao modelo semântico | funciona em qualquer relatório que a pessoa já vê, sem permissão administrativa no tenant e sem integração por relatório |
| Primeira mensagem obrigatoriamente com imagem | permitir pergunta sem contexto | sem a imagem o agente não tem o que analisar; a regra evita a primeira resposta vazia |
| Backend em n8n | backend próprio | a lógica de IA muda sem publicar nova versão da extensão; a chave da OpenAI fica no servidor |
| Visão e raciocínio em etapas separadas | um único modelo multimodal fazendo tudo | cada etapa pode trocar de modelo de forma independente |
| Login Microsoft | login Google | a identidade corporativa de quem usa Power BI é a conta Microsoft |
| Painel por aba | painel global | o painel fica preso ao relatório analisado |
| JavaScript puro | framework de front | extensão pequena, sem build e sem dependências |
| Payload mínimo | enviar o perfil completo e os tokens | o fluxo não precisa dos tokens; dado que não é usado não deve trafegar |

## Aprendizados

- **Endurecer cedo.** Uma revisão dedicada de segurança, ainda no protótipo, levou a extensão ao menor privilégio:
  acesso só ao domínio do Power BI, CSP com três destinos e payload mínimo, sem mudar a experiência.
- **A instrução do agente é produto.** O roteiro de análise, o formato fixo e os limites ("não invente valor",
  "não afirme causalidade", "valide análises críticas") são o que torna a resposta útil e honesta; por isso o prompt é
  versionado como documento no repositório.
- **Imagem tem limite.** A analista só sabe o que está na tela. Por isso a interface avisa que o produto é beta, e o
  agente é instruído a dizer quando não consegue ler um valor.
