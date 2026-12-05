---
layout: default
title: Kubernetes
parent: Atualizar
nav_order: 4
translated_from: fa2d66055d3b9129c2c23753cd54bd4f646cb3ad
---

# Kubernetes
{: .no_toc }

Atualize uma instalação feita com o chart de Helm
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Cada versão do chart implementa uma versão do AnsibleForms. Uma atualização instala uma versão mais recente do chart com os seus valores existentes; os dados nos volumes persistentes são preservados. Uma atualização que não altera nada deixa os pods intactos.

---

## Antes de atualizar

Prepare a atualização para poder voltar atrás se algo correr mal:

* **Faça uma cópia de segurança** em **Definições → Cópias de segurança**. A nova versão atualiza o esquema da base de dados no primeiro arranque.
* **Leia o [registo de alterações](../changelog)** das versões entre a sua e a nova.
* **Vai passar para uma nova versão principal?** Siga primeiro [Atualizar para a v7](../upgrade-7.html).
* **Leia o [registo de alterações](https://github.com/ansibleforms/helm-charts/blob/main/charts/ansibleforms/CHANGELOG.md) do chart** para ver as alterações aos valores.
* **Com credenciais geradas** (`secrets.generate`), faça uma cópia de segurança do Secret `<release>-secrets`: o `ENCRYPTION_SECRET` não pode ser recuperado.
* **Vem da 7.2?** O runner no pod do servidor muda de modo: consulte [Da 7.2 para a 7.3](#from-72-to-73).
* **Vem da 7.8?** O runner executa cada tarefa num pod próprio: consulte [Da 7.8 para a 7.9](#from-78-to-79).

---

## Da 7.2 para a 7.3

O chart 7.3.0 tira o runner ao lado da aplicação, o runner Node até ao chart 7.9.0, do modo base de dados, descontinuado na 7.3.0 e removido na 8.0.0. A aplicação liga-se a ele em `127.0.0.1` e mantém um WebSocket aberto (`RTE_MODE=inbound`, consulte [Modos](../rte/modes.html)):

* O contentor `rte` deixa de receber `DB_HOST`, `DB_USER`, `DB_PASSWORD`, `ENCRYPTION_SECRET` ou `RTE_URL`, e obtém os ficheiros da tarefa a partir do volume partilhado (`RTE_FILES=local`)
* O config seed do chart declara uma credencial AnsibleForms com o token e o endereço, e o runner, `rte_mode: inbound`, que inicia sessão com ela. Com o seed do chart, não há nada a fazer
* Com `containers.rte.seedRunner: false`, ou um config seed seu (`CONFIG_SEED_PATH`), o runner deixa de se adicionar a si próprio. Declare-o por si, no seu seed ou em **Ligações → Runners**: uma credencial AnsibleForms com `http://127.0.0.1:<port>` e o token, e um runner do tipo AnsibleForms com `rte_mode: inbound` que a indique. As notas que o Helm imprime depois da atualização mostram como

Desde a 7.3.0 o chart também instala um runner sozinho, com `runner.enabled` (consulte [Um Runner em Kubernetes](../installation/kubernetes.html#a-runner-on-kubernetes)).

---

## Da 7.8 para a 7.9

O chart 7.9.0 executa o [Runner](../rte/runner/) em Go em vez do runner Node, cada tarefa num pod próprio (consulte [Escolha a imagem do RTE](../installation/kubernetes.html#4-choose-the-rte-image)):

* Ficheiros do playbook no volume partilhado: no seu repositório ou em `containers.rte.podPerJob.mounts`
* `containers.rte.podPerJob.enabled: false` mantém o runner Node, cada tarefa no seu contentor como antes
* `keepOnUninstall` mantém os volumes e as chaves no `helm uninstall`, consulte [Desinstalar](../installation/kubernetes.html#uninstalling)

### Playbooks que usam roles ou coleções do volume

No Docker cada tarefa recebe os roles e as coleções do volume, em `/etc/ansible/roles` e `/etc/ansible/collections`. No Kubernetes o pod de uma tarefa só monta o que [`containers.rte.podPerJob.mounts`](../installation/kubernetes.html#4-choose-the-rte-image) indica, e um playbook que os usa falha.

Monte ambos no pod de cada tarefa, só de leitura, no seu ficheiro de valores:

```yaml
containers:
  rte:
    podPerJob:
      mounts:
        - path: /app/dist/persistent/ansible/roles          # no contentor rte
          mountPath: /etc/ansible/roles                     # no pod de cada tarefa
        - path: /app/dist/persistent/ansible/collections
          mountPath: /etc/ansible/collections
```

Um caminho tem de existir antes no volume, ou o Kubernetes cria uma pasta vazia de root: como `ansible.cfg`, todas as tarefas falham.

---

## 1. Encontre a nova versão do chart

Atualize o repositório de charts e liste as versões do chart disponíveis:

```bash
helm repo update
helm search repo ansibleforms/ansibleforms --versions
```

---

## 2. Atualize a release

Execute o mesmo comando `helm upgrade` que na instalação, com o seu ficheiro de valores e a nova versão do chart:

```bash
helm upgrade --install ansibleforms ansibleforms/ansibleforms \
  --namespace ansibleforms \
  --values my_values.yaml \
  --version 7.0.0
```

Com o registo OCI, use `oci://ghcr.io/ansibleforms/charts/ansibleforms` como chart.

---

## 3. Verifique a atualização

Espere pelos novos pods e depois execute o teste do chart, que verifica tanto o servidor web como a ligação à base de dados:

```bash
kubectl -n ansibleforms get pods -w
helm test ansibleforms --namespace ansibleforms --logs
```

No AnsibleForms, **Ajuda → Acerca de** mostra a versão em execução, e **Definições → Estado** mostra a saúde da base de dados, do esquema e dos outros sistemas de que o AnsibleForms depende.

---

## Reverter

O Helm guarda o histórico da release. Para voltar à revisão anterior:

```bash
helm history ansibleforms --namespace ansibleforms
helm rollback ansibleforms --namespace ansibleforms
```

Se não arrancar na base de dados atualizada, restaure a sua cópia de segurança (consulte o [README](https://github.com/ansibleforms/helm-charts/tree/main/charts/ansibleforms) do chart).
