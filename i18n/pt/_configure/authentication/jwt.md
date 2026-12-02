---
layout: default
title: Autenticação JWT
parent: Autenticação
nav_order: 5
translated_from: dce8c56fddda2973c6e3fc170e2c4b519a03ad45
---

# Autenticação JWT
{: .no_toc }

Faça a API aceitar tokens dos seus utilizadores de um fornecedor OIDC
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Quando usar

A partir da 7.10.0, uma integração que inicia a sessão dos seus utilizadores através de um fornecedor OpenID Connect pode chamar a API como cada um deles.

Um [servidor MCP](../mcp/setup.html), um portal ou um pipeline tem muitas vezes já o token de acesso do seu utilizador: um JWT assinado pelo
fornecedor. Com um fornecedor **Autenticação JWT**, a integração envia esse token tal como está, num cabeçalho
`Authorization: Bearer <token>`, e cada execução, agendamento ou leitura de tarefas é do próprio utilizador: auditado com o seu
nome e limitado pelas suas funções. Não há nenhuma conta de serviço partilhada, nem nenhum [token de API](../profile/api-token.html) a
criar para cada utilizador.

Um fornecedor de Autenticação JWT não inicia a sessão de ninguém na página de início de sessão: não tem botão, nem redirecionamento, nem client secret.
Para iniciar sessão no navegador através do mesmo fornecedor, adicione também um fornecedor [OIDC](oidc.html).

---

## Como um token é verificado

Cada pedido à API tenta primeiro o token próprio do AnsibleForms, e depois os fornecedores de Autenticação JWT:

1. Um token do AnsibleForms (de uma sessão ou um [token de API](../profile/api-token.html)) é verificado como antes. Um que
   expirou ou foi revogado é recusado, e nunca é tentado junto de um fornecedor.
2. Só é tentado um token assinado com um algoritmo assimétrico: RS256, RS384, RS512, PS256, PS384, PS512, ES256, ES384 ou
   ES512. Um token assinado com um segredo partilhado (HS256) ou sem assinatura (`none`) é recusado.
3. A claim `iss` do token escolhe os fornecedores ativados de que é o **URL do emissor**; uma `/` final não faz diferença.
4. As chaves de assinatura vêm do documento de discovery do fornecedor, `<issuer>/.well-known/openid-configuration`, através do seu
   `jwks_uri`. As chaves ficam em cache, e são lidas de novo quando um token nomeia uma chave que a cache não tem (uma rotação de chaves).
5. A assinatura, o emissor, a audiência (`aud` tem de conter a **Audiência** do fornecedor) e a expiração são verificados,
   com 30 segundos de tolerância para relógios que diferem.

Um token que nenhum fornecedor aceita recebe a resposta `401 Unauthorized`, como um pedido sem token. O servidor regista o
motivo ao nível de depuração, com o nome do fornecedor e nunca o token.

---

## Adicionar o fornecedor

Adicione o fornecedor em **Acesso > SSO**, com **Autenticação JWT** no passo **Tipo** do assistente:

| Passo | Campo | Significado |
|---|---|---|
| Detalhes | Nome, Descrição | Um nome único para o fornecedor, e uma descrição opcional |
| Tipo | Fornecedor | **Autenticação JWT**; definido na criação, não muda |
| Credenciais | URL do emissor | Obrigatório. A claim `iss` dos tokens, ex. `https://keycloak.example.com/realms/example` |
| Credenciais | Audiência | Obrigatório. Um valor que a claim `aud` dos tokens tem de conter; vários separam-se por vírgulas |
| Credenciais | Claim do utilizador | A claim que nomeia o utilizador, ex. `email` ou `preferred_username`. Vazio: `email` |
| Credenciais | Claim dos grupos | A claim que lista os grupos do utilizador, ex. `groups` ou `realm_access.roles`. Vazio: nenhum grupo |
| Grupos | Filtro de grupos | Expressão regular; só ficam os grupos que correspondem. Vazio mantém todos os grupos |

Um nome de claim com pontos lê dentro de uma claim objeto: `realm_access.roles` é a lista `roles` da claim `realm_access`.
O URL do emissor tem de usar HTTPS; HTTP simples só é aceite para `localhost`. Não pode conter utilizador, palavra-passe, query nem
fragmento, e o `jwks_uri` do seu documento de discovery segue a mesma regra.

Podem estar ativados vários fornecedores de Autenticação JWT ao mesmo tempo, um por emissor, ou vários para um emissor com audiências
diferentes: um token é aceite pelo primeiro para o qual é válido. O interruptor **Ativado** de um fornecedor liga ou desliga
os seus tokens. Guardar um fornecedor aplica-o de imediato nesse servidor; os outros servidores de um cluster leem-no num minuto.

---

## O utilizador

O utilizador de um token é resolvido como num início de sessão [OIDC](oidc.html), por isso aplicam-se as mesmas funções e bloqueios:

- O tipo do utilizador é `oidc`, e o nome de utilizador é o valor da **Claim do utilizador**: um token sem ela é recusado.
- Cada valor da **Claim dos grupos** que passa o **Filtro de grupos** torna-se um grupo `oidc/<value>`.
- As [funções](../config/roles.html) no config.yaml correspondem a esses grupos e a `oidc/<username>`, como num início de sessão OIDC.
- Um utilizador cujas funções definem `allowLogin` como `false`, ou que um admin bloqueou em **Acesso > Utilizadores**, é recusado.
- O utilizador aparece em **Acesso > Utilizadores** depois do seu primeiro pedido, com os grupos e as funções do seu token.

As funções do utilizador de um token são resolvidas de novo no máximo a cada 30 segundos, por isso uma alteração de função ou um bloqueio chega à
integração dentro desse tempo. Cada entrada de auditoria de um pedido destes nomeia o utilizador, com `via: jwt` e o nome do fornecedor
no seu detalhe. Tal como um token de API, um token de um fornecedor salta o [aviso legal](../disclaimer.html), e não pode
criar um token de API do AnsibleForms.

---

## Exemplo com Keycloak

Este exemplo aceita os tokens do realm `example` em `https://keycloak.example.com`, emitidos para o cliente
`ansibleforms-api`:

1. No Keycloak, adicione um mapper **Audience** ao client scope do cliente da integração, com **Included Client
   Audience** `ansibleforms-api` e **Add to access token** ligado.
2. Adicione um mapper **Group Membership** com **Token Claim Name** `groups`, **Full group path** desligado e **Add to access
   token** ligado.
3. No AnsibleForms, adicione um fornecedor de Autenticação JWT com o emissor `https://keycloak.example.com/realms/example`,
   a audiência `ansibleforms-api`, a claim do utilizador `preferred_username` e a claim dos grupos `groups`.

A integração chama então a API com o token de acesso do utilizador:

```bash
curl -H "Authorization: Bearer $ACCESS_TOKEN" https://af.example.com/api/v2/job
```

Uma função concede o grupo do Keycloak `af-operators` como `oidc/af-operators`. Com a claim do utilizador `preferred_username`,
um utilizador tem o mesmo nome de utilizador através da API que através do início de sessão OIDC, e o mesmo registo em **Acesso > Utilizadores**.
