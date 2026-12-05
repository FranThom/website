---
layout: default
title: Docker
parent: Instalação
nav_order: 3
translated_from: eea3057f4f07c8768faf7d07b1f41c4a776c8b2e
---

# Docker
{: .no_toc }

A aplicação e o seu runner em Docker ou Podman, com um MySQL próprio
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Pode executar o AnsibleForms com Docker ou Podman como dois contentores, a aplicação e o [runner](../rte/runner/) que arranca um contentor para cada tarefa, ligados a uma base de dados MySQL.

---

## Pré-requisitos

Antes de começar, precisa de:

* **Docker ou Podman** : um deles instalado e em execução
* **MySQL** : instalado e em execução

---

## Instale o MySQL

Instale o MySQL 8+, ou o MariaDB, num servidor Linux que o contentor consiga alcançar:

<div class="af-tabs" data-tab-group="linux">
<div class="af-tab-list" role="tablist">
<button type="button" role="tab" class="af-tab" data-tab="ubuntu" aria-selected="true">Ubuntu</button>
<button type="button" role="tab" class="af-tab" data-tab="debian" aria-selected="false">Debian</button>
<button type="button" role="tab" class="af-tab" data-tab="rhel" aria-selected="false">RHEL / Rocky / Alma</button>
</div>
<div class="af-tab-panel" role="tabpanel" data-tab="ubuntu" markdown="1">

O Ubuntu inclui o MySQL 8:

```bash
sudo apt-get update
sudo apt-get install -y mysql-server
sudo systemctl enable --now mysql
sudo mysql_secure_installation
```

</div>
<div class="af-tab-panel" role="tabpanel" data-tab="debian" markdown="1" hidden>

O Debian inclui o MariaDB em vez do MySQL, que o AnsibleForms também suporta:

```bash
sudo apt-get update
sudo apt-get install -y mariadb-server
sudo systemctl enable --now mariadb
sudo mariadb-secure-installation
```

</div>
<div class="af-tab-panel" role="tabpanel" data-tab="rhel" markdown="1" hidden>

O RHEL 8 e posteriores, e as suas recompilações, incluem o MySQL 8 no AppStream:

```bash
sudo dnf install -y mysql-server
sudo systemctl enable --now mysqld
sudo mysql_secure_installation
```

</div>
</div>

O AnsibleForms liga-se à base de dados pela rede, como `DB_USER` com `DB_PASSWORD`. Dê-lhe um utilizador próprio, com direitos apenas sobre o esquema `AnsibleForms`, e não o root:

```sql
CREATE USER 'ansibleforms'@'%' IDENTIFIED BY '<password>';
GRANT ALL PRIVILEGES ON `AnsibleForms`.* TO 'ansibleforms'@'%';
```

É tudo o que o AnsibleForms precisa: com isso, cria e atualiza o seu esquema e faz as suas cópias de segurança. A página **Estado** e o registo avisam quando o utilizador tem direitos sobre todas as bases de dados. No Ubuntu e no Debian o servidor escuta apenas em localhost: defina `bind-address` na sua configuração para que os contentores o consigam alcançar.

---

## Prepare as pastas

O AnsibleForms 7 é executado em dois contentores: a aplicação e o [Runner](../rte/runner/), que executa cada tarefa num contentor próprio. Ambos montam uma pasta para a sua configuração, formulários, playbooks, registos e certificados, e uma pasta para a chave SSH. As imagens são executadas como o utilizador `node` (uid 1000), por isso dê a esse utilizador as duas pastas:

```bash
sudo mkdir -p /srv/apps/ansibleforms/persistent /srv/apps/ansibleforms/ssh
sudo chown -R 1000:1000 /srv/apps/ansibleforms/persistent /srv/apps/ansibleforms/ssh
```

