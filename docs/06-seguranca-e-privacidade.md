# 06 · Segurança e privacidade

Retrato de novembro de 2026, sobre a última revisão do repositório (março de 2026), que inclui uma rodada dedicada
de endurecimento de segurança.

## Autenticação

- **Login corporativo Microsoft (Entra ID)** pela API de identidade do Chrome, com o fluxo web de autenticação
  OAuth2 e os escopos mínimos de perfil (`openid`, `profile`, `email`, `User.Read`).
- O perfil é lido do Microsoft Graph e guardado no armazenamento local da extensão. Na abertura do painel, a extensão
  confere a expiração do token e pede novo login quando venceu.
- Nenhuma interação acontece antes do login.

## Permissões da extensão

| Permissão | Por quê |
|---|---|
| `sidePanel` | abrir o painel lateral |
| `tabs` e `activeTab` | ler a URL da aba do painel e capturar a área visível |
| `identity` | fluxo de login Microsoft |
| `storage` | perfil do usuário e preferência de tema |
| `notifications` | aviso de desktop quando a resposta chega |
| Acesso a host | só o domínio do Power BI |

## Content Security Policy

As páginas da extensão só carregam script da própria extensão. As conexões de rede ficam restritas a três destinos:
o webhook do n8n, o Microsoft Graph e o login Microsoft. Imagem externa só de um CDN de logotipo.

## Minimização de dados no payload

| O que vai ao webhook | O que não vai |
|---|---|
| texto da pergunta e captura da tela | tokens de acesso e de identidade da Microsoft |
| identificador da conversa | telefones e localização de escritório do perfil |
| URL e identificadores do relatório | claims técnicas do token que o fluxo não usa |
| nome, e-mail, cargo, idioma e identificadores de diretório do usuário | |

A revisão de segurança fixou o payload no mínimo: o webhook recebe só o que precisa para responder e para saber quem
perguntou.

## Robustez da interface

| Controle | Efeito |
|---|---|
| Intervalo mínimo entre mensagens | evita disparos repetidos contra o webhook |
| Validação estrita de UUID e do hostname ao ler a URL do Power BI | nenhum valor arbitrário da URL entra no payload |
| Resposta validada por tipo e limitada em tamanho antes de renderizar | uma resposta inesperada do fluxo não quebra o painel |
| Resposta renderizada como texto puro | o texto do modelo nunca é interpretado como HTML |
| Mensagens de erro genéricas | o usuário não vê status HTTP nem detalhe interno |
| Captura só no domínio do Power BI | o service worker recusa capturar outra aba |

## Segredos

- A chave da OpenAI fica nas credenciais do n8n; a extensão nunca a vê.
- O identificador do aplicativo no Entra ID é configuração da extensão; num fluxo OAuth de cliente público ele não é
  segredo.

## Privacidade

- A captura contém o que está na tela do dashboard. Ela vai ao n8n e ao modelo multimodal para análise; a extensão
  não guarda a conversa depois que o painel fecha.
- A interface avisa, na primeira tela, que o produto é beta e que toda análise deve ser validada.
- O agente é instruído a não inventar valor que não conseguiu ler e a não afirmar causalidade.
