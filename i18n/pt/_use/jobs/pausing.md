---
layout: default
title: Pausar tarefas
parent: Tarefas
nav_order: 3.5
translated_from: 91a2130642f25e7f03d73d9ee3a1a5176db287e5
---

# Pausar tarefas
{: .no_toc }

Suspender uma tarefa em execução entre dois passos, e deixá-la continuar mais tarde
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

A partir da 7.10.0 uma tarefa pode ser pausada e retomada, e um playbook sobrevive ao reinício do seu runner.

---

## O que faz uma pausa

Uma pausa nunca para uma tarefa a meio: o que corre agora termina, e a tarefa espera antes do passo seguinte.

| Tarefa | Pausa | Enquanto está em pausa |
|---|---|---|
| Um playbook num runner do AnsibleForms | Antes da sua tarefa Ansible seguinte | O seu processo espera, vivo, e ocupa um lugar do seu runner |
| Um workflow | Quando os nós em execução terminam, antes do nó seguinte | Nada corre; qualquer nó controlador a retoma |

Um workflow pausa por inteiro: um nó que executa um playbook termina-o, e um nó nunca é pausado sozinho.

As outras tarefas não podem ser pausadas e oferecem apenas **Interromper**:

* as tarefas do AWX, AAP e Ascender, e as do Semaphore, Rundeck e Jenkins;
* uma tarefa multistep (obsoleta).

A saída indica `Paused by` e `Resumed by` com o utilizador, e a duração não conta o tempo em pausa.

---

## Quem pode pausar uma tarefa

Pausar e retomar exigem os mesmos direitos que interromper, sem uma opção de função própria:

| Utilizador | Pode pausar e retomar |
|---|---|
| O dono da tarefa | As suas próprias tarefas |
| Admin (função `admin`), ou opção de função `manageAllJobs` | Qualquer tarefa |

`showAllJobLogs` mostra as tarefas de outros utilizadores, mas não permite pausá-las.

---

## Pausar e retomar

Uma tarefa que pode ser pausada tem um botão laranja na página, entre **Em execução** e **Interromper**, e no formulário:

* **Pausar após a tarefa Ansible atual**, para um playbook;
* **Pausar após o passo atual**, para um workflow.

Depois de pedida, o botão diz **Pausa pedida** até a tarefa chegar à pausa. A tarefa passa então ao estado `paused`, o seu tempo para, e a sua página abre no fim da saída, com **Retomar** a laranja e a caixa final chamada **Hora de pausa**.

A linha de título da página da tarefa oferece também **Pausar tarefa** e **Retomar tarefa**. Na API, são `POST /api/v2/job/{id}/pause` e `POST /api/v2/job/{id}/resume`; uma retoma enviada antes de a pausa ser atingida anula-a.

---

## A lista Em pausa

O menu **Tarefas** lista-as em **Presente**, como **Em pausa** (`/jobs/paused`), com a contagem a laranja se houver alguma. As tarefas marcadas são retomadas em conjunto com **Retomar**, ou interrompidas com **Interromper**, que pergunta antes. O menu da linha (⋮) de uma tarefa em pausa oferece também **Retomar** e **Interromper**.

---

## O limite de tempo da pausa

Uma tarefa em pausa demasiado tempo é interrompida: um playbook em pausa ocupa um lugar do runner e memória.

| Definição | Predefinição | O que define |
|---|---|---|
| [`JOB_PAUSE_MAX_HOURS`](../customization/features.html#env_JOB_PAUSE_MAX_HOURS) | `24` | As horas que uma tarefa pode ficar em pausa; `0` nunca interrompe nenhuma |
| [`PAUSED_JOBS_CRON`](../customization/system-tasks.html#env_PAUSED_JOBS_CRON) | `*/5 * * * *` | Quando a verificação corre |

O [processo do sistema](system-tasks.html) **Interromper pausas vencidas** verifica as tarefas em pausa a cada 5 minutos e interrompe as que passam do limite, como diz a sua saída. O limite define-se em **Definições > Sistema > Geral**, separador **Tarefas**.

---

## Retomar após o reinício do runner

Um playbook guarda pontos de controlo, para que um reinício do seu runner não o termine como abandonado. Após cada tarefa Ansible, o runner regista os facts de cada host, os resultados registados, os valores de `set_fact` e `include_vars` e a primeira tarefa por terminar, cifrados na base de dados até ao fim.

Quando o seu runner reiniciou sem ele, o playbook fica em pausa em vez de abandonado, e a sua saída diz onde parou. **Retomar** inicia-o de novo na primeira tarefa por terminar, com os seus facts e variáveis, sem os hosts com falha.

Um playbook retoma bem quando:

* cada tarefa tem um `name` sem Jinja, que nenhuma outra tarefa do playbook usa;
* usa `import_tasks` e `import_role`, nenhum `include_tasks`, `include_role`, `add_host` ou `group_by`;
* as suas tarefas são idempotentes: a que corria quando o runner parou corre de novo, em cada host;
* os seus plays correm com a estratégia `linear`, sem `serial` nem `vars_prompt`.

Uma retoma é recusada onde nada pode ser restaurado, por exemplo num bloco com `rescue` ou `always`, ou enquanto um handler notificado ainda não correu. A página esconde então **Retomar**, e a saída diz porquê.

---

## Que runners podem pausar

Pausar um playbook exige um runner 7.10.0 ou posterior, e os seus pontos de controlo um runner num modo de socket:

| Runner | Pausar e retomar | Retomar após um reinício |
|---|---|---|
| [Runner Node](../rte/run.html), modo `outbound` ou `inbound` | Sim | Sim |
| Runner Node, modo `database` obsoleto | Sim | Não: a tarefa termina como abandonada |
| [Runner](../rte/runner/#pause-and-resume), em Go | Sim, em Docker, Podman e Kubernetes | Sim |
| AWX, AAP, Ascender, Semaphore, Rundeck, Jenkins | Não | Não |

No Kubernetes, uma tarefa que o Runner iniciou antes da atualização para 7.10.0 não pode ser pausada: regista a pausa e a tarefa continua. Um playbook iniciado antes da 7.10.0 não guardou pontos de controlo e não pode retomar após um reinício.
