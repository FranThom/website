---
layout: default
title: Tarefas
parent: API REST
nav_order: 2
translated_from: b7a6dc8d6a58968b9bef710a1c005dd1e03e97f2
---

# Tarefas
{: .no_toc }

Lance um formulário, acompanhe a tarefa, aborte-a, relance-a ou aprove-a
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Uma tarefa é uma execução de um formulário. Lance-a com o nome e os valores do formulário, e depois acompanhe-a pelo seu ID.

---

## Lance um formulário

Envie o nome do formulário e os seus valores para `POST /api/v2/job`:

```bash
curl -X POST https://af.example.com/api/v2/job \
  -H "Authorization: Bearer <token>" -H "Content-Type: application/json" \
  -d '{
        "formName": "Create Virtual Machine",
        "extravars": { "vm_name": "test-vm", "datacenter": "dc1" },
        "rawFormData": { "vm_name": "test-vm", "datacenter": "dc1" }
      }'
```

O pedido aceita estas propriedades:

| Propriedade | Significado |
|---|---|
| `formName` | O nome do formulário a lançar. Obrigatório. |
| `extravars` | As variáveis extra da tarefa. `payload` é aceite como outro nome para ela. |
| `rawFormData` | Os valores dos campos do formulário, tal como o navegador os guarda. A [validação do lançamento](../launch-validation/) verifica-os e constrói as extravars a partir deles. |
| `credentials` | Credenciais a passar à tarefa, pelo nome. |
| `files` | Os carregamentos dos campos de ficheiro do formulário (consulte [Carregamento de ficheiros](../launch-validation/file-uploads.html)). |

A resposta contém o ID da nova tarefa:

```json
{ "id": 42 }
```

Para executar a tarefa em modo detalhado, adicione `"__verbose__": true` às extravars. Precisa da opção de função `allowVerboseMode`, caso contrário o lançamento responde `403`.

---

## Carregue um ficheiro

Um formulário com um campo de ficheiro precisa que o ficheiro seja carregado primeiro. Envie-o como a parte multipart `file` para `POST /api/v2/job/upload`:

```bash
curl -X POST https://af.example.com/api/v2/job/upload \
  -H "Authorization: Bearer <token>" -F "file=@firmware.bin"
```

A resposta descreve o carregamento guardado:

```json
{ "fieldname": "file", "originalname": "firmware.bin", "encoding": "7bit", "mimetype": "application/octet-stream",
  "destination": "<UPLOAD_PATH>", "filename": "3f9c...", "path": "<UPLOAD_PATH>/3f9c...", "size": 1048576 }
```

Passe-o sem alterações nos `files` do lançamento, com o nome do campo de ficheiro: `"files": { "firmware": { ... } }`. O servidor verifica-o contra o seu próprio disco (consulte [Carregamento de ficheiros](../launch-validation/file-uploads.html)).

---

## Acompanhe a tarefa

Leia a tarefa pelo seu ID:

```bash
curl https://af.example.com/api/v2/job/42 -H "Authorization: Bearer <token>"
```

A tarefa contém o seu `status`, as suas `extravars` (também como `payload`, o mesmo objeto), os seus `subjobs` e o seu `output`. A saída é HTML com as cores da página da tarefa; adicione `?text=true` para texto simples, mais adequado a um script ou a um registo:

```bash
curl "https://af.example.com/api/v2/job/42?text=true" -H "Authorization: Bearer <token>"
```

