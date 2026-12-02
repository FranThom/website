---
layout: default
title: Docker en Podman
parent: RTE Runner
grand_parent: RTE
nav_order: 1
translated_from: adefbdd29f7fd364ef24321136ac32d8fd3b4873
---

# De RTE Runner op Docker en Podman
{: .no_toc }

Draai de Runner op een containerhost, zijn jobs in containers ernaast
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Voordat je begint

De Runner start een container per job via de API van de engine, dus hij heeft de socket van de engine nodig en verder niets van de host.

1. Kies een token voor hem, minstens 16 tekens, als `RTE_TOKEN`: de controller bewaart het voor hem zodra hij lid is.
2. Heb eventueel een [jointoken](../../runners/registration.html#join-tokens) (`afj_...`) als `RTE_JOIN_TOKEN`: het keurt de Runner
   de eerste keer meteen goed. Zonder jointoken keurt een admin hem goed onder **Verbindingen > Runners** (zie
   [Een RTE goedkeuren](../../runners/registration.html#approving-an-rte)).
3. Geef hem een naam met `RTE_NAME`: zonder naam heet hij `rte-<hostname>-<port>`, wat met de container verandert.

De container van elke job draait het image dat `RTE_IMAGE` noemt, standaard `ghcr.io/ansibleforms/ansibleforms-rte-core:7`: de host haalt
het op als hij het nog niet heeft.

---

## Docker

Koppel de Docker-socket, en geef de gebruiker van de Runner (uid 1000) de groep van de socket zodat hij hem mag openen.

```bash
docker run -d --name af-runner --restart unless-stopped \
  -e CONTROLLER_URL=https://forms.example.com \
  -e RTE_NAME=runner-1 -e RTE_TOKEN=<at least 16 characters> \
  -e RTE_JOIN_TOKEN=<a join token, afj_...> \
  -v /var/run/docker.sock:/var/run/docker.sock --group-add "$(stat -c %g /var/run/docker.sock)" \
  -v af-runner:/app/dist/persistent \
  ghcr.io/ansibleforms/ansibleforms-rte-runner:7
```

Het volume op `/app/dist/persistent` bevat zijn spool en zijn bestandscache: bewaar het, zodat een herstarte Runner verder leest waar hij
stopte. Niets hoeft een uitgaande Runner te bereiken: publiceer geen poort.

---

## Docker Compose

Hetzelfde als een service, met zijn toestand op een benoemd volume.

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

Zet `RTE_ENGINE=podman` en koppel de Podman-socket waar de Runner hem zoekt, `/run/podman/podman.sock`.

```bash
podman run -d --name af-runner --restart unless-stopped \
  -e CONTROLLER_URL=https://forms.example.com \
  -e RTE_NAME=runner-1 -e RTE_TOKEN=<at least 16 characters> \
  -e RTE_ENGINE=podman \
  -v /run/podman/podman.sock:/run/podman/podman.sock \
  -v af-runner:/app/dist/persistent \
  ghcr.io/ansibleforms/ansibleforms-rte-runner:7
```

De Runner draait als uid 1000, dus die gebruiker moet de socket kunnen openen. De socket van een rootless Podman staat onder
`$XDG_RUNTIME_DIR/podman/podman.sock`: koppel die in de plaats. Een socket die elders gekoppeld is, noem je met `RTE_ENGINE_SOCKET`.

---

## Inkomend

Een inkomende Runner luistert op zijn `PORT`, en de controller belt hem daar.

```bash
docker run -d --name af-runner --restart unless-stopped -p 8000:8000 \
  -e RTE_MODE=inbound -e CONTROLLER_URL=https://forms.example.com \
  -e RTE_URL=http://runner-1.example.com:8000 \
  -e RTE_NAME=runner-1 -e RTE_TOKEN=<at least 16 characters> \
  -v /var/run/docker.sock:/var/run/docker.sock --group-add "$(stat -c %g /var/run/docker.sock)" \
  -v af-runner:/app/dist/persistent \
  ghcr.io/ansibleforms/ansibleforms-rte-runner:7
```

Met `CONTROLLER_URL` vraagt hij om lid te worden, en `RTE_URL` is het adres dat de controller belt. Zonder `CONTROLLER_URL` doet hij geen
aanroep: voeg zijn runner toe onder **Verbindingen > Runners**, type RTE, modus **Inkomend**, zoals [Inkomend](../modes.html#inbound) laat zien.

---

## Hostmappen in de jobs

Vanaf 7.9.0 geeft `RTE_JOB_MOUNTS`, zoals "Paths to expose to isolated jobs" van AWX, de container van elke job mappen of bestanden van de host.

Het is een lijst `host:container[:ro|rw]` gescheiden door komma's, beide paden absoluut en alleen-lezen tenzij `rw`, voor een `ansible.cfg`,
rollen, collecties of python-packages die op de host bewaard worden. Een Runner met een foute invoer start niet, en zegt welke:

```bash
-e RTE_JOB_MOUNTS=/app/dist/persistent/ansible/roles:/etc/ansible/roles,/app/dist/persistent/ssh:/home/node/.ssh
```

Het eerste pad is dat van de Runner zelf. In een container van dezelfde engine vindt hij bij de eerste job zijn eigen koppelingen en geeft hij
de job de hostmap achter de koppeling waaronder dat pad valt: hierboven de mappen van het volume `af-runner`. Direct op een host gedraaid,
zoals [de binary](#the-binary), zijn de paden van de Runner die van de host.

`PYTHONPATH` bereikt, als het op de Runner gezet is, ook elke job, voor python-packages die zo gekoppeld zijn. Op Kubernetes koppelt dezelfde
instelling in plaats daarvan volumes van de pod van de Runner (zie [De volumes van de Runner in de jobs](kubernetes.html#the-runners-volumes-in-the-jobs)).

---

## De binary

Elke release van [ansibleforms/runner](https://github.com/ansibleforms/runner/releases) heeft statische Linux-binary's voor amd64 en arm64.

```bash
curl -fLO https://github.com/ansibleforms/runner/releases/latest/download/ansibleforms-rte-runner_linux_amd64
curl -fLO https://github.com/ansibleforms/runner/releases/latest/download/SHA256SUMS
sha256sum --check --ignore-missing SHA256SUMS
install -m 0755 ansibleforms-rte-runner_linux_amd64 /usr/local/bin/ansibleforms-rte-runner
```

Hij leest dezelfde [instellingen](settings.html) uit zijn omgeving en draait elke job nog steeds in een container, dus de host heeft Docker of
Podman nodig, en de gebruiker van de binary heeft toegang tot de socket nodig. Hij kopieert zichzelf in de container van elke job. Zijn spool
en bestandscache staan standaard in mappen onder `/app/dist/persistent`: wijs op een host `RTE_SPOOL_PATH` en `RTE_CACHE_PATH` naar eigen mappen.

```bash
CONTROLLER_URL=https://forms.example.com \
RTE_NAME=runner-1 RTE_TOKEN=<at least 16 characters> \
RTE_SPOOL_PATH=/var/lib/af-runner/spool RTE_CACHE_PATH=/var/lib/af-runner/files \
ansibleforms-rte-runner
```

`ansibleforms-rte-runner version` toont zijn versie, en `ansibleforms-rte-runner health` controleert of een draaiende Runner op zijn `PORT` luistert.
