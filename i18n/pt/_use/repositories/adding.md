---
layout: default
title: Adicionar um repositório
parent: Repositórios git
nav_order: 1
translated_from: 070d50f4a7e0323d81006ce2a51dbba7b6118d14
---

# Adicionar um repositório
{: .no_toc }

A página Repositórios, todos os campos de um repositório, e como declarar um no config seed
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## A página Repositórios

Os repositórios gerem-se em **Definições > Ligações > Repositórios**, que precisa da [opção de função](../repositories/roles.html#role-options) `showSettings` ou, a partir da 7.3.0, `showConnectionsSettings`. Algumas alterações são exclusivas de um administrador, ver [abaixo](#who-may-change-a-repository).

![Repositórios](../assets/screenshots/git.jpg)

A lista mostra **Ativado** (a partir da 7.9.0), o **Nome**, o **Ramo**, a **Head** (o hash curto do commit em uso), a **Descrição**, **Pull** e **Push**. O separador **Detalhes** de um repositório mostra as mesmas etiquetas de Pull e Push por cima da sua head:

| Coluna | O que diz |
|---|---|
| **Pull** | O último clone, pull ou reposição: **Em execução** enquanto o git trabalha, e depois **Bem-sucedido** ou **Falhado**; um traço antes do primeiro |
| **Push** | **Falhado** quando o último push falhou; **Alterações pendentes** quando há alterações guardadas aqui, pelo designer, ainda não enviadas para o remoto; **Bem-sucedido** quando nada está à espera; um traço antes do primeiro push |

**Bem-sucedido** na coluna Push só significa que nada está à espera de ser enviado: o remoto pode ainda ter commits mais recentes que um pull traz. O menu de cada linha contém estas ações:

| Ação | O que faz |
|---|---|
| **Editar** | Alterar os campos abaixo |
| **Pull** | Clonar o repositório, ou fazer pull quando a cópia de trabalho já existe |
| **Push** | Fazer commit e push da cópia de trabalho; só nos repositórios com um tipo de utilização marcado, e ativo só enquanto há alterações por enviar |
| **Repor** | Eliminar a cópia de trabalho e cloná-la de novo, o que descarta as alterações locais |
| **Alterar credenciais** | Abrir o separador **Credenciais** do repositório, para escolher a credencial que o git usa |
| **Ativar** ou **Desativar** | Liga-o ou desliga-o de imediato, conforme o caso (a partir da 7.9.0), consulte [Desativar um repositório](#turning-a-repository-off) |
| **Mostrar saída do último pull** | Mostrar a saída do git do último clone, pull ou reposição, com a palavra-passe oculta |
| **Mostrar saída do último push** | Mostrar a saída do git do último push, com a palavra-passe oculta |
| **Eliminar** | Remover o registo e a sua cópia de trabalho em `REPO_PATH`; exclusivo de um administrador |

**Pull de todos**, por cima da lista, faz pull de todos os repositórios de uma vez, deixando de fora os desligados. A partir da 7.9.0 cada linha tem uma caixa de verificação: as linhas marcadas são eliminadas em conjunto, exceto um repositório que contém objetos da aplicação, cuja eliminação faz a sua própria pergunta a partir da sua linha.

Só corre uma operação git de cada vez num repositório. Uma segunda é recusada com `Repository '<name>' not found or already running, try again later`.

---

## Adicionar um repositório

Clique em **Adicionar repositório**: um assistente pede os campos em quatro passos (**Repositório**, **Credenciais**, **Utilização**, **Agendamento do pull**), e o AnsibleForms inicia o clone em segundo plano assim que guardar.

![Editar repositório](../assets/screenshots/git-edit.jpg)

| Campo | Obrigatório | Significado |
|---|---|---|
| **Nome** | sim | O nome da pasta em `REPO_PATH`; letras, dígitos, hífen, underscore e ponto |
| **Ramo** | sim | O ramo a clonar, a puxar e a enviar, por exemplo `main`; obrigatório a partir da 7.3.0. Só um repositório do config seed o pode omitir, para clonar o ramo predefinido do remoto |
| **Pasta** | não | A partir da 7.10.0, por exemplo `prod`. Tudo é lido a partir desta pasta. Vazia: o repositório inteiro. Ver [Uma pasta como raiz](#one-folder-as-the-root) |
| **Credencial** | não | Uma credencial de [Ligações > Credenciais](../credentials.html) com a palavra-passe ou o token que o git usa, com utilizador opcional; **Adicionar credencial** cria uma |
| **Uri** | sim | O remoto, `https://...` ou SSH (`git@git.example.com:team/forms.git`, `ssh://...`) |
| **Ativar o pull agendado** | não | Fazer pull do repositório segundo um agendamento |
| **Agendamento do pull** | não | Quando fazer pull, como expressão cron; mostrado depois de o pull agendado ser ativado |
| **Descrição** | sim | Uma descrição em texto livre |
| **Utilização** | não | Os tipos de utilização, o que o repositório contém: uma caixa de verificação cada, sob seis títulos, ver [Configuração em git](config-as-code.html#the-usage-types) |
| **Fazer pull ao iniciar a aplicação** | não | Clonar o repositório, ou fazer pull, sempre que o AnsibleForms arranca |
| **Ativado** | não | A partir da 7.9.0, no fim dos **Detalhes** da sua página, ligado por predefinição: consulte [Desativar um repositório](#turning-a-repository-off) |

Mudar o nome de um repositório move a sua cópia de trabalho para a nova pasta e leva consigo o seu agendamento de pull. Um repositório de antes da 7 que ainda tenha o seu próprio utilizador indica-o no seu separador **Credenciais**: escolha uma credencial para o substituir.

---

## Uma pasta como raiz

A partir da 7.10.0 um repositório pode ler uma das suas pastas como se fosse o repositório inteiro: o seu campo **Pasta** (`path` no seed). Assim várias instâncias partilham um repositório de configuração e um ramo, cada uma a ler a sua própria pasta. Por exemplo uma instância de dev e uma de prod, cada uma com o seu runner, as suas credenciais, o seu fornecedor SSO, a sua etiqueta e os seus agendamentos:

```
dev/
  forms/…
  roles/admin.yaml …
  credentials/controller.yaml     # controller_credentials: the dev controller's URL
  sso/entraid.yaml                # controller_sso: the dev app registration
  labels/env.yaml                 # controller_labels: DEV
  schedules/                      # empty: dev runs no schedules
prod/
  forms/…
  roles/admin.yaml …
  credentials/controller.yaml     # controller_credentials: the prod controller's URL
  sso/entraid.yaml                # controller_sso: the prod app registration
  labels/env.yaml                 # controller_labels: PRODUCTION
  schedules/patching.yaml         # controller_schedules: the recurring jobs
```

O repositório da instância de dev tem a pasta `dev`, o da instância de prod `prod`. Uma promoção é então um simples pull request que copia uma alteração de `dev/` para `prod/`, sem um ramo por ambiente. Com uma pasta:

| O quê | Como funciona |
|---|---|
| **Leitura** | Os formulários, playbooks, inventários, workflows, funções, categorias, constantes e os objetos de cada tipo de utilização são lidos só da pasta; os ficheiros de fora são ignorados, por isso duas pastas podem ter um objeto com o mesmo nome |
| **Escrita** | O que a aplicação volta a escrever vai para a pasta: as gravações do Designer, os objetos criados ou editados na aplicação e os ficheiros que os [exploradores do Designer](designer.html) mostram, todos relativos a ela |
| **Push** | Prepara e faz commit só da pasta: a aplicação nunca faz commit de outra pasta do repositório |
| **Git** | O clone, o pull, a reposição e o histórico de um ficheiro continuam a trabalhar sobre o repositório inteiro, cuja cópia de trabalho fica em `REPO_PATH/<name>` |
| **Pasta em falta** | Um pull de um ramo sem a pasta falha, dizendo-o na sua saída; nada é lido e os objetos que contém ficam como estavam |
| **Alterá-la** | Volta a ler o repositório a partir da nova pasta, como uma reposição: um objeto que a nova pasta dá é retomado, um que lhe falta é desligado e mantido na aplicação. Recusado enquanto o repositório tiver alterações por enviar |

A pasta é relativa ao repositório: `dev` ou `envs/prod`, letras, algarismos, pontos, hífenes e sublinhados, sem `/` inicial, `..`, `//` nem pastas ocultas. Uma `/` final é retirada. Tal como o **Uri** e o **Ramo**, só um admin a altera.

A pasta já tem de existir no ramo: a app não a cria, por isso faça primeiro o seu commit no git.

---

## Desativar um repositório

A partir da 7.9.0 um repositório desligado mantém as suas definições e a sua cópia de trabalho, mas a aplicação nem faz pull dele nem o lê. Desligue-o com **Desativar** no menu da sua linha, de imediato, ou com o interruptor **Ativado** no fim do seu separador **Detalhes**, escrito por **Guardar**. Enquanto está desligado:

- não é feito pull dele: nem no seu agendamento, nem no arranque, nem por **Pull de todos**, e um **Pull**, **Push** ou **Repor** dele é recusado, dizendo `The repository '<name>' is disabled`;
- nada é lido dele: os seus formulários, playbooks, inventários, workflows, funções, categorias, constantes, ambientes de execução e os objetos dos seus tipos de utilização ficam de fora, como se ele não existisse;
- nada é guardado nele: uma gravação do Designer ou de um objeto que ele contém é recusada, dizendo-o.

Ligado de novo, é feito pull dele de imediato em segundo plano, ou é clonado se nunca o foi. Um repositório adicionado desligado não é clonado até ser ligado.

---

## Quem pode alterar um repositório

O conteúdo de um repositório passa a ser o que o AnsibleForms carrega e executa, por isso a partir da 7.3.0 um utilizador sem a função `admin` já não pode:

- adicionar ou eliminar um repositório;
- alterar o seu **Uri**, o seu **Ramo** ou, a partir da 7.10.0, a sua **Pasta**;
- marcar ou desmarcar qualquer um dos seus tipos de utilização.

Pode ainda alterar a sua descrição, o agendamento do pull e a credencial, e fazer pull, push ou repô-lo. Não pode escolher uma credencial que um runner, uma ligação ou um início de sessão use; a recusa indica-a, e não diz nada sobre o que contém.

---

## Declarar repositórios no config seed

Os repositórios também podem ser declarados no [config seed](../seed/), para que uma instância nova os clone no seu primeiro arranque.

```yaml
repositories:
  items:
    - name: forms
      description: Forms and configuration
      uri: https://git.example.com/team/forms.git
      branch: main
      credential: git-bot
      use_for_forms: true
      use_for_roles: true
      use_for_categories: true
      use_for_constants: true
      rebase_on_start: true
      cron: "*/15 * * * *"
```

Os campos são os da página, incluindo `credential` (uma credencial do seed ou da aplicação), `rebase_on_start` (**Fazer pull ao iniciar a aplicação**) e `cron` (o agendamento do pull); `user` e `password` continuam a ser aceites em vez de uma credencial. Um repositório do seed é só de leitura na interface, e é clonado de novo no arranque quando falta a sua cópia de trabalho; ver [Objetos geridos](../seed/managed-objects.html).

A partir da 7.10.0 `path` é a **Pasta**. Com uma pasta, o seed é tudo o que uma instância guarda fora do repositório. A instância de prod do exemplo acima declara:

```yaml
repositories:
  items:
    - name: casc
      uri: https://git.example.com/org/forms-config.git
      branch: main
      path: prod            # dev on the dev instance
      credential: git
      use_for_forms: true
      use_for_roles: true
      use_for_categories: true
      use_for_constants: true
      use_for_schedules: true
      use_for_credentials: true
      use_for_sso: true
      use_for_labels: true
      cron: "*/5 * * * *"
```

Um repositório com `enabled: false` está desligado, e a entrada `controller_repositories:` de um repositório escreve-o quando está desligado. Cada tipo de utilização é uma opção `use_for_<type>`, como `use_for_credentials`. Desde a 7.8.0, `use_for_config` é um alias obsoleto de `use_for_roles`, `use_for_categories` e `use_for_constants`, ainda lido com um aviso e removido na 8.0.
