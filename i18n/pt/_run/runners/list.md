---
layout: default
title: Adicionar um runner
parent: Runners
nav_order: 2
redirect_from:
  - /runners/registration.html
  - /runners/permissions.html
translated_from: 9f6a3cdf6969efc5281815990e6800f8ccefbede
---

# Adicionar um runner
{: .no_toc }

Quem pode adicionar um runner, a lista, e aprovar um que pede para aderir
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Quem pode adicionar um

Um runner recebe as credenciais de todas as tarefas que corre, por isso só a função **admin** gere os runners. Um admin adiciona, altera, ativa ou desativa e elimina runners, e aprova ou rejeita um runner que pediu para aderir. Os utilizadores com acesso às definições veem-nos e podem testá-los, mas não os podem alterar. Um runner declarado no [config seed](../seed/) é só de leitura na sua página: altere-o antes no ficheiro de seed.

---

## A lista

A página em **Ligações > Runners** lista todos os runners com estas colunas:

| Coluna | Significado |
|---|---|
| Ativado | Se recebe tarefas. Um runner desativado não recebe nenhuma tarefa, mesmo sendo o predefinido do seu tipo. |
| Nome | Como os formulários se referem a ele, com `runner: <name>`. |
| Tipo | AnsibleForms, AWX, Ansible Automation Platform, Ascender, Semaphore UI, Rundeck ou Jenkins. O runner predefinido do seu tipo tem uma pílula **Predefinido** a seguir. |
| Descrição | Para que serve. |

**Colunas** acrescenta mais duas, desligadas por predefinição: **Modo**, o modo de um runner AnsibleForms (Saída, Entrada ou Base de dados (obsoleto), consulte [Modos](../rte/modes.html)), e **Ligação**, se um nó do controlador tem um socket para um runner num modo socket: **Ligado** ou **Não ligado**.

