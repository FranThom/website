---
layout: default
title: Docker i Podman
parent: RTE Runner
grand_parent: RTE
nav_order: 1
translated_from: adefbdd29f7fd364ef24321136ac32d8fd3b4873
---

# L'RTE Runner a Docker i Podman
{: .no_toc }

Executa el Runner en un amfitrió de contenidors, amb les seves tasques en contenidors al costat
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Abans de començar

El Runner inicia un contenidor per tasca a través de l'API del motor, així que només necessita el sòcol del motor i res més de l'amfitrió.

1. Tria-li un token, d'almenys 16 caràcters, com a `RTE_TOKEN`: el controlador l'hi guarda quan s'uneix.
2. Opcionalment, tingues un [token d'unió](../../runners/registration.html#join-tokens) (`afj_...`) com a `RTE_JOIN_TOKEN`: aprova el
   Runner a l'instant, la primera vegada. Sense, un admin l'aprova a **Connexions > Runners** (vegeu
   [Aprovar un RTE](../../runners/registration.html#approving-an-rte)).
3. Dona-li un nom amb `RTE_NAME`: sense, es diu `rte-<hostname>-<port>`, que canvia amb el contenidor.

El contenidor de cada tasca executa la imatge que nomena `RTE_IMAGE`, per defecte `ghcr.io/ansibleforms/ansibleforms-rte-core:7`: l'amfitrió
la baixa quan no la té.

---

## Docker

Munta el sòcol de Docker, i dona a l'usuari del Runner (uid 1000) el grup del sòcol perquè el pugui obrir.

```bash
docker run -d --name af-runner --restart unless-stopped \
  -e CONTROLLER_URL=https://forms.example.com \
  -e RTE_NAME=runner-1 -e RTE_TOKEN=<at least 16 characters> \
  -e RTE_JOIN_TOKEN=<a join token, afj_...> \
  -v /var/run/docker.sock:/var/run/docker.sock --group-add "$(stat -c %g /var/run/docker.sock)" \
  -v af-runner:/app/dist/persistent \
  ghcr.io/ansibleforms/ansibleforms-rte-runner:7
```

El volum a `/app/dist/persistent` conté el seu spool i la seva memòria cau de fitxers: conserva'l, perquè un Runner reiniciat continuï llegint on s'havia aturat.
Res no ha d'arribar a un Runner sortint: no publiquis cap port.

---

## Docker Compose

El mateix com a servei, amb el seu estat en un volum amb nom.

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

Defineix `RTE_ENGINE=podman` i munta el sòcol de Podman on el Runner el busca, `/run/podman/podman.sock`.

```bash
podman run -d --name af-runner --restart unless-stopped \
  -e CONTROLLER_URL=https://forms.example.com \
  -e RTE_NAME=runner-1 -e RTE_TOKEN=<at least 16 characters> \
  -e RTE_ENGINE=podman \
  -v /run/podman/podman.sock:/run/podman/podman.sock \
  -v af-runner:/app/dist/persistent \
  ghcr.io/ansibleforms/ansibleforms-rte-runner:7
```

El Runner s'executa com a uid 1000, així que aquest usuari ha de poder obrir el sòcol. El sòcol d'un Podman sense root és a
`$XDG_RUNTIME_DIR/podman/podman.sock`: munta aquest en lloc de l'altre. Un sòcol muntat en un altre lloc s'indica amb `RTE_ENGINE_SOCKET`.

---

## Entrant

Un Runner entrant escolta al seu `PORT`, i el controlador li truca allà.

```bash
docker run -d --name af-runner --restart unless-stopped -p 8000:8000 \
  -e RTE_MODE=inbound -e CONTROLLER_URL=https://forms.example.com \
  -e RTE_URL=http://runner-1.example.com:8000 \
  -e RTE_NAME=runner-1 -e RTE_TOKEN=<at least 16 characters> \
  -v /var/run/docker.sock:/var/run/docker.sock --group-add "$(stat -c %g /var/run/docker.sock)" \
  -v af-runner:/app/dist/persistent \
  ghcr.io/ansibleforms/ansibleforms-rte-runner:7
```

Amb `CONTROLLER_URL` demana unir-se, i `RTE_URL` és l'adreça a la qual truca el controlador. Sense `CONTROLLER_URL` no fa cap trucada:
afegeix el seu runner a **Connexions > Runners**, tipus RTE, mode **Entrant**, com mostra [Entrant](../modes.html#inbound).

---

## Carpetes de l'amfitrió a les tasques

Des de la 7.9.0, com els "Paths to expose to isolated jobs" d'AWX, `RTE_JOB_MOUNTS` dona al contenidor de cada tasca carpetes o fitxers de l'amfitrió.

És una llista separada per comes de `host:container[:ro|rw]`, tots dos camins absoluts i de només lectura tret de `rw`, per a un `ansible.cfg`, rols,
col·leccions o paquets de python guardats a l'amfitrió. Un Runner amb una entrada incorrecta no arrenca, i diu quina és:

```bash
-e RTE_JOB_MOUNTS=/app/dist/persistent/ansible/roles:/etc/ansible/roles,/app/dist/persistent/ssh:/home/node/.ssh
```

El primer camí és el del Runner mateix. En un contenidor del mateix motor, troba els seus propis muntatges a la primera tasca i dona a la tasca la
carpeta de l'amfitrió que hi ha darrere del muntatge sota el qual és aquell camí: aquí, les carpetes del volum `af-runner`. Executat directament en un amfitrió,
com [el binari](#the-binary), els camins del Runner són els de l'amfitrió.

`PYTHONPATH`, quan està definit al Runner, també arriba a cada tasca, per a paquets de python muntats d'aquesta manera. A Kubernetes el mateix ajust
munta volums del pod del Runner (vegeu [Els volums del Runner a les tasques](kubernetes.html#the-runners-volumes-in-the-jobs)).

---

## El binari

Cada versió d'[ansibleforms/runner](https://github.com/ansibleforms/runner/releases) té binaris estàtics de Linux per a amd64 i arm64.

```bash
curl -fLO https://github.com/ansibleforms/runner/releases/latest/download/ansibleforms-rte-runner_linux_amd64
curl -fLO https://github.com/ansibleforms/runner/releases/latest/download/SHA256SUMS
sha256sum --check --ignore-missing SHA256SUMS
install -m 0755 ansibleforms-rte-runner_linux_amd64 /usr/local/bin/ansibleforms-rte-runner
```

Llegeix la mateixa [configuració](settings.html) del seu entorn i continua executant cada tasca en un contenidor, així que l'amfitrió necessita Docker
o Podman, i l'usuari del binari necessita accés al sòcol. Es copia ell mateix al contenidor de cada tasca. El seu spool i la memòria cau de fitxers
són per defecte carpetes sota `/app/dist/persistent`: en un amfitrió, apunta `RTE_SPOOL_PATH` i `RTE_CACHE_PATH` a carpetes teves.

```bash
CONTROLLER_URL=https://forms.example.com \
RTE_NAME=runner-1 RTE_TOKEN=<at least 16 characters> \
RTE_SPOOL_PATH=/var/lib/af-runner/spool RTE_CACHE_PATH=/var/lib/af-runner/files \
ansibleforms-rte-runner
```

`ansibleforms-rte-runner version` imprimeix la seva versió, i `ansibleforms-rte-runner health` comprova que un d'actiu escolta al seu `PORT`.
