---
layout: default
title: Registos
parent: Ambientes de execução
nav_order: 4
permalink: /registries.html
redirect_from:
  - /registries/list.html
  - /registries/registry-page.html
translated_from: 969aeb901b8b1a6bb5ae029a5ae8e653d4d9a048
---

# Registos
{: .no_toc }

Para onde se enviam as imagens dos ambientes de execução, e de onde vêm
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Para administradores: a partir da 7.9.0, dê nome aos registos de contentores para onde os ambientes de execução do Designer são enviados e de onde são obtidos.

---

## Como funciona

A partir da 7.9.0, um **registo** é uma ligação própria, adicionada em **Ligações > Registos**, logo abaixo de **Repositórios**. Tem estes campos:

| Campo | O que é |
|---|---|
| Nome | O nome que o `registry` de um ambiente de execução indica para ser enviado para ele, como `ghcr` |
| Descrição | Para que serve, opcional |
| Endereço | O host do registo, com a sua porta e caminho, se os tiver: `ghcr.io/myorg`, `registry.example.com:5000` |
| Verificação TLS | Ligada por predefinição: o certificado do registo é verificado. Desligada para um registo com um certificado autoassinado |
| Credencial | Opcional: uma credencial de [Ligações > Credenciais](credentials.html), do tipo **Registo de contentores**. Nenhuma para um registo público |
| Ativado | Ligado por predefinição. Desligado, nada é construído para ele nem obtido dele, consulte [Desativar um registo](#turning-a-registry-off) |

Um registo é sempre contactado por https. Um endereço escrito com `https://` é guardado sem ele, e qualquer outro esquema, incluindo `http://`, é recusado. Com a **Verificação TLS** desligada, um [builder](rte/builder.html) envia a imagem e assina-a sem verificar o certificado do registo, e o **Testar ligação** também não o verifica.

Uma credencial **Registo de contentores** é apenas um acesso: um utilizador e a sua palavra-passe ou token, sem endereço. O registo guarda o endereço, por isso um mesmo acesso pode servir vários registos do mesmo serviço. Um registo não guarda nenhum segredo próprio.

Um [ambiente de execução](rte/designer.html) nomeia o seu registo pelo nome, com o caminho da imagem nele e a sua tag:

```yaml
runner_execution_environments:
  - name: rte-netapp
    registry:
      name: ghcr               # a registry of Connections > Registries
      path: af/rte-netapp      # the image's path in it, its name when left out
      tag: app                 # the app's release, or a tag of your own
```

Uma construção envia a imagem para o endereço do registo com o acesso da sua credencial, e passa a sua verificação TLS ao builder. Uma tarefa de um formulário que nomeia esse ambiente de execução (`executionEnvironment`) obtém a imagem do mesmo registo, com o mesmo acesso.

---

## A lista

A página em **Ligações > Registos** lista todos os registos com estas colunas:

| Coluna | Significado |
|---|---|
| Ativado | Se as construções e as tarefas o podem usar, consulte [Desativar um registo](#turning-a-registry-off) |
| Nome | Como um ambiente de execução se refere a ele, com `registry: { name: <name> }` |
| Endereço | O seu host, com a sua porta e caminho, se os tiver |
| Descrição | Para que serve |

**Colunas** acrescenta **Usado por**, desligada por predefinição: quantos ambientes de execução o nomeiam (consulte [Usado por](#used-by)). Nenhuma coluna mostra um utilizador nem uma palavra-passe: o acesso é o da sua credencial, em **Ligações > Credenciais**.

---

## Adicionar um registo

**Adicionar registo** abre uma caixa de diálogo em três passos, como a de um runner.

| Passo | Campos |
|---|---|
| Registo | **Nome** e **Descrição**. O nome é obrigatório, e único |
| Ligação | **Endereço**, obrigatório: `registry.example.com`, `ghcr.io/myorg`. **Verificação TLS**, ligada: desligue-a para um certificado autoassinado |
| Credenciais | **Credencial**, opcional: uma credencial do tipo **Registo de contentores**. Só essas são propostas; nenhuma para um registo público |

No passo **Credenciais**, **Adicionar credencial** abre a caixa de diálogo de uma nova credencial do tipo **Registo de contentores** (consulte [A página de credenciais](credentials/list.html)) e escolhe-a depois de guardada, para que um registo e o seu acesso possam ser adicionados de uma vez. Essa credencial pede um utilizador e a sua **Palavra-passe ou token**, sem endereço.

---

## O menu da linha

Uma linha abre a página própria do registo, e o seu menu oferece:

| Ação | O que faz |
|---|---|
| Editar | Abre a sua página |
| Testar ligação | Inicia sessão na API v2 do registo com o acesso da sua credencial, e diz se funcionou |
| Ativar ou Desativar | Liga-o ou desliga-o de imediato, conforme o caso |
| Eliminar | Elimina o registo, depois de uma confirmação. Recusado enquanto um ambiente de execução o nomear; a sua credencial mantém-se |

---

## A página de um registo

A página de um registo mostra os passos da sua caixa de diálogo como separadores, mais os ambientes de execução que o nomeiam:

| Separador | O que contém |
|---|---|
| Detalhes | O **Nome**, o que o `registry` de um ambiente de execução indica, a **Descrição**, o **Endereço** e a **Verificação TLS**, depois **Ativado** |
| Credenciais | A **Credencial** com que inicia sessão, uma credencial de Ligações > Credenciais do tipo **Registo de contentores**, ou nenhuma para um registo público |
| Usado por | Os ambientes de execução enviados para ele, com a contagem no separador, consulte [Usado por](#used-by) |

Cada separador tem o seu próprio endereço, como `/settings/registries/<id>/used-by`, por isso uma ligação ou um marcador abre-o. A pesquisa da linha do título filtra todos os separadores de uma vez. Um registo guardado num [repositório git](repositories/config-as-code.html) mostra esse repositório no topo do seu separador **Detalhes**.

**Ativado** e **Verificação TLS** são campos como os outros: marcam a página como alterada e são escritos por **Guardar**. No separador **Credenciais**, **Adicionar credencial** cria uma nova credencial do tipo **Registo de contentores** e escolhe-a. Uma palavra-passe ou token nunca volta a ser mostrado depois de guardado: altere-o na credencial.

---

## Usado por

O separador **Usado por** lista os ambientes de execução do Designer cujo `registry` nomeia este registo. Uma linha abre esse ambiente de execução no Designer. Quando não há nenhum, o separador diz **Nenhum ambiente de execução é enviado para este registo**. Enquanto lista algum, o registo não pode ser eliminado.

---

## Testar ligação e Eliminar

Os botões no canto superior direito atuam sobre o registo tal como está guardado. **Testar ligação** envia um pedido à API v2 do registo, `https://<host>/v2/`, com o utilizador e a palavra-passe ou token da sua credencial. A um registo que pede um token, é pedido primeiro um com esse acesso. Sem credencial, basta um registo que responda à sua API. A mensagem diz **Ligação &lt;name&gt; correta**, ou porque falhou: `the registry refused the login`, ou `the registry needs a login: choose its credential`. Com a **Verificação TLS** desligada, o certificado não é verificado.

**Eliminar** pergunta primeiro, depois elimina o registo e volta à lista. É recusado enquanto um ambiente de execução o nomear, nomeando cada um. A sua credencial mantém-se em **Ligações > Credenciais**. Ao lado deles, **Guardar** guarda os separadores Detalhes e Credenciais.

---

## Desativar um registo

Um registo desligado fica como está, mas nada o usa até voltar a ser ligado. Desligue-o com **Desativar** no menu da sua linha, de imediato, ou com o interruptor **Ativado** no fim do seu separador **Detalhes**, escrito por **Guardar**. Enquanto está desligado, a construção de um ambiente de execução que o nomeia, uma tarefa cuja imagem é obtida dele e o seu **Testar ligação** são recusados, cada um dizendo `The registry '<name>' is disabled`. Nunca é tomado outro registo no seu lugar.

---

## Credenciais em uso

Uma credencial com que um registo inicia sessão está em uso, tal como uma com que uma base de dados se liga. Não pode ser eliminada nem renomeada enquanto um registo a nomear, e o separador **Usado por** da sua página lista os registos (consulte [Credenciais em uso](credentials.html#credentials-in-use)). Eliminar um registo deixa a sua credencial como está.

O próprio registo não pode ser eliminado enquanto um ambiente de execução o nomear: a recusa nomeia cada um. Nomeie primeiro outro registo nele.

---

## Quem gere os registos

Os registos seguem as opções de função das outras ligações. A lista, a página de um registo e a sua API precisam da opção de função `showSettings` ou `showConnectionsSettings`. Uma credencial **Registo de contentores** só um admin a pode alterar e nomear, tal como a de um runner (consulte [Quem pode alterar uma credencial](credentials.html#who-may-change-a-credential)): só um admin pode fazer um registo iniciar sessão com uma, ou alterar o endereço de um registo que nomeia uma, já que o seu acesso iria então para esse endereço. Outro utilizador pode voltar a guardar um registo com a credencial que ele já nomeia.

Um registo declarado no [config seed](seed/) é só de leitura na sua página: altere-o antes no ficheiro de seed.

---

## O config seed

Um seed declara os seus registos numa secção `registries:`, aplicada depois das credenciais que estes nomeiam. Cada item tem um `name` e um `url` e, opcionalmente, uma `description`, uma `credential` do tipo registry, `tls_verify` (ligado salvo indicação) e `enabled` (`false` desliga-o). A credencial pode vir da secção `credentials` do mesmo seed ou ser uma criada na aplicação:

```yaml
credentials:
  items:
    - name: ghcr-login
      credential_type: registry   # a user and its password or token, no address
      user: af-bot
      password: ${SEED_GHCR_TOKEN}

registries:
  items:
    - name: ghcr                  # the name an execution environment's registry gives
      description: The team's images
      url: ghcr.io/myorg
      credential: ghcr-login      # a credential of type registry; none for a public registry
    - name: lab
      url: registry.lab.example.com:5000
      tls_verify: false           # a self-signed certificate
```

Consulte o [exemplo](seed/example.html) completo e [Objetos geridos](seed/managed-objects.html) para ver como o seed gere o que declara.

---

## Num repositório git

Um repositório com a utilização **Registos** (`use_for_registries`) guarda os registos, tal como as outras ligações que pode guardar. Cada entrada de uma lista `controller_registries:`, em qualquer ficheiro YAML desse repositório, é um item da secção `registries:` do seed. Uma entrada cuja credencial ainda não existe fica à espera, e é lida de novo quando as credenciais forem obtidas da próxima vez. Uma entrada ainda nomeada por um ambiente de execução não pode ser removida. Consulte [Configuração em git](repositories/config-as-code.html#registries).

---

## A API REST

Os scripts gerem os registos através da [API REST](api/), em `/api/v2/registry`, com as mesmas opções de função que a página.

| Chamada | O que faz |
|---|---|
| `GET /api/v2/registry` | Lista os registos, cada um com quantos ambientes de execução o nomeiam (`used_by_count`) |
| `GET /api/v2/registry?name=<name>` | Obtém o registo com esse nome |
| `GET /api/v2/registry/<id>` | Obtém um registo, com os ambientes de execução que o nomeiam (`used_by`) |
| `POST /api/v2/registry` | Adiciona um registo: o seu `name` e `url` e, opcionalmente, `description`, `credential`, `tls_verify` e `enabled` |
| `PUT /api/v2/registry/<id>` | Altera um registo |
| `DELETE /api/v2/registry/<id>` | Elimina um registo, recusado enquanto um ambiente de execução o nomear; a sua credencial mantém-se |
| `POST /api/v2/registry/<id>/check` | Testa-o: inicia sessão na sua API v2 com o acesso da sua credencial |

```bash
curl -X POST https://forms.example.com/api/v2/registry \
  -H "Authorization: Bearer <token>" -H "Content-Type: application/json" \
  -d '{ "name": "ghcr", "url": "ghcr.io/myorg", "credential": "ghcr-login" }'
```

Um endereço que não é válido, ou uma `credential` que não existe ou não é do tipo registry, é recusado com `400`.