O seu `status` é `running` enquanto está em execução, `approve` enquanto aguarda uma aprovação, e `paused` enquanto está [em pausa](#pause-and-resume).

Uma tarefa termina com um destes:

| Estado | Significado |
|---|---|
| `success` | A tarefa terminou sem erros |
| `failed` | A tarefa falhou |
| `warning` | Uma tarefa multistep terminou, mas um passo com `continue` definido falhou pelo caminho |
| `aborted` | A tarefa foi abortada |
| `rejected` | A aprovação foi recusada, por isso o que estava à espera dela não foi executado |
| `abandoned` | O processo que acompanhava a tarefa parou (um reinício, um contentor substituído) e a tarefa foi abandonada |

Uma tarefa em execução num runner quando foi abandonada pode ainda terminar com o seu resultado real, se esse runner acabar por a concluir.

A partir da 7.10.0 a tarefa contém também a sua pausa, que a página da tarefa lê:

| Campo | Significado |
|---|---|
| `pause_requested` | `1` enquanto uma pausa foi pedida e ainda não alcançada, senão `0` |
| `paused_by` | O utilizador que pediu a pausa, até a tarefa ser retomada |
| `paused_at` | Quando a tarefa alcançou a sua pausa, `null` depois de retomada |
| `paused_seconds` | Os segundos das suas pausas anteriores, que a sua duração deixa de fora |
| `ran_before_pause` | Os segundos que correu até à sua pausa, `null` enquanto `paused_at` o for |
| `resume_refused` | Só numa tarefa `paused`: porque não pode continuar (resta apenas abortar), ou `null` quando pode |

Um registo da lista de tarefas contém também `paused_at`, `paused_seconds` e `ran_before_pause`.

---

## Encontre tarefas

`GET /api/v2/job` lista primeiro as tarefas mais recentes, como `{ "count": ..., "records": [ ... ] }`. Estes parâmetros de consulta restringem a lista:

| Parâmetro | Significado |
|---|---|
| `records` | Quantas tarefas, no máximo. A predefinição é [`JOBS_LIST_SIZE`](../customization/features.html#env_JOBS_LIST_SIZE) (1000), e 5000 no máximo, a menos que `JOBS_LIST_SIZE` seja maior. |
| `user`, `user_type` | Apenas as tarefas deste utilizador. `user_type` é `local` quando omitido (`ldap`, `azuread`, `oidc` para os outros). |
| `runner` | Apenas as tarefas executadas neste runner |

```bash
curl "https://af.example.com/api/v2/job?records=20&user=automation" -H "Authorization: Bearer <token>"
```

Um utilizador vê as suas próprias tarefas e as tarefas que aguardam uma aprovação que uma das suas funções pode dar. Um administrador, ou uma função com a opção `showAllJobLogs` ou `manageAllJobs`, vê todas as tarefas. Um registo contém o resumo da tarefa (`id`, `form`, `status`, `start`, `end`, `user`, `runner`, ...); leia a própria tarefa para obter as suas extravars e a sua saída.

`GET /api/v2/job/approvals` responde com um número: quantas tarefas aguardam uma aprovação que o utilizador pode dar.

---

## Mais sobre uma tarefa

Estes endpoints leem mais informação de uma tarefa:

| Chamada | O que devolve |
|---|---|
| `GET /api/v2/job/{id}/rawformdata` | Os valores dos campos com que a tarefa foi lançada, tal como o formulário os guardava. Aplicam-se as mesmas permissões que num relançamento: a sua própria tarefa (ou todas as tarefas para um administrador ou uma função com `manageAllJobs`), um formulário que permita o relançamento, e a opção de função `allowJobRelaunch`. |
| `GET /api/v2/job/{id}/events` | Os eventos estruturados de uma tarefa de playbook (a partir da 7.3.0, para um playbook num runner AnsibleForms da 7.3.0 ou posterior): cada play, tarefa, resultado por host e o recap, com o seu `order`, `type`, `play`, `task`, `host`, `duration` e `time` |
| `GET /api/v2/job/{id}/events/{order}` | Um desses eventos com o seu `result` completo, tal como a janela **Resultado da tarefa** o mostra; `400` quando `order` não é um número inteiro, `404` quando a tarefa não tem esse evento |
| `GET /api/v2/job/{id}/node/{nodeId}` | Um nó de uma tarefa de workflow: `{ "node", "job", "extravars", "artifacts" }`, em que `job` é o ID da tarefa própria do nó, ou `null` quando o nó não foi executado. |
| `GET /api/v2/job/{id}/relaunch-options` | A partir da 7.7.0, o que um relançamento pode ser além do completo: `{ "failedHosts", "fromFailedNode" }` (ver abaixo); `403` para um utilizador que não pode relançar a tarefa |

---

## Outras ações

Estes endpoints atuam sobre uma tarefa existente:

| Chamada | Ação |
|---|---|
| `POST /api/v2/job/{id}/abort` | Abortar uma tarefa em execução ou em pausa |
| `POST /api/v2/job/{id}/pause` | Pausar uma tarefa de playbook ou de workflow em execução após o seu passo atual (ver [Pausar e retomar](#pause-and-resume)) |
| `POST /api/v2/job/{id}/resume` | Retomar uma tarefa em pausa, ou retirar uma pausa ainda não alcançada |
| `POST /api/v2/job/{id}/relaunch` | Relançar uma tarefa, tal como foi executada ou com alterações (consulte [Relançar](../launch-validation/relaunching.html)) |
| `POST /api/v2/job/{id}/approve` | Aprovar uma tarefa que aguarda aprovação; a sua própria tarefa responde `403`, a menos que a sua aprovação defina `allowSelf: true` ou que seja administrador |
| `POST /api/v2/job/{id}/reject` | Rejeitar uma tarefa que aguarda aprovação |
| `GET /api/v2/job/{id}/download` | Descarregar a saída da tarefa |
| `DELETE /api/v2/job/{id}` | Eliminar uma tarefa |

Abortar, aprovar, rejeitar e eliminar respondem com uma mensagem, e um relançamento também com o ID da nova tarefa:

```json
{ "message": "Job has been relaunched with job id 43", "id": 43 }
```

Adicione `?verbose=true` a um relançamento para executar a nova tarefa em modo detalhado, com a opção de função `allowVerboseMode`. Uma tarefa que esteja no estado errado para a ação, por exemplo abortar uma tarefa que já terminou, responde `409`.

### Relançar parte de uma tarefa

A partir da 7.7.0, o corpo de um relançamento pode pedir só parte da tarefa, com uma de duas flags, nunca as duas:

| Corpo | A nova tarefa |
|---|---|
| `{ "failedHostsOnly": true }` | Corre só nos hosts em que a tarefa falhou, como faz **Nos hosts com falha** (ver [Relançar nos hosts com falha](../jobs/actions.html#relaunch-on-the-failed-hosts)) |
| `{ "fromFailedNode": true }` | Relança uma tarefa de workflow que falhou a partir do seu nó com falha (ver [Relançar a partir do nó com falha](../workflows/running.html#relaunch-from-the-failed-node)) |

Qualquer das flags vai com ou sem `values`. Uma nova execução nos hosts com falha responde também com os hosts:

```json
{ "message": "Job 44 re-runs the 2 failed host(s)", "id": 44, "failedHosts": ["web07", "web19"] }
```

Uma tarefa sem hosts com falha para voltar a correr, ou que não pode ser relançada a partir do seu nó com falha, responde `400` com o motivo. As duas flags juntas também respondem `400`.

Para saber de antemão que flag uma tarefa aceita, `GET /api/v2/job/{id}/relaunch-options` responde como a página da tarefa o lê:

```json
{ "failedHosts": ["web07", "web19"], "fromFailedNode": false }
```

`failedHosts` é `null` quando a tarefa não oferece nova execução nos hosts com falha, também quando falhou em todos os hosts, e `fromFailedNode` é `true` para uma tarefa de workflow que falhou e pode correr de novo a partir do seu nó com falha. `GET /api/v2/job/{id}` contém a mesma resposta como `relaunchOptions` para uma tarefa que terminou, `null` para um utilizador que não a pode relançar.

### Pausar e retomar

A partir da 7.10.0 duas chamadas sem corpo seguram uma tarefa entre dois passos e deixam-na continuar (ver [Pausar tarefas](../jobs/pausing.html)):

```bash
curl -X POST https://af.example.com/api/v2/job/42/pause -H "Authorization: Bearer <token>"
curl -X POST https://af.example.com/api/v2/job/42/resume -H "Authorization: Bearer <token>"
```

Uma pausa responde assim que é pedida: a tarefa termina a sua tarefa Ansible (um playbook) ou os seus nós em execução (um workflow), e depois o seu `status` passa a `paused`. Um resume enviado antes disso retira a pausa, e a resposta indica-o com `withdrawn`:

```json
{ "message": "Pause taken back: the job runs on", "id": 42, "withdrawn": true }
```

Ambas exigem os mesmos direitos que abortar: o dono da tarefa, um administrador, ou uma função com `manageAllJobs`, não só `showAllJobLogs`.

Recusam com estas respostas:

| Resposta | Quando |
|---|---|
| `403` | A tarefa é de outro utilizador, e não é administrador nem tem `manageAllJobs` |
| `404` | Nenhuma tarefa tem este ID |
| `409` numa pausa | A tarefa não pode ser pausada, não está em execução, ou já foi pedida uma pausa ou um aborto |
| `409` num resume | A tarefa não está em pausa, ou não pode continuar: a mensagem diz porquê, e resta apenas abortar |

Só um playbook num runner do AnsibleForms e uma tarefa de workflow própria podem ser pausados. Uma tarefa de AWX, AAP, Ascender, Semaphore, Rundeck ou Jenkins, um multistep e um workflow aninhado noutro respondem `409`: aborte-os em vez disso.