Coloque as definições da aplicação num ficheiro de ambiente: a ligação à base de dados, [`ENCRYPTION_SECRET`](../customization/security.html#env_ENCRYPTION_SECRET) antes de guardar qualquer credencial, o token que a aplicação e o runner partilham ([`RTE_TOKEN`](../customization/server.html#env_RTE_TOKEN), com pelo menos 16 caracteres) e o config seed que declara o runner:

```bash
sudo tee /srv/apps/ansibleforms/ansibleforms.env > /dev/null <<'END'
DB_HOST=192.168.0.1
DB_PORT=3306
DB_USER=ansibleforms
DB_PASSWORD=<password>
ENCRYPTION_SECRET=<a long random string>
RTE_TOKEN=<at least 16 characters>
CONFIG_SEED_PATH=/app/dist/persistent/seed.yaml
END
sudo chmod 600 /srv/apps/ansibleforms/ansibleforms.env
```

O runner recebe um ficheiro próprio, sem as definições da base de dados. A aplicação liga-se a ele e mantém um WebSocket aberto (`RTE_MODE=inbound`, consulte [Modos](../rte/modes.html)), e as tarefas obtêm os seus playbooks a partir das mesmas pastas (`RTE_FILES=local`). Cada tarefa corre num contentor de [`ansibleforms-rte-full`](https://github.com/ansibleforms/ansibleforms/pkgs/container/ansibleforms-rte-full) (`RTE_IMAGE`), que também recebe a chave SSH (`RTE_JOB_MOUNTS`, consulte [As definições do runner](../rte/runner/settings.html#the-jobs)):

```bash
sudo tee /srv/apps/ansibleforms/rte.env > /dev/null <<'END'
RTE_MODE=inbound
RTE_TOKEN=<the same token>
RTE_FILES=local
PORT=8000
HTTPS=0
RTE_IMAGE=ghcr.io/ansibleforms/ansibleforms-rte-full:7
RTE_JOB_MOUNTS=/home/node/.ssh:/home/node/.ssh:rw
END
sudo chmod 600 /srv/apps/ansibleforms/rte.env
```

O [config seed](../seed/) declara uma credencial AnsibleForms com o endereço do runner e o seu token, e o runner predefinido `rte` que inicia sessão com ela:

```bash
sudo tee /srv/apps/ansibleforms/persistent/seed.yaml > /dev/null <<'END'
version: 1
credentials:
  items:
    - name: rte
      credential_type: rte
      url: http://rte:8000
      password: ${RTE_TOKEN}
runners:
  items:
    - name: rte
      type: rte
      rte_mode: inbound
      credential: rte
      is_default: true
END
sudo chown 1000:1000 /srv/apps/ansibleforms/persistent/seed.yaml
```

---

## Inicie os contentores

Execute as imagens publicadas no GitHub Container Registry (consulte [Tags da imagem](./#image-tags)): [`ghcr.io/ansibleforms/ansibleforms`](https://github.com/ansibleforms/ansibleforms/pkgs/container/ansibleforms) para a aplicação e [`ghcr.io/ansibleforms/ansibleforms-rte-runner`](https://github.com/ansibleforms/runner/pkgs/container/ansibleforms-rte-runner) para o runner. O seed adiciona o runner em **Ligações > Runners** como `rte`, o predefinido, por isso os formulários de playbook são executados nele sem mais configuração. O runner arranca o contentor de cada tarefa através do socket do motor, por isso monta esse socket e junta-se ao seu grupo. A aplicação cria o esquema no primeiro arranque e liga-se ao runner assim que ambos estiverem em execução:

<div class="af-tabs" data-tab-group="engine">
<div class="af-tab-list" role="tablist">
<button type="button" role="tab" class="af-tab" data-tab="docker" aria-selected="true">Docker</button>
<button type="button" role="tab" class="af-tab" data-tab="podman" aria-selected="false">Podman</button>
</div>
<div class="af-tab-panel" role="tabpanel" data-tab="docker" markdown="1">

```bash
docker network create ansibleforms

docker run -d --name ansibleforms --network ansibleforms -p 8000:8000 --restart unless-stopped \
  --env-file /srv/apps/ansibleforms/ansibleforms.env \
  -v /srv/apps/ansibleforms/persistent:/app/dist/persistent \
  -v /srv/apps/ansibleforms/ssh:/home/node/.ssh \
  ghcr.io/ansibleforms/ansibleforms:7

docker run -d --name rte --network ansibleforms --restart unless-stopped \
  --env-file /srv/apps/ansibleforms/rte.env \
  -v /srv/apps/ansibleforms/persistent:/app/dist/persistent \
  -v /srv/apps/ansibleforms/ssh:/home/node/.ssh \
  -v /var/run/docker.sock:/var/run/docker.sock --group-add "$(stat -c %g /var/run/docker.sock)" \
  ghcr.io/ansibleforms/ansibleforms-rte-runner:7
```

Depois de iniciados, os dois contentores aparecem na lista:

```bash
docker ps
CONTAINER ID   IMAGE                                            COMMAND                  CREATED          STATUS                    PORTS                    NAMES
5c0e2a91d7f4   ghcr.io/ansibleforms/ansibleforms-rte-runner:7   "/sbin/tini -- ansib…"   10 seconds ago   Up 9 seconds (healthy)                             rte
d91f7b05b67e   ghcr.io/ansibleforms/ansibleforms:7              "/usr/bin/tini -- no…"   2 minutes ago    Up 2 minutes (healthy)    0.0.0.0:8000->8000/tcp   ansibleforms
```

</div>
<div class="af-tab-panel" role="tabpanel" data-tab="podman" markdown="1" hidden>

O Podman aceita as mesmas opções e não precisa de um serviço, mas o runner precisa do seu socket de API (`sudo systemctl enable --now podman.socket`) e de `RTE_ENGINE=podman`:

```bash
podman network create ansibleforms

podman run -d --name ansibleforms --network ansibleforms -p 8000:8000 --restart unless-stopped \
  --env-file /srv/apps/ansibleforms/ansibleforms.env \
  -v /srv/apps/ansibleforms/persistent:/app/dist/persistent \
  -v /srv/apps/ansibleforms/ssh:/home/node/.ssh \
  ghcr.io/ansibleforms/ansibleforms:7

podman run -d --name rte --network ansibleforms --restart unless-stopped \
  --env-file /srv/apps/ansibleforms/rte.env -e RTE_ENGINE=podman \
  -v /srv/apps/ansibleforms/persistent:/app/dist/persistent \
  -v /srv/apps/ansibleforms/ssh:/home/node/.ssh \
  -v /run/podman/podman.sock:/run/podman/podman.sock --group-add "$(stat -c %g /run/podman/podman.sock)" \
  ghcr.io/ansibleforms/ansibleforms-rte-runner:7
```

Depois de iniciados, os dois contentores aparecem na lista:

```bash
podman ps
```

Com o Podman rootless, monte antes `$XDG_RUNTIME_DIR/podman/podman.sock` em `/run/podman/podman.sock`, e substitua `--group-add` por `--user 0`: num contentor rootless, o root é o utilizador que corre o Podman.

</div>
</div>

A aplicação escuta na porta `8000`, por HTTP, a menos que defina `HTTPS=1`. O runner não é publicado no host: só a aplicação se liga a ele, dentro da rede. O contentor de uma tarefa continua durante um reinício do runner, que retoma a leitura onde parou.

O socket do motor dá ao runner todos os direitos desse motor no host: dedique esse servidor ao AnsibleForms. Consulte [O runner em Docker e Podman](../rte/runner/docker.html) para mais. Quando os seus playbooks precisarem de mais coleções ou bibliotecas Python, construa uma imagem própria e indique-a como `RTE_IMAGE` (consulte [Construir o seu próprio RTE](../rte/images.html#build-your-own-rte)).

---

## Teste a aplicação

Quando os contentores estiverem a funcionar, abra o AnsibleForms num navegador:

* Abra `http://your_ip:8000` (ou HTTPS, se definiu `HTTPS=1`)
* Inicie sessão como `admin` / `AnsibleForms!123` (ou com a palavra-passe que definiu com `ADMIN_PASSWORD`) e escolha uma nova palavra-passe
* Verifique em **Ligações > Runners** que o runner aparece como `rte`, o runner predefinido, e que a sua página mostra a **Ligação** como **Ligado**
* Próximos passos:
  * Crie formulários adicionando ficheiros YAML à pasta `forms` ou usando o designer incorporado
  * Adicione os seus playbooks à pasta `playbooks` da pasta persistente montada
  * Adicione uma ligação LDAP
  * Adicione utilizadores e grupos
  * Adicione runners para formulários de template: AWX, AAP ou Ascender, Semaphore, Rundeck ou Jenkins
  * Adicione credenciais para ligações externas, como outros servidores MySQL ou APIs REST, ou para passar a playbooks Ansible