A partir da 7.3.0, os runners a aguardar aprovação não estão na lista mas num aviso acima dela, consulte [Aprovar um runner](#approving-a-runner). **Adicionar runner** abre uma caixa de diálogo em passos: **Runner** (nome e descrição), **Tipo** e **Credenciais**. Um runner AnsibleForms tem mais dois depois de **Tipo**: **Modo** (Saída, a predefinição para um novo, Entrada ou Base de dados (obsoleto)) e **Imagem**, a imagem que o seu contentor executa, para o arrancar a partir dela. No passo **Tipo**, cada produto tem uma dica: a do AnsibleForms diz *O runner próprio do AnsibleForms, para playbooks e workflows*. Uma linha abre a página própria do runner, e o seu menu oferece:

| Ação | O que faz |
|---|---|
| Editar | Abre a sua página |
| Testar ligação | Verifica que responde e aceita a sua credencial, consulte [Testar ligação](runner-page.html#test-connection) |
| Ativar, Desativar | Ativa-o ou desativa-o, conforme não esteja |
| Alterar credenciais | Abre o separador Credenciais da sua página |
| Eliminar | Remove-o |

---

## Predefinido e Ativado

O predefinido de cada tipo é onde correm os formulários desse tipo quando não nomeiam nenhum runner:

| Predefinido para | Onde correm estes formulários quando não nomeiam nenhum runner |
|---|---|
| Formulários de playbook e workflows | Formulários `ansible` e workflows, num runner AnsibleForms |
| Formulários AWX, AAP e Ascender | Formulários `awx`, `aap` e `ascender`, num runner AWX |
| Formulários Semaphore | Formulários `semaphore` |
| Formulários Rundeck | Formulários `rundeck` |
| Formulários Jenkins | Formulários `jenkins` |

O primeiro runner de um tipo torna-se o seu predefinido, por isso um único runner por tipo não precisa de nenhum passo extra. Para tornar outro runner o predefinido, ligue o interruptor **É predefinido** na sua página (consulte [Definições de um runner](runner-page.html)).

Um runner desativado continua listado com as suas definições, mas nenhuma tarefa vai para ele, nem como predefinido do seu tipo. Uma tarefa para ele falha com *Runner '&lt;name&gt;' is disabled - enable it under Connections > Runners, or name another runner on the form with runner: &lt;name&gt;*. Ative-o ou desative-o com **Ativar** ou **Desativar** no menu da sua linha, ou com o interruptor **Ativado** na sua página. Um runner novo fica ativado, e os runners que existiam antes da 7.3.0 ficam ativados depois da atualização. O [config seed](../seed/example.html) pode desativar um com `enabled: false`.

---

## Pedir para aderir

Desde a 7.3.0, um runner AnsibleForms num modo socket (`outbound` ou `inbound`) que o controlador ainda não conhece pede para aderir. Contacta o controlador com o seu próprio `RTE_TOKEN` e o seu `RTE_NAME`: um runner de saída quando se liga ao controlador pela primeira vez, um de entrada na sua única chamada de registo. Sem join token, o controlador então:

1. Guarda o `RTE_TOKEN` do runner numa nova credencial do tipo AnsibleForms chamada `<name>-rte` (com um número acrescentado quando esse nome está ocupado), e para um runner de entrada o seu endereço, `RTE_URL`
2. Adiciona um runner com o nome de `RTE_NAME`, tipo AnsibleForms, no seu modo, que inicia sessão com essa credencial, marcado como **A aguardar aprovação** e desativado. A sua descrição indica o host de onde fez o pedido

Um runner de saída fica ligado enquanto espera, mas não recebe nenhuma tarefa. O controlador não se liga a um de entrada até ele ser aprovado. Ambos registam que esperam que um admin os aprove em **Ligações > Runners**, com a impressão digital do seu token.

Um runner de entrada com um `RTE_URL` `https://` envia também o seu certificado quando pede para aderir, e o controlador fixa-o: a partir daí o controlador só se liga a esse runner quando ele apresenta o mesmo certificado, por isso um autoassinado funciona sem CA (consulte [Entrada](../rte/modes.html#inbound)).

No máximo 20 runners aguardam aprovação ao mesmo tempo: os seguintes são recusados até alguns serem aprovados ou rejeitados. Um pedido que ninguém trate em 24 horas é removido pelo worker, com a sua credencial.

Um runner com o nome de um que o controlador já conhece, mas com outro token, é recusado e não pede para aderir. Dê-lhe o token desse runner, ou elimine o runner para que ele peça para aderir. Um [join token](#join-tokens) só ajuda enquanto esse runner ainda aguarda aprovação.

---

## Aprovar um runner

Os runners a aguardar aprovação saem da lista de **Ligações > Runners** para um aviso laranja acima dela, como **2 Runners aguardam aprovação**, com uma linha por runner: o seu nome, host, endereço IP, modo, endereço e impressão digital. O sino do cabeçalho conta-os, para os utilizadores que podem ver os runners (consulte [o sino](../jobs/#the-jobs-page)). Um clique no aviso abre a caixa de diálogo **Rever aprovação** para cada runner, um após o outro; um clique num nome abre só esse. A sua página mostra os mesmos factos numa caixa amarela, **Este runner pediu para aderir**. Verifique que é um que você arrancou antes de o aprovar:

| Campo | O que mostra |
|---|---|
| Impressão digital | Os primeiros 8 dígitos hexadecimais do SHA-256 do seu `RTE_TOKEN`, como `abcd-ef12`. O runner regista-a no seu arranque, e o [instalador](../installation/installer.html#a-runner) mostra-a no fim. Tem de ser a mesma |
| Impressão digital do certificado | Na caixa de diálogo, para um runner de entrada por HTTPS: os primeiros 8 dígitos hexadecimais do SHA-256 do certificado que o controlador fixa (os seus bytes DER), como `abcd-ef12`. O runner regista-a no seu arranque e o [instalador](../installation/installer.html#a-runner) mostra-a no fim. Tem de ser a mesma |
| Host | O host onde corre |
| Endereço IP | O endereço a partir do qual contactou o controlador |
| Modo | Saída ou Entrada |
| Uri | O endereço de um runner de entrada, onde o controlador se liga a ele |
| Versão | A sua versão |
| Pedido em | Quando pediu para aderir |

**Aprovar** e **Rejeitar**, na caixa de diálogo ou na caixa da sua página, decidem:

| Ação | O que acontece |
|---|---|
| Aprovar | O runner é ativado e recebe tarefas a partir de agora. Torna-se o predefinido do seu tipo quando não há nenhum |
| Rejeitar | O runner é removido com a sua credencial, e o seu socket é fechado. Pode pedir para aderir de novo; fica então outra vez a aguardar aprovação |

Só um admin aprova ou rejeita um runner.

---

## Join tokens

Um join token aprova um runner de imediato, para instalações sem intervenção: um runner arrancado com [`RTE_JOIN_TOKEN`](../customization/server.html#env_RTE_JOIN_TOKEN), ou instalado com o `--join` do instalador, apresenta-o uma vez e é adicionado já ativado, sem esperar. Os join tokens não têm página na interface: um admin cria-os através da [API REST](../api/), em `/api/v2/runner`:

| Chamada | O que faz |
|---|---|
| `POST /api/v2/runner/jointoken` | Cria um join token. O corpo contém o seu `name`, e opcionalmente `expiresInHours` (nenhum: nunca expira) e `maxUses` (nenhum: qualquer número de runners) |
| `GET /api/v2/runner/jointoken` | Lista os join tokens, os mais recentes primeiro, com as suas utilizações e se ainda podem ser usados; nunca os próprios tokens |
| `POST /api/v2/runner/jointoken/<id>/revoke` | Revoga-o: deixa de adicionar runners, e continua na lista |
| `DELETE /api/v2/runner/jointoken/<id>` | Elimina-o |

```bash
curl -X POST https://forms.example.com/api/v2/runner/jointoken \
  -H "Authorization: Bearer <token>" -H "Content-Type: application/json" \
  -d '{ "name": "dmz-runners", "expiresInHours": 24, "maxUses": 5 }'
```

A resposta contém o token, que começa por `afj_`, só desta vez: só o seu SHA-256 é guardado. Um runner que o apresenta recebe a mesma credencial e o mesmo runner que um que [pede para aderir](#asking-to-join), já ativado, e a sua descrição nomeia o join token. A partir daí o runner inicia sessão com o seu próprio token, por isso o join token pode expirar ou ser revogado sem o afetar. Revogar ou eliminar um join token mantém os runners que adicionou.

Um join token nunca dá um token novo a um runner aprovado. Quando já existe um runner AnsibleForms com esse nome:

| O runner | O que acontece |
|---|---|
| Aguarda aprovação | Recebe o token novo na sua credencial, e continua a aguardar a aprovação de um admin |
| Está aprovado | Recusado com `409`: *runner '&lt;name&gt;' exists and is approved: a join token cannot give it a new token. Use its current RTE_TOKEN, or have an admin change the token in its credential (or remove the runner) under Connections*. O join token não é consumido |
| Vem do [config seed](../seed/) | Recusado: *runner '&lt;name&gt;' is managed by the config seed: its token is set there* |

Um runner instalado de novo com um token novo inicia portanto sessão com o token da sua credencial, ou um admin altera esse token em **Ligações > Credenciais**, ou elimina o runner para que adira como novo.

---

## Registo em modo base de dados

Um runner Node em modo base de dados, obsoleto desde a 7.3.0, regista-se a si próprio por predefinição, no seu `RTE_URL` ou então no seu próprio endereço e porta. O worker remove um runner destes quando não escreveu nenhum heartbeat durante 10 minutos. Um runner adicionado à mão, pelo config seed ou por um runner num modo socket nunca é removido dessa forma. [`RTE_REGISTER`](../customization/server.html#env_RTE_REGISTER), que liga ou desliga este registo, está obsoleta na 7.3.0 com o modo base de dados: um runner num modo socket pede para aderir, ou adere com um join token. Para gerir esses runners você mesmo entretanto, arranque o runner com `RTE_REGISTER=0` e adicione-o aqui com tipo AnsibleForms, modo **Base de dados (obsoleto)**, e uma credencial AnsibleForms com o seu endereço e o mesmo token. Para o passar para um modo socket, consulte [Modos](../rte/modes.html#database-deprecated).
