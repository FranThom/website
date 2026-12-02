---
layout: default
title: Docker e Podman
parent: RTE Runner
grand_parent: RTE
nav_order: 1
translated_from: adefbdd29f7fd364ef24321136ac32d8fd3b4873
---

# O RTE Runner em Docker e Podman
{: .no_toc }

Executar o Runner num host de contentores, com as suas tarefas em contentores ao lado dele
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Antes de começar

O Runner arranca um contentor por tarefa através da API do motor, por isso precisa do socket do motor e de nada mais do host.

1. Escolha-lhe um token, de pelo menos 16 caracteres, como `RTE_TOKEN`: o controlador guarda-o para ele quando adere.
2. Opcionalmente, tenha um [join token](../../runners/registration.html#join-tokens) (`afj_...`) como `RTE_JOIN_TOKEN`: aprova o
   Runner de imediato, da primeira vez. Sem ele, um admin aprova-o em **Ligações > Runners** (consulte
   [Aprovar um RTE](../../runners/registration.html#approving-an-rte)).
3. Dê-lhe um nome com `RTE_NAME`: sem ele chama-se `rte-<hostname>-<port>`, que muda com o contentor.

O contentor de cada tarefa corre a imagem que `RTE_IMAGE` indica, `ghcr.io/ansibleforms/ansibleforms-rte-core:7` por predefinição: o host
obtém-na quando não a tem.

---

## Docker

Monte o socket do Docker, e dê ao utilizador do Runner (uid 1000) o grupo do socket para que o possa abrir.

```bash
docker run -d --name af-runner --restart unless-stopped \
  -e CONTROLLER_URL=https://forms.example.com \
  -e RTE_NAME=runner-1 -e RTE_TOKEN=<at least 16 characters> \
  -e RTE_JOIN_TOKEN=<a join token, afj_...> \
  -v /var/run/docker.sock:/var/run/docker.sock --group-add "$(stat -c %g /var/run/docker.sock)" \
  -v af-runner:/app/dist/persistent \
  ghcr.io/ansibleforms/ansibleforms-rte-runner:7
```

O volume em `/app/dist/persistent` guarda o seu spool e a sua cache de ficheiros: mantenha-o, para que um Runner reiniciado continue onde parou.
Nada precisa de chegar a um Runner de saída: não publique nenhuma porta.

---

## Docker Compose

O mesmo como serviço, com o seu estado num volume com nome.

```yaml
services:
  runner:
    image: ghcr.io/ansibleforms/ansibleforms-rte-runner:7
    restart: unless-stopped
    environment:
      CONTROLLER_URL: https://forms.example.com
      RTE_NAME: runner-1
      RTE_TOKEN: ${RTE_TOKEN}
      RTE_JOIN_TOKEN: ${RTE_JOIN_TOKEN}
    group_add:
      - ${DOCKER_GID}           # the group of /var/run/docker.sock on the host
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
      - runner:/app/dist/persistent
volumes:
  runner:
```

---

## Podman

Defina `RTE_ENGINE=podman` e monte o socket do Podman onde o Runner o procura, `/run/podman/podman.sock`.

```bash
podman run -d --name af-runner --restart unless-stopped \
  -e CONTROLLER_URL=https://forms.example.com \
  -e RTE_NAME=runner-1 -e RTE_TOKEN=<at least 16 characters> \
  -e RTE_ENGINE=podman \
  -v /run/podman/podman.sock:/run/podman/podman.sock \
  -v af-runner:/app/dist/persistent \
  ghcr.io/ansibleforms/ansibleforms-rte-runner:7
```

O Runner corre como uid 1000, por isso esse utilizador tem de conseguir abrir o socket. O socket de um Podman sem root está em
`$XDG_RUNTIME_DIR/podman/podman.sock`: monte esse em vez do outro. Um socket montado noutro sítio indica-se com `RTE_ENGINE_SOCKET`.

---

## Entrada

Um Runner de entrada escuta na sua `PORT`, e o controlador liga-se a ele aí.

```bash
docker run -d --name af-runner --restart unless-stopped -p 8000:8000 \
  -e RTE_MODE=inbound -e CONTROLLER_URL=https://forms.example.com \
  -e RTE_URL=http://runner-1.example.com:8000 \
  -e RTE_NAME=runner-1 -e RTE_TOKEN=<at least 16 characters> \
  -v /var/run/docker.sock:/var/run/docker.sock --group-add "$(stat -c %g /var/run/docker.sock)" \
  -v af-runner:/app/dist/persistent \
  ghcr.io/ansibleforms/ansibleforms-rte-runner:7
```

Com `CONTROLLER_URL` pede para aderir, e `RTE_URL` é o endereço a que o controlador se liga. Sem `CONTROLLER_URL` não faz nenhuma chamada:
adicione o seu runner em **Ligações > Runners**, tipo RTE, modo **Entrada**, como mostra [Entrada](../modes.html#inbound).

---

## Pastas do host nas tarefas

A partir da 7.9.0, como os "Paths to expose to isolated jobs" do AWX, `RTE_JOB_MOUNTS` dá ao contentor de cada tarefa pastas ou ficheiros do host.

É uma lista separada por vírgulas de `host:container[:ro|rw]`, com ambos os caminhos absolutos e só de leitura salvo `rw`, para um `ansible.cfg`,
roles, coleções ou pacotes python guardados no host. Um Runner com uma entrada errada não arranca, e indica qual:

```bash
-e RTE_JOB_MOUNTS=/app/dist/persistent/ansible/roles:/etc/ansible/roles,/app/dist/persistent/ssh:/home/node/.ssh
```

O primeiro caminho é o do próprio Runner. Num contentor do mesmo motor, encontra as suas próprias montagens na primeira tarefa e dá à tarefa a
pasta do host por trás da montagem em que esse caminho está: acima, as pastas do volume `af-runner`. Executado diretamente num host, como
[o binário](#the-binary), os caminhos do Runner são os do host.

`PYTHONPATH`, quando está definida no Runner, também chega a cada tarefa, para pacotes python montados desta forma. Em Kubernetes a mesma
definição monta antes volumes do pod do Runner (consulte [Os volumes do Runner nas tarefas](kubernetes.html#the-runners-volumes-in-the-jobs)).

---

## O binário

Cada release de [ansibleforms/runner](https://github.com/ansibleforms/runner/releases) tem binários Linux estáticos para amd64 e arm64.

```bash
curl -fLO https://github.com/ansibleforms/runner/releases/latest/download/ansibleforms-rte-runner_linux_amd64
curl -fLO https://github.com/ansibleforms/runner/releases/latest/download/SHA256SUMS
sha256sum --check --ignore-missing SHA256SUMS
install -m 0755 ansibleforms-rte-runner_linux_amd64 /usr/local/bin/ansibleforms-rte-runner
```

Lê as mesmas [definições](settings.html) do seu ambiente e continua a executar cada tarefa num contentor, por isso o host precisa de Docker
ou Podman, e o utilizador do binário precisa de acesso ao socket. Copia-se a si próprio para o contentor de cada tarefa. O seu spool e a sua
cache de ficheiros ficam por predefinição em pastas sob `/app/dist/persistent`: num host, aponte `RTE_SPOOL_PATH` e `RTE_CACHE_PATH` para pastas suas.

```bash
CONTROLLER_URL=https://forms.example.com \
RTE_NAME=runner-1 RTE_TOKEN=<at least 16 characters> \
RTE_SPOOL_PATH=/var/lib/af-runner/spool RTE_CACHE_PATH=/var/lib/af-runner/files \
ansibleforms-rte-runner
```

`ansibleforms-rte-runner version` imprime a sua versão, e `ansibleforms-rte-runner health` verifica que um Runner em execução escuta na sua `PORT`.
